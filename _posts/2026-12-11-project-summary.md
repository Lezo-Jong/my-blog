---
layout: post
title: "만드는 것에서 검증하는 것으로: 검술 NPC부터 동물병원 CRM까지"
date: 2026-12-11 14:00:00 +0900
categories: [game]
tags: [unity, llm, behavior-cloning, spring, retrospective]
mermaid: true
---

## 들어가며 (Situation)

GitHub에 쌓인 프로젝트 네 개를 한 번 정리합니다. 잘 된 것뿐 아니라 틀렸던 것과 고친 것도 같이 적습니다.

| 프로젝트 | 기술 | 형태 |
|---|---|---|
| [검술 대전 NPC](https://github.com/Lezo-Jong/Unity-AI-NPC-System) | Unity, PyTorch, ONNX, Sentis | 개인 |
| [LLM 전투 에이전트](https://github.com/Lezo-Jong/LLM-unity-DualArena) | Unity, Ollama (qwen2.5:3b) | 개인 |
| [동물병원 CRM "돌아올개"](https://github.com/DaDaYikSun/CRM) | Next.js, Spring, MySQL | 팀 4명 |
| [역할 정하기 웹앱](https://github.com/Lezo-Jong/dolagam) | Next.js, Supabase | 개인 |

## 문제 상황 (Task)

공통된 과제는 **"동작한다"를 "좋아졌다"와 구분하는 것**이었습니다. 검술 NPC 첫 버전은 테스트 정확도 93.47%를 얻었지만, 학습한 모델이 NPC 행동에 연결되어 있지 않았고 평가 방식에도 문제가 있었습니다. 이 수치는 철회했습니다.

## 해결 과정 (Action)

### 1. 검술 NPC: 같은 조건에서 다시 비교하기

```mermaid
flowchart LR
    A[플레이 로그] --> B[학습]
    B --> C[ONNX]
    C --> D[게임 안 추론]
    D --> E[고정 시드 자동 대전]
```

추론 결과가 실제 행동이 되도록 다시 만들고, 같은 대본 상대와 대전시켰습니다. 타격 규칙이 캐릭터마다 달랐던 것과 검 판정이 남던 버그도 고치고 평가를 다시 돌렸습니다.

중간 과정은 [재평가 글]({{ site.baseurl }}{% post_url 2026-11-23-unity-npc-behavior-cloning-reevaluation %})에 있습니다. 그 뒤 타격 규칙을 바꿔 다시 평가했기 때문에, 아래 수치가 최신입니다.

### 2. LLM 에이전트: 프롬프트만 바꾸는 통제 실험

소형 로컬 LLM을 근접전투의 실시간 의사결정자로 쓰고, 프롬프트의 정보 하나만 바꿔 비교했습니다. 결정 4,816개, 80라운드입니다. 자세한 내용은 [실험 글]({{ site.baseurl }}{% post_url 2026-09-07-llm-agent-ablation-experiment %})에 있습니다.

### 3. 팀 CRM: 형상관리와 측정

접종과 미용 예정일을 놓친 보호자에게 다시 연락하도록 돕는 서비스입니다(2026.11~12). 저는 형상관리를 맡았습니다.

- **기반:** 프로젝트 뼈대, 공통 응답, DB 첫 버전과 기본 데이터, 깃 규칙, CI
- **기능:** 직원 계정 관리, 비밀번호 초기화, 로그인 만료 후 복귀, 미용 탭, 저장 실패 재시도, 입력 중 나가기 경고
- **안정성:** 실제 DB 통합 테스트 설정, 요청 번호로 방문 중복 저장 막기
- **개선 스터디:** 프론트엔드, 백엔드, DB를 측정해 이슈로 올렸습니다.

팀은 Claude Code와 CodeRabbit(AI 리뷰)을 함께 썼습니다.

### 4. 역할 정하기 웹앱

방을 만들고 선호 순위를 고르면 역할을 정해 주고, 겹치면 우선권, 양보, 가위바위보로 정합니다. 만든 과정은 [이 글]({{ site.baseurl }}{% post_url 2026-09-23-dolagam-realtime-role-assignment-game %})에 있습니다.

## 결과 (Result)

### 검술 NPC

| 상대 | 승률 | 방어 반응성 |
|---|---|---|
| 상태 기계(FSM) | 68.7% | 1.000 |
| 무작위 | 38.7% | 0.050 |
| 모방 학습(ML) | 16.3% | 0.245 |
| 행동 빈도만 맞춤(FM) | 2.0% | 0.011 |
| 사람 (100판) | 89.0% | 0.202 (학습), 0.141 (별도) |

**행동 비율이 비슷해도 상대에게 반응하지는 않았습니다.** 참여자가 1명이고 사람 평가를 하지 않아서, 더 사람 같거나 재미있다고는 아직 말할 수 없습니다.

### LLM 에이전트

결정 833 ms, 형식 오류 0%로 실시간 실행은 됐습니다. 프롬프트에 따라 행동은 유의하게 달라졌지만 판단의 질은 규칙 기반 기준선을 넘지 못했습니다. **행동 지표가 좋아진 것을 성과로 읽으면 안 됩니다.**

### 팀 CRM

연락 대상 쿼리를 648 ms에서 301 ms로 줄일 수 있음을 측정했고, 이를 바탕으로 팀원이 수정했습니다(측정용 DB, PC 한 대 기준).

### 다음에 할 것

- 여러 사람의 데이터를 다시 모으기
- 승률, 행동 분포, 반응성을 자동으로 비교하는 평가 도구
- 화면을 보고 플레이하는 게임 에이전트
- 난이도를 맞춘 상태에서 "나를 닮은 상대"가 더 재미있는지 확인하기

## 더 학습하면 좋은 개념

- **Behavioral cloning의 분포 이동**: 학습 때 못 본 상황에서 오차가 쌓이는 이유를 알면 데이터 수집 방법이 달라집니다.
- **순열검정**: 서로 독립이 아닌 결정 로그를 라운드 단위로 비교할 때 씁니다.
- **Jensen-Shannon divergence**: 두 행동 분포의 차이를 재는 값이며, 상황별로 나눠 봐야 하는 이유를 이해해야 합니다.
- **멱등성**: 같은 저장 요청이 두 번 와도 한 번만 처리하게 하는 설계입니다.

## 참고 자료

- [SciPy: jensenshannon](https://docs.scipy.org/doc/scipy/reference/generated/scipy.spatial.distance.jensenshannon.html)
- [SciPy: permutation_test](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.permutation_test.html)
- [Ollama: OpenAI compatibility](https://docs.ollama.com/api/openai-compatibility)
- [Spring Framework: Transaction Management](https://docs.spring.io/spring-framework/reference/data-access/transaction.html)
