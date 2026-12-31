---
layout: post
title: "게시판 앱을 AWS에 배포하기: EC2, RDS, S3, ALB, CloudFront, GitHub Actions"
date: 2026-12-31 10:30:00 +0900
categories: [git]
tags: [aws, ec2, rds, s3, ecr, alb, cloudfront, github-actions, security-group, secrets-manager]
mermaid: true
---

## 들어가며

어제는 내 PC에서 `docker compose`로 게시판 앱(Spring 백엔드, Next.js 프론트엔드, MySQL)을 실행했습니다. 오늘 수업(Docker 2일차)은 **같은 앱을 AWS에 올리는 것**이었고, 앱 코드와 Dockerfile은 한 줄도 고치지 않았습니다. 어제 한 컴퓨터에서 하던 일을 AWS 서비스 여러 개로 나눠 맡기는 작업이었습니다. 수업 자료(Notion)를 보고 하나씩 따라 한 과정을, 왜 그렇게 하는지 위주로 정리합니다.

## 1. 어제의 구성이 AWS의 무엇으로 바뀌나

| 어제 (내 PC) | 오늘 (AWS) | 한 줄 설명 |
|--------------|------------|------------|
| 컨테이너가 실행되는 PC | EC2 | 빌려 쓰는 서버. Docker만 설치해 컨테이너를 실행 |
| MySQL 컨테이너 | RDS | AWS가 관리해 주는 데이터베이스 |
| uploads 볼륨 | S3 | 이미지를 저장하는 파일 저장소 |
| docker build로 만든 이미지 | ECR | 우리 팀만 쓰는 비공개 이미지 저장소 |
| .env | Secrets Manager | 비밀번호 같은 값을 보관하는 금고 |
| nginx | ALB | 주소를 보고 알맞은 서버로 나누는 로드 밸런서 |
| 포트를 열지 않은 컨테이너 | 보안 그룹 | 서버 앞의 방화벽 |
| http://localhost | CloudFront | 누구나 접속하는 HTTPS 주소 |
| 내가 입력한 docker 명령 | GitHub Actions | 병합하면 테스트, 빌드, 배포를 자동 실행 |

```mermaid
flowchart LR
    U["사용자"] -->|HTTPS| CF["CloudFront"]
    CF -->|HTTP 80| ALB["ALB"]
    ALB -->|"/api/* 요청"| BE["백엔드 EC2 (8080)"]
    ALB -->|"그 외 요청"| FE["프론트엔드 EC2 (3000)"]
    BE --> RDS[("RDS (MySQL)")]
    BE --> S3[("S3 (이미지)")]
    GH["GitHub Actions"] -->|"이미지 push"| ECR["ECR"]
    GH -->|"SSM으로 배포 명령"| BE
    GH -->|"SSM으로 배포 명령"| FE
```

역할 분담도 있었습니다. 팀마다 **DevOps 1명**이 AWS 콘솔에서 리소스를 만들고, GitHub 설정과 배포 승인을 맡습니다. 나머지 팀원은 자기 계정으로 로그인해 만들어진 것을 조회하며 이름과 값을 점검합니다. 모든 팀이 같은 AWS 계정을 쓰므로 이름은 반드시 `team-팀명-class`로 시작하게 정했고, 자동 배포가 이 이름으로 리소스를 찾기 때문에 한 글자도 다르면 안 됩니다.

## 2. 보안 그룹부터: 필요한 길만 하나씩 연다

서버를 만들기 전에 "누가 들어올 수 있는지"부터 정합니다. 보안 그룹은 규칙이 없으면 들어오는 요청이 모두 막히고, 아웃바운드는 처음에 모두 허용되어 있습니다.

| | 인바운드 | 아웃바운드 |
|---|----------|------------|
| 뜻 | 밖에서 서버로 들어오는 요청 | 서버에서 밖으로 나가는 요청 |
| 소스/대상 | 어디에서 오는지 (소스) | 어디로 가는지 (대상) |
| 처음 상태 | 모두 막힘 | 모두 허용 |
| 이번 작업 | 4개 모두 규칙 1개씩 추가 | 4개 모두 그대로 둠 |

아웃바운드를 지우면 서버가 이미지를 받거나 시크릿을 읽거나 RDS와 S3에 연결하지 못해 배포가 실패합니다. 요청은 보내는 쪽 아웃바운드와 받는 쪽 인바운드를 모두 통과해야 하는데 아웃바운드는 이미 열려 있으니 **받는 쪽 인바운드만** 추가하면 됩니다. 응답은 자동으로 돌아갑니다.

| 순서 | 보안 그룹 | 인바운드 | 소스 |
|------|-----------|----------|------|
| 1 | alb | HTTP / 80 | Anywhere-IPv4 |
| 2 | frontend | TCP / 3000 | alb 보안 그룹 |
| 3 | backend | TCP / 8080 | alb 보안 그룹 |
| 4 | rds | TCP / 3306 | backend 보안 그룹 |

소스에 IP 대신 **다른 보안 그룹**을 쓰는 것이 포인트입니다. "ALB를 거친 요청만", "백엔드 서버에서 온 요청만" 허용하므로 인터넷에서 RDS에 바로 접속하거나 ALB를 거치지 않고 백엔드로 들어올 수 없습니다. 아래 것이 위의 것을 소스로 쓰므로 순서대로 만들어야 합니다.

### 백엔드의 소스는 왜 frontend가 아니라 alb일까

게시글 등록 코드는 첫 줄이 `"use client"`라서 프론트엔드 서버가 아니라 **사용자의 브라우저**에서 실행됩니다. 요청이 브라우저에서 ALB를 거쳐 백엔드로 가므로 백엔드에 접속하는 것은 ALB입니다.

| 백엔드를 호출하는 곳 | backend 인바운드 8080의 소스 |
|----------------------|------------------------------|
| 전부 브라우저 (이번 게시판) | alb |
| 일부 브라우저, 일부 Next.js 서버 | alb와 frontend 둘 다 |
| 전부 Next.js 서버 (서버 컴포넌트, 서버 액션) | frontend만 (ALB의 /api/* 규칙도 삭제) |

Next.js 서버가 호출하는 구조라면 퍼블릭 IP가 아니라 **프라이빗 IP**로 접속해야 합니다. 소스를 보안 그룹으로 정한 규칙은 프라이빗 IP 접속에만 적용되기 때문입니다. 수업에서는 이 구조를 직접 해 보지 않았으므로 팀 프로젝트에서 쓴다면 먼저 시험해 보라는 안내가 있었습니다.

## 3. RDS와 EC2, S3, ECR, 시크릿

### RDS (MySQL)

오래 걸리므로 가장 먼저 만들어 두고 다른 작업을 합니다. 기억할 설정은 다음과 같습니다.

- 엔진은 **MySQL 8.4**입니다. 처음 선택된 Aurora PostgreSQL이나 "Aurora (MySQL Compatible)"가 아닙니다.
- 템플릿은 샌드박스, 단일 AZ, `db.t4g.micro`, 스토리지 20GB이며 자동 조정은 끕니다.
- 네트워크에서 기본(default) 보안 그룹을 빼고 **rds 보안 그룹만** 남깁니다. 퍼블릭 액세스는 "아니요"입니다.
- 마스터 암호는 영문자와 숫자만 쓰고 따로 적어 둡니다. 시크릿과 DB 접속에서 다시 씁니다.

### EC2 두 대 (백엔드, 프론트엔드)

| 항목 | 설정 | 이유 |
|------|------|------|
| OS | Amazon Linux 2023, 64비트(x86) | |
| 유형 | t3.small | t4g는 ARM CPU라서 우리 이미지가 실행되지 않음 |
| 키 페어 | 없이 진행 | SSH 대신 콘솔의 Session Manager로 접속 |
| 네트워크 | 퍼블릭 IP 자동 할당, 기존 보안 그룹 선택 | 서버에 맞는 보안 그룹(backend 또는 frontend) |
| IAM 인스턴스 프로파일 | 수업용 EC2 역할 | Session Manager, ECR, 시크릿 접근 권한 |
| 사용자 데이터 | Docker 설치 스크립트 | 처음 켤 때 한 번만 실행됨 |

```bash
# 예시 코드: EC2 사용자 데이터 (서버를 처음 켤 때 Docker 설치)
#!/bin/bash
dnf install -y docker
systemctl enable --now docker
```

키 페어를 쓰지 않으면 22번 포트를 열 필요가 없고, 접속 권한이 .pem 파일이 아니라 AWS 계정의 권한(DevOps)에 묶입니다. 대신 VS Code 원격 접속처럼 SSH를 쓰는 도구는 못 쓰고, 키 페어는 서버를 만든 뒤에는 추가할 수 없으니 만들 때 정해야 합니다.

### S3와 ECR, 시크릿

- **S3**: 버킷 이름은 전 세계에서 유일해야 하고 "모든 퍼블릭 액세스 차단"은 그대로 둡니다. EC2의 IAM 역할로 접근하므로 공개할 필요가 없습니다.
- **ECR**: backend와 frontend 저장소 2개를 만듭니다.
- **Secrets Manager**: 어제 `.env`에 적던 값(DB 주소, 계정, 비밀번호, `APP_ENV`, `S3_BUCKET`)을 한 시크릿에 넣습니다. 값에 따옴표, 중괄호, 앞뒤 공백을 넣으면 그대로 비밀번호로 인식되므로 넣지 않습니다. 이름은 `team-팀명-class/backend`처럼 슬래시 형태입니다.

비밀번호와 액세스 키는 채팅, GitHub, 문서에 적지 않는다는 원칙이 계속 강조되었습니다.

## 4. RDS에 테이블 만들기

RDS는 밖에서 접속할 수 없습니다. 보안 그룹이 허용한 **백엔드 EC2에 Session Manager로 접속**해서, MySQL 이미지를 일회용 클라이언트로 실행합니다.

```bash
# 예시 코드: 백엔드 서버에서 RDS에 접속 (조직, 엔드포인트는 팀 값으로 교체)
sudo docker run -it --rm -v /tmp:/sql mysql:8.4 mysql -h RDS엔드포인트 -u admin -p --default-character-set=utf8mb4
```

접속 후 `CREATE DATABASE IF NOT EXISTS app;`, `USE app;`, 그리고 `schema.sql`과 `data.sql`을 `SOURCE`로 실행하고 `SELECT COUNT(*) FROM posts;`가 3이면 성공입니다. `data.sql`은 실행할 때마다 글이 추가되므로 한 번만 실행합니다.

## 5. ALB: nginx.conf를 콘솔에서 다시 만들기

어제 `nginx.conf`에 적은 내용이 ALB 설정과 일대일로 대응합니다.

| 어제 nginx.conf | 오늘 ALB |
|-----------------|----------|
| listen 80 | 리스너 HTTP 80 |
| proxy_pass http://backend:8080 | 대상 그룹 backend |
| location /api/ | 리스너 규칙 /api/* (우선순위 1) |
| location / | 기본 규칙 → 대상 그룹 frontend |

| 대상 그룹 | 포트 | 상태 검사 경로 | 성공 코드 |
|-----------|------|----------------|-----------|
| frontend | 3000 | / | 200-499 |
| backend | 8080 | /api/health | 200-499 |

여기서 상태 검사 경로 `/api/health`가 어제 백엔드에 만들어 둔 HealthController입니다. 자주 틀리는 부분은 두 가지였습니다.

- 대상 그룹에 서버를 고른 뒤 **"아래에 보류 중인 것으로 포함"을 눌러야** 등록됩니다. 빠뜨리면 503이 납니다.
- ALB는 가용 영역을 2개 이상 골라야 하고, EC2 두 대가 있는 영역이 포함되어야 합니다.

앱을 올리기 전에는 서버에 nginx 컨테이너만 임시로 띄워 **길부터 확인**했습니다. 프론트 서버에는 3000번, 백엔드 서버에는 8080번으로 nginx를 켜고, ALB 주소로 접속해 "Welcome to nginx!"가 나오는지, `/api/health`가 nginx의 404로 나오는지(백엔드 서버까지 도착했다는 뜻) 봅니다. 확인 후 `docker rm -f test`로 지우지 않으면 포트가 겹쳐 배포가 실패합니다. 네트워크 문제와 앱 문제를 분리해서 보는 좋은 습관입니다.

## 6. GitHub Actions로 자동 배포

```mermaid
flowchart TD
    A["main에 병합"] --> B["테스트 (백엔드만)"]
    B --> C{"DevOps 승인"}
    C -->|승인| D["이미지 빌드 후 ECR에 push"]
    D --> E["SSM으로 EC2에 명령 전송"]
    E --> F["EC2: 이미지 pull, 시크릿 읽기, 컨테이너 교체"]
```

### 먼저 설정할 것

1. **production 환경**을 backend, frontend 저장소에 똑같이 만들고 Required reviewers에 DevOps를 추가한 뒤, 배포 브랜치를 main으로 제한합니다. 배포 파일을 올리기 전에 만들어야 합니다. 없는 상태에서 배포가 실행되면 승인 규칙이 없는 환경이 자동으로 만들어집니다.
2. **변수 SERVICE_NAME**(팀 이름)을 등록합니다. 워크플로 파일 하나가 이 값으로 ECR, EC2, 시크릿 이름을 찾기 때문에 파일은 팀마다 고치지 않습니다.
3. 배포 전용 IAM 사용자의 **액세스 키**를 발급해, 반드시 **production 환경의 시크릿**(Environment secret)으로 저장합니다. 일반 Repository secret에 넣으면 승인 없이도 읽을 수 있기 때문입니다.

### 워크플로의 뼈대

```yaml
# 예시 코드 (수업의 deploy.yml을 단순화한 뼈대, 세부 스텝은 생략)
on:
  push:
    branches: [main]
jobs:
  test:                       # 백엔드만: 테스트용 MySQL을 띄워 gradlew test
    runs-on: ubuntu-latest
  deploy:
    needs: test               # 테스트가 실패하면 배포하지 않음
    environment: production   # 승인 전에는 멈추고, AWS 키도 읽지 못함
    concurrency: deploy       # 배포가 겹치면 순서대로 실행
    runs-on: ubuntu-latest
    # 단계: AWS 로그인 → ECR 로그인 → docker build, push (태그는 커밋 SHA) → deploy.sh로 EC2에 배포
```

| 부분 | 효과 |
|------|------|
| needs: test | 테스트 실패 시 배포 중단 |
| environment: production | 승인 전에는 멈추고 시크릿(AWS 키)을 읽지 못함 |
| 이미지 태그 = 커밋 SHA | 어떤 커밋이 배포됐는지 이미지로 추적 가능 |
| mask-aws-account-id | 공개 로그에서 계정 번호를 가림 |

프론트엔드 파일은 test 작업과 SECRET_NAME이 없다는 점만 다르고, 그래서 올리면 바로 승인을 기다립니다. 팀 프로젝트에 쓸 때는 포트, Java 버전, 테스트에 필요한 환경 변수 세 곳만 확인합니다. 테스트용 환경 변수에는 **가짜 값**만 적습니다. 이 파일은 공개되기 때문입니다.

배포가 끝나면 ECR에 커밋 번호 이미지가 생기고, 백엔드는 `/api/posts`에서 샘플 글 3개가 JSON으로 보이면 성공입니다. 프론트까지 배포한 뒤 이미지를 첨부해 글을 등록하면 S3 버킷에 파일이 생깁니다. 아직 nginx 화면이 보이면 브라우저에 남은 이전 화면이니 강력 새로 고침을 합니다.

## 7. CloudFront로 HTTPS 얻기

도메인을 사지 않고도 `https://` 주소를 얻는 방법입니다.

| 설정 | 값 | 바꾸지 않으면 |
|------|----|----------------|
| 요금제 | 종량제 (처음엔 정액이 선택됨) | |
| 오리진 | ALB, 프로토콜 HTTP만 해당, 포트 80 | 502 오류 |
| 오리진 헤더 | Forwarded: proto=https | Spring이 http 접속으로 인식 |
| 응답 시간 초과 | 60초 | 오래 걸리는 요청이 끊김 |
| 허용 HTTP 메서드 | GET부터 DELETE까지 전부 | 글 등록과 삭제가 안 됨 |
| 캐시 정책 | CachingDisabled | 새로 배포해도 이전 화면이 나옴 |
| 원본 요청 정책 | AllViewer | |
| 뷰어 프로토콜 | Redirect HTTP to HTTPS | |
| 보안 보호(WAF) | 비활성화 | 켜면 요금이 나옴 |

Spring이 `Forwarded` 헤더를 읽는 설정은 어제 `application.yaml`의 `server.request.header.forwarded`에 이미 들어 있었습니다. 어제 앱 코드를 고치지 않아도 되었던 이유입니다. 배포에는 약 7분이 걸렸습니다.

### ALB로 직접 들어오는 길 막기

CloudFront만 거치도록 alb 보안 그룹의 인바운드를 바꿉니다. 기존 규칙의 소스만 바꾸면 오류가 나므로 **규칙을 삭제하고 새로 추가**하고, 소스는 접두사 목록 `com.amazonaws.global.cloudfront.origin-facing`(ipv6이 없는 것)을 고릅니다. 저장 후 ALB 주소는 열리지 않고 CloudFront 주소만 열리면 성공입니다.

## 8. 코드를 고쳐 다시 배포해 보기

```bash
# 예시 코드: 팀원이 프론트 제목을 바꾸고 PR로 올리는 흐름
git switch -c change-title
git add app/page.js
git commit -m "게시판 제목 변경"
git push -u origin change-title
```

PR을 만들어 병합하면 배포가 자동으로 시작되고, DevOps가 production을 승인하면 새 컨테이너로 교체되어 HTTPS 주소에 바뀐 제목이 보입니다. **등록한 글과 이미지는 그대로 남습니다.** 데이터가 컨테이너 밖의 RDS와 S3에 있기 때문이며, 컨테이너는 언제든 새것으로 갈아 끼울 수 있다는 것이 이번 구조의 핵심이었습니다.

## 막혔던 곳 정리

| 증상 | 확인할 곳 |
|------|-----------|
| 만든 것이 목록에 안 보임 | 오른쪽 위 리전이 서울(ap-northeast-2)인지 |
| Session Manager 연결 불가 | EC2 IAM 역할, 퍼블릭 IP, 켠 뒤 몇 분 대기 |
| DB 접속이 멈춤 | rds 보안 그룹 소스가 backend인지, 백엔드 서버에서 실행했는지 |
| 503 | 대상 그룹에 서버가 등록되지 않음 |
| 502 또는 504 | EC2 보안 그룹의 포트와 소스, 컨테이너 실행 여부 |
| CloudFront에서만 502 | 오리진 프로토콜이 HTTP만 해당인지 |
| Credentials could not be loaded | 키를 production 환경에 넣었는지, 환경 이름 철자 |
| port is already allocated | 테스트용 nginx 컨테이너를 지우지 않음 |
| 배포 후 앱이 응답하지 않음 | 백엔드 EC2에서 `sudo docker logs --tail 50 backend` |

## 정리

- **어제의 구성 요소는 AWS 서비스에 일대일로 대응**한다. 그래서 앱 코드와 Dockerfile을 고치지 않고 옮길 수 있었다.
- **보안은 필요한 길만 여는 것**이다. 보안 그룹의 소스로 다른 보안 그룹을 쓰고, RDS는 밖에 열지 않는다.
- **비밀 값은 코드와 로그 밖**(Secrets Manager, production 환경 시크릿)에 두고, 배포는 **승인 단계**를 거친다.
- **상태는 컨테이너 밖**(RDS, S3)에 두어야 컨테이너를 자유롭게 교체할 수 있다.
- 한 번에 다 올리지 말고 **임시 nginx로 길부터 확인**한 뒤 앱을 올리면 문제를 나눠서 볼 수 있다.

수업 마지막에는 리소스를 켜 둔 만큼 요금이 나오기 때문에 전부 삭제했고, 그 순서는 [다음 글](/my-blog/git/2026/12/31/aws-resource-cleanup-order/)에 정리했습니다.

## 더 학습하면 좋은 개념

- **VPC, 서브넷, 가용 영역**: 오늘은 기본 VPC를 그대로 썼지만 프라이빗 서브넷과 NAT를 나눠 쓰는 구성을 알아 두면 좋습니다.
- **IAM 최소 권한과 역할**: 액세스 키 대신 역할을 쓰는 이유, GitHub Actions의 OIDC 방식
- **무중단 배포**: 컨테이너를 통째로 교체하는 방식의 짧은 중단, 블루/그린과 롤링 배포
- **Infrastructure as Code**: 콘솔 클릭 대신 Terraform이나 CloudFormation으로 재현 가능하게 만들기
- **ECS, EKS**: EC2에 직접 Docker를 설치하는 대신 컨테이너 오케스트레이션 서비스 쓰기

## 참고 자료

- [Amazon EC2 보안 그룹](https://docs.aws.amazon.com/ko_kr/AWSEC2/latest/UserGuide/ec2-security-groups.html)
- [Application Load Balancer 사용 설명서](https://docs.aws.amazon.com/ko_kr/elasticloadbalancing/latest/application/introduction.html)
- [Amazon RDS 사용 설명서](https://docs.aws.amazon.com/ko_kr/AmazonRDS/latest/UserGuide/Welcome.html)
- [AWS Systems Manager Session Manager](https://docs.aws.amazon.com/ko_kr/systems-manager/latest/userguide/session-manager.html)
- [GitHub Actions: 환경 및 배포 승인](https://docs.github.com/ko/actions/managing-workflow-runs-and-deployments/managing-deployments/managing-environments-for-deployment)
- [Amazon CloudFront 개발자 안내서](https://docs.aws.amazon.com/ko_kr/AmazonCloudFront/latest/DeveloperGuide/Introduction.html)
