---
layout: post
title: "게시판 앱을 Docker로 묶기: Dockerfile, Compose, nginx 리버스 프록시"
date: 2026-12-31 09:30:00 +0900
categories: [git]
tags: [docker, docker-compose, nginx, spring-boot, nextjs, mysql, aws]
mermaid: true
---

## 들어가며

"내 컴퓨터에서는 되는데요"를 없애려면 실행 환경까지 함께 배포해야 합니다. 이번 수업(Docker 1일차)에서는 Spring 백엔드와 Next.js 프론트엔드, MySQL로 이루어진 **게시판 앱**을 Docker 컨테이너로 만들고 `docker compose` 한 번에 내 PC에서 전체 서비스를 띄웠습니다. 2일차에는 같은 구성을 AWS(ALB, EC2, RDS, S3)로 옮기는 흐름이라, 로컬 구성의 각 요소가 AWS의 무엇에 대응하는지도 같이 정리했습니다. (내려받은 수업 자료에는 1일차 Docker 폴더만 있어서 AWS 실습 내용은 이 글에 없습니다.)

| 로컬 (Compose) | AWS (2일차 대응) | 역할 |
|----------------|------------------|------|
| nginx 컨테이너 | ALB | 주소를 보고 알맞은 곳으로 전달 |
| frontend 컨테이너 | 프론트엔드 EC2 | Next.js 화면 서버 |
| backend 컨테이너 | 백엔드 EC2 | Spring API 서버 |
| mysql 컨테이너 | RDS | 데이터베이스 |
| uploads 볼륨 | S3 | 첨부 이미지 저장 |

## 1. 전체 구조

```mermaid
flowchart LR
    B["브라우저"] -->|"80번 포트"| N["nginx"]
    N -->|"/api/ 로 시작"| BE["backend (Spring, 8080)"]
    N -->|"그 외 모든 주소"| FE["frontend (Next.js, 3000)"]
    BE --> DB[("mysql")]
    BE --> V[("uploads 볼륨")]
```

밖으로 열린 포트는 nginx의 80번 하나뿐입니다. frontend, backend, mysql은 `ports`를 적지 않아서 외부에서 직접 접속할 수 없고, 같은 Compose 네트워크 안에서 **서비스 이름**(`backend`, `mysql`)을 주소처럼 불러 서로 연결됩니다.

## 2. Dockerfile: 멀티 스테이지 빌드

백엔드와 프론트엔드의 Dockerfile은 같은 모양입니다. "빌드용 이미지"에서 결과물을 만들고, "실행용 이미지"에는 결과물만 복사합니다.

```dockerfile
# 예시 코드 (수업 코드를 단순화한 백엔드 Dockerfile)
FROM eclipse-temurin:21-jdk AS build      # 빌드용: JDK
WORKDIR /app
COPY gradlew build.gradle settings.gradle ./
COPY gradle ./gradle
RUN ./gradlew dependencies --no-daemon    # 설정이 안 바뀌면 캐시 재사용
COPY src ./src
RUN ./gradlew bootJar --no-daemon

FROM eclipse-temurin:21-jre               # 실행용: 더 작은 JRE
WORKDIR /app
COPY --from=build /app/build/libs/*.jar app.jar
USER 1000                                  # root가 아닌 사용자로 실행
EXPOSE 8080
CMD ["java", "-jar", "app.jar"]
```

| 기법 | 이유 |
|------|------|
| 멀티 스테이지 (`AS build`, `COPY --from=build`) | 최종 이미지에 JDK, 소스, Gradle 캐시가 들어가지 않아 작고 안전하다 |
| 설정 파일 먼저, 소스는 나중에 복사 | 레이어 캐시 때문이다. 소스만 고치면 의존성 내려받기는 건너뛴다 |
| `USER`로 일반 사용자 실행 | 앱이 공격당해도 root 권한을 주지 않는다 |
| `EXPOSE` | 포트를 알려 주는 메모일 뿐이다. 실제로 여는 것은 `-p`나 Compose의 `ports` |
| `.dockerignore` | `.git`, `build`, `node_modules`, 환경 변수 파일 등을 이미지에 넣지 않는다 |

프론트엔드는 `node:24-alpine`에서 `npm ci`로 `package-lock.json`에 적힌 버전 그대로 설치하고 빌드합니다. `next.config.mjs`에 `output: "standalone"`을 적으면 서버 실행에 필요한 파일만 `.next/standalone`에 모이기 때문에, 실행용 이미지에는 그 폴더와 `static`, `public`만 복사합니다. 이 설정이 없으면 Dockerfile의 복사 단계에서 빌드가 실패한다는 점도 주석으로 강조되어 있었습니다.

### 겪을 만한 함정

- **줄바꿈(CRLF)**: Windows에서 저장한 `gradlew`는 리눅스 컨테이너에서 실행되지 않습니다. Dockerfile에서 `sed`로 줄바꿈을 바꾸고 실행 권한을 줍니다.
- **폴더 권한**: 일반 사용자로 바꾸기 전에 `uploads` 폴더를 만들고 소유자를 바꿔야 합니다. 순서를 바꾸면 쓸 수 없는 폴더가 됩니다.
- **빈 public 폴더**: 프론트에서 폴더가 없으면 복사 단계가 실패하니 빌드 단계에서 미리 만들어 둡니다.
- **HOSTNAME=0.0.0.0**: 컨테이너 안의 서버가 컨테이너 밖에서 오는 요청을 받게 하는 설정입니다.

## 3. Compose: 여러 컨테이너를 한 파일로

`compose.yaml` 하나에 서비스 네 개와 볼륨 두 개를 선언합니다.

| 서비스 | 이미지 | 핵심 설정 |
|--------|--------|-----------|
| nginx | `nginx:alpine` | 80번 포트 공개, 설정 파일을 읽기 전용(ro)으로 마운트 |
| frontend | 옆 폴더의 Dockerfile로 빌드 | 포트 비공개 |
| backend | 이 폴더의 Dockerfile로 빌드 | DB 접속 정보를 환경 변수로 주입, 이미지 볼륨 연결 |
| mysql | `mysql:8.4` | 데이터 볼륨, 초기 SQL 스크립트, healthcheck, 포트 비공개 |

```yaml
# 예시 코드 (수업 코드를 단순화한 일부)
services:
  backend:
    build: .
    environment:
      SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/app    # localhost가 아니라 서비스 이름
      SPRING_DATASOURCE_PASSWORD: "${DB_PASSWORD:?DB_PASSWORD를 설정해 주세요}"
    depends_on:
      mysql: { condition: service_healthy }                 # DB가 준비된 뒤에 시작
  mysql:
    image: mysql:8.4
    volumes:
      - mysql-data:/var/lib/mysql                           # 컨테이너를 지워도 데이터 유지
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h 127.0.0.1 -uapp -p$$MYSQL_PASSWORD"]
      interval: 5s
      retries: 20
volumes:
  mysql-data:
```

### 이번에 정리한 포인트

1. **서비스 이름이 곧 주소입니다.** 컨테이너 안에서 `localhost`는 자기 자신이라서 DB 주소는 `mysql`로 적습니다.
2. **시작 순서는 "켜졌다"가 아니라 "준비됐다"로 맞춥니다.** `depends_on`만 쓰면 DB 프로세스만 시작되어도 넘어가므로, `healthcheck`와 `condition: service_healthy`로 DB가 실제로 응답할 때까지 백엔드를 기다리게 합니다.
3. **비밀번호는 코드에 쓰지 않습니다.** `.env`의 값을 `${변수}` 문법으로 읽고, `:?`를 붙이면 값이 없을 때 안내 문구와 함께 실행을 멈춥니다. 그 파일은 저장소와 이미지에 넣지 않습니다(`.dockerignore`에 포함). AWS에서는 이 자리를 Secrets Manager가 맡습니다. (이 글을 쓰며 그 파일은 열어 보지 않았습니다.)
4. **`$$`**는 Compose가 변수로 해석하지 않고 `$`를 컨테이너에 그대로 전달하게 하는 표기입니다.
5. **데이터는 이름 있는 볼륨에.** `docker compose down`은 데이터를 남기고, `down -v`는 볼륨까지 지웁니다.
6. **초기화 SQL은 최초 1회만 실행됩니다.** `/docker-entrypoint-initdb.d`의 파일이 이름 순서로 실행되어 앞에 번호를 붙였고, 이미 데이터가 있으면 다시 실행되지 않습니다. MySQL 환경 변수로 정한 비밀번호도 처음 만들 때만 반영됩니다.
7. **`restart: true`**: 의존하는 컨테이너가 교체되면 nginx도 다시 시작해 새 주소를 찾습니다.

자주 쓴 명령은 다음과 같습니다.

| 명령 | 하는 일 |
|------|---------|
| `docker compose up -d --build` | 이미지를 만들고 백그라운드로 실행 |
| `docker compose logs -f backend` | 백엔드 로그를 계속 보기 |
| `docker compose down` | 종료 (DB 데이터는 남음) |
| `docker compose down -v` | 종료하고 볼륨(DB 데이터)도 삭제 |

## 4. nginx: 리버스 프록시

브라우저는 nginx 하나만 보고, nginx가 주소를 보고 뒤쪽 컨테이너로 요청을 전달합니다.

```nginx
# 예시 코드 (수업 설정을 단순화)
server {
    listen 80;
    client_max_body_size 10m;            # 기본 1MB면 큰 사진 업로드가 413 오류
    proxy_set_header Host $http_host;    # 브라우저가 접속한 원래 주소를 뒤쪽에 전달

    location /api/ { proxy_pass http://backend:8080; }
    location /     { proxy_pass http://frontend:3000; }
}
```

- 둘 다 맞으면 더 긴 경로(`/api/`)가 선택되므로 적는 순서는 상관없습니다.
- 업로드 크기 제한은 한 곳만 맞춰서는 해결되지 않습니다. 이 앱은 nginx(10m), Spring multipart(파일 5MB, 요청 6MB), 화면의 검사를 **함께** 맞췄습니다.
- 프론트의 `next.config.mjs`에도 `/api` 요청을 `localhost:8080`으로 보내는 rewrites가 있지만 이는 로컬 개발용입니다. Docker와 AWS에서는 앞단(nginx, ALB)이 먼저 처리하므로 쓰이지 않습니다.

## 5. 환경에 따라 달라지는 앱 코드

같은 이미지를 로컬과 AWS에서 모두 쓰도록, 환경마다 달라지는 값은 코드 밖(환경 변수)으로 뺐습니다.

| 항목 | 방법 |
|------|------|
| DB 접속 정보 | `SPRING_DATASOURCE_*` 환경 변수를 Spring이 자동으로 읽음 |
| 실행 환경 표시 | `APP_ENV` (기본값 local) |
| 이미지 저장소 | `S3_BUCKET`이 있으면 S3, 없으면 `uploads` 폴더 |
| 테이블 | `ddl-auto: validate`, 생성은 `schema.sql`이 담당 (`CREATE TABLE IF NOT EXISTS`라 반복 실행해도 안전) |
| 상태 검사 | `/api/health` (ALB 상태 검사 주소이자 화면 상단의 환경 표시) |

이미지 저장 코드는 보안도 신경 썼습니다. 올린 사람이 정한 파일명은 쓰지 않고 UUID로 새 이름을 만들며, png, jpeg, gif, webp만 허용합니다(스크립트가 들어갈 수 있는 SVG와 HTML은 거절). S3 접근은 코드에 액세스 키를 적지 않고 EC2에 연결한 IAM 역할을 SDK가 자동으로 쓰게 했습니다. 헬스 응답에도 비밀번호나 DB 주소는 넣지 않습니다.

```java
// 예시 코드 (수업 코드를 단순화)
public record HealthResponse(String status, String env, String scheme, String storage) { }

@GetMapping("/api/health")
public HealthResponse health(HttpServletRequest request) {
    return new HealthResponse("ok", env, request.getScheme(), imageStorage.location());   // "local" 또는 "S3"
}
```

## 정리

- Dockerfile은 **빌드와 실행을 분리**하고, **바뀌지 않는 것을 위에** 두어 캐시를 활용한다.
- Compose는 서비스 이름으로 연결하고, **"준비됨"을 healthcheck로 기다리며**, 외부에는 nginx 하나만 연다.
- 비밀번호와 환경별 값은 **코드와 이미지 밖(환경 변수)** 에 둔다.
- 로컬 구성은 AWS 구성의 축소판이라, 요소별 대응(nginx=ALB, mysql=RDS, 볼륨=S3)을 알면 이전이 쉽다.

## 더 학습하면 좋은 개념

- **컨테이너와 가상 머신의 차이**: 커널을 공유하는 격리라는 점과 그에 따른 장단점
- **이미지 레이어와 캐시**: `docker history`로 레이어를 확인하며 빌드 속도를 최적화하는 방법
- **Docker 네트워크와 볼륨의 종류**: bind mount와 named volume의 차이
- **ALB와 헬스 체크, 오토스케일링**: 2일차 AWS 구성의 핵심
- **시크릿 관리**: Secrets Manager, 환경 변수의 한계

## 참고 자료

- [Dockerfile 레퍼런스](https://docs.docker.com/reference/dockerfile/)
- [멀티 스테이지 빌드](https://docs.docker.com/build/building/multi-stage/)
- [Docker Compose 문서](https://docs.docker.com/compose/)
- [nginx 리버스 프록시 가이드](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
- [Next.js standalone 출력](https://nextjs.org/docs/app/api-reference/config/next-config-js/output)
