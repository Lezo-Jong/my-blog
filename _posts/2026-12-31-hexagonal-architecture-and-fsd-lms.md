---
layout: post
title: "코드는 어디에 둘 것인가: 헥사고날 아키텍처와 FSD로 LMS 나누기"
date: 2026-12-31 09:00:00 +0900
categories: [git]
tags: [architecture, hexagonal, ddd, domain-event, archunit, fsd, nextjs, spring]
mermaid: true
---

## 들어가며

기능이 늘어날수록 "이 코드는 어느 파일에 둬야 하지?"라는 질문이 자주 나옵니다. 정답이 없어서 팀마다 다르게 두면, 어느새 결제 코드가 수강 코드의 저장소를 직접 부르고 화면 컴포넌트가 서로를 마구 가져오는 상태가 됩니다. 이번 수업은 같은 LMS(수강 신청과 결제)를 소재로 **백엔드와 프론트엔드가 각각 코드의 위치를 정하는 기준**을 다뤘습니다.

| 영역 | 구조 | 핵심 질문 |
|------|------|-----------|
| 백엔드 (Spring) | 계층 + 포트와 어댑터 + 컨텍스트 분리 | 어떤 코드가 무엇을 알아도 되는가? |
| 프론트엔드 (Next.js) | Feature-Sliced Design (FSD) | 어떤 코드가 어디까지 참조해도 되는가? |

둘 다 결국 같은 질문입니다. **의존의 방향을 정하고, 어길 수 없게 도구로 검사한다**는 것이 이번 수업의 공통 주제였습니다.

## 1. 백엔드: 의존은 안쪽으로만

수강(enrollment), 결제(payment), 강좌(course) 세 컨텍스트가 있고, 각 컨텍스트는 같은 네 계층으로 나눕니다.

```text
com.wanted.lms
├── course / enrollment / payment      (컨텍스트마다 아래 구조가 반복된다)
│   ├── presentation     컨트롤러, 요청 객체 (HTTP를 다룬다)
│   ├── application      usecase(밖에 여는 문), service(흐름 조립), port(바라는 것)
│   ├── domain           model(업무 규칙), repository(저장 계약), event
│   └── infrastructure   persistence(JPA), adapter, event, gateway (바깥 세부사항)
└── global                공통 (도메인 이벤트 인터페이스 등)
```

| 계층 | 맡은 일 | 알아도 되는 것 |
|------|---------|----------------|
| domain | 업무 규칙, 상태 변화 | 아무것도 모른다 (Spring, JPA도 모른다) |
| application | 업무 흐름 조립 | domain과 port(인터페이스)만 안다 |
| presentation | HTTP 요청을 UseCase 호출로 변환 | UseCase와 요청·응답 객체 |
| infrastructure | DB, 외부 시스템, 이벤트 처리 | 모두 안다. 포트를 구현한다 |

```mermaid
flowchart LR
    P["presentation (컨트롤러)"] --> U["application (UseCase, Service)"]
    U --> D["domain (모델, 저장 계약)"]
    I["infrastructure (JPA, 어댑터)"] -. "포트와 계약을 구현" .-> U
    I -. "구현" .-> D
```

### 포트와 어댑터: 바깥 세부사항을 교체 가능하게

결제 서비스는 외부 결제 시스템을 직접 부르지 않고 `PaymentGatewayPort`라는 인터페이스만 압니다. 구현체는 infrastructure에 있는 어댑터입니다.

```java
// 예시 코드 (수업 코드를 단순화)
public interface PaymentGatewayPort {
    PaymentResult pay(Long paymentId, int amount);

    record PaymentResult(boolean approved, String failureReason) { }
}
```

수업에서는 2초 뒤 승인하거나 한도 초과로 거절하는 가짜 어댑터를 썼습니다. 실제 PG사(토스페이먼츠 등)를 붙일 때는 그 회사 API를 부르는 어댑터를 새로 만들면 되고 서비스는 그대로입니다. 저장소도 같은 방식입니다. 도메인 모델(`Payment`)은 순수 자바 객체이고, JPA 엔티티(`PaymentJpaEntity`)와는 어댑터가 서로 변환해 줍니다. DB 구조도 "바깥 세부사항"이라는 관점입니다.

## 2. 컨텍스트 사이: 공개한 문으로만 부른다

결제는 "이 수강을 얼마에 결제할 수 있나?"를 수강 관리에게 물어야 합니다. 여기서 가장 쉬운 선택은 수강의 Repository를 직접 불러 상태를 읽는 것이지만, 그러면 수강의 저장 방식이 바뀔 때 결제까지 흔들립니다.

- **결제가 원하는 것을 결제의 말로 적습니다.** `EnrollmentPort`는 `PayableEnrollment`(수강 번호, 금액, 결제 가능 여부)만 돌려줍니다.
- **어댑터가 번역합니다.** `EnrollmentAdapter`는 수강 관리가 공개한 `EnrollmentQueryUseCase`만 두드려서 수강의 말(상태 "APPLIED")을 결제의 말(payable = true)로 바꿉니다. 이 번역 층이 **ACL(Anti-Corruption Layer)**입니다. 수강 모델이 바뀌어도 고칠 곳은 이 클래스 하나입니다.
- **수강이 아는 결제의 것은 이벤트뿐입니다.** 결제 완료·실패 이벤트를 듣고 수강을 승인하거나 거부합니다.

| 호출하는 쪽 | 부르는 방법 |
|-------------|-------------|
| 결제 → 수강 | 수강의 공개 UseCase (EnrollmentPort와 어댑터를 통해서) |
| 수강 → 강좌 | 강좌의 공개 UseCase (CoursePort와 어댑터) |
| 수강 → 결제 | 결제가 공개한 **도메인 이벤트**를 듣기만 한다 |

수강 관리가 나중에 다른 서버로 분리되면 HTTP로 부르는 어댑터로 바꾸면 되고, 결제의 서비스와 포트는 그대로 둘 수 있습니다.

## 3. 도메인 이벤트: 기록하고, 저장하고, 발행하고, 커밋 뒤에 반응한다

"결제하기"는 외부 결제 시스템을 기다려야 해서 오래 걸립니다. 그래서 요청은 결제를 시작한 것까지만 처리하고 **202 Accepted**로 바로 응답하고, 결과는 이벤트로 이어집니다.

```mermaid
sequenceDiagram
    participant S as 수강생
    participant P as 결제 서비스
    participant E as 수강 관리
    participant G as 결제 시스템
    S->>P: 결제하기 (POST /payments)
    P->>E: 이 수강을 얼마에 결제할 수 있나? (Port)
    P->>P: 결제 저장 (STARTED) + 결제 시작됨 이벤트
    P-->>S: 202 Accepted (paymentId)
    Note over P,G: 커밋 후, 다른 스레드(@Async)
    P->>G: 결제 요청 (약 2초)
    G-->>P: 승인 / 거절
    P->>E: 결제 완료됨 / 결제 실패됨 이벤트
    E->>E: 수강 승인 / 거부 (+ 거부면 자리 반환)
```

설계에서 눈여겨볼 점은 이벤트를 다루는 **순서**입니다.

1. **도메인은 기록만 합니다.** `Payment.complete()` 같은 메서드가 상태를 바꾸면서 이벤트를 목록에 기록해 두고, Spring의 이벤트 발행기는 모릅니다.
2. **서비스가 저장한 뒤에 발행합니다.** 저장이 실패했는데 이벤트만 나가면 "없는 결제에 수강이 승인되는" 일이 생기기 때문입니다.
3. **듣는 쪽은 커밋된 뒤에만 반응합니다.** `@TransactionalEventListener(phase = AFTER_COMMIT)`로, 롤백된 결제에는 반응하지 않습니다.
4. **`@Async`로 새 트랜잭션에서 처리합니다.** 수강 쪽이 실패해도 이미 끝난 결제는 그대로입니다.

```java
// 예시 코드 (수업 코드를 단순화)
@Async
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void on(PaymentCompletedEvent event) {
    enrollmentCommandUseCase.approve(event.enrollmentId());   // 이벤트를 UseCase 호출로 바꾼다
}
```

이벤트로 이어지기 때문에 상태가 잠시 어긋나는 구간도 있습니다. 프론트 쪽 교안에 정리된 상태 대응표는 다음과 같습니다.

| 결제 상태 | 수강 상태 | 남은 자리 |
|-----------|-----------|-----------|
| STARTED (진행 중) | APPLIED (신청) | 신청할 때 한 자리 차감 |
| COMPLETED (완료) | APPROVED (승인) | 그대로 유지 |
| FAILED (실패) | REJECTED (거부) | 한 자리 반환 |

그래서 프론트는 결제 요청을 보낸 뒤 결제 번호로 1초마다 결과를 조회하고, 조회가 실패하면 반복을 멈추되 결제를 다시 요청하지 않고 같은 번호로 결과만 다시 확인합니다.

### 수업용 단순화에서 배운 한계

수업 코드는 결제 시스템을 기다리는 2초 동안 **트랜잭션(DB 연결)을 쥐고 있습니다.** 결제가 몰리면 연결 풀이 바닥날 수 있고, 실서비스라면 결제 시스템 호출은 트랜잭션 밖으로 빼고 결과 저장만 트랜잭션으로 묶습니다. 구조를 배우려고 일부러 단순하게 만든 부분이라는 점을 코드 주석이 직접 알려 줍니다.

## 4. 아키텍처 규칙을 테스트로 지키기 (ArchUnit)

규칙이 문서에만 있으면 시간이 지나며 깨집니다. 그래서 ArchUnit으로 "의존은 안쪽으로만"을 테스트로 만들었고, 이 테스트는 DB와 Spring 없이 빠르게 돕니다.

| 규칙 | 의미 |
|------|------|
| domain은 application, infrastructure, presentation을 모른다 | 안쪽이 바깥을 알면 안 된다 |
| domain은 Spring과 JPA를 모른다 | 업무 규칙이 프레임워크에 묶이지 않는다 |
| application은 어댑터와 JPA를 모른다 | 서비스는 포트만 안다 |
| 컨트롤러는 도메인 모델과 저장소를 모른다 | 컨트롤러는 UseCase만 부른다 |
| 강좌는 수강과 결제를 모른다 | 컨텍스트 사이 방향 고정 |
| 수강은 강좌의 공개 UseCase만, 결제의 이벤트만 안다 | 공개한 문으로만 접근 |
| 결제는 수강의 공개 UseCase만 안다 | 위와 같다 |

수업에서는 일부러 규칙을 깨 보는 실습도 했습니다. 예를 들어 도메인 클래스에 `@Entity`를 붙이거나, 수강 서비스가 강좌의 Repository를 직접 주입받으면 테스트가 실패합니다. 규칙이 "느낌"이 아니라 **실행되는 검사**가 되는 경험이었습니다.

## 5. 프론트엔드: Feature-Sliced Design (FSD)

프론트에도 같은 고민이 있습니다. 강좌 카드 아래의 "수강 신청" 버튼은 화면에서는 카드 안에 있지만, 코드에서는 세 곳이 역할을 나눕니다. 카드(`CourseCard`)는 강좌를 보여 주고, 버튼(`EnrollCourseButton`)은 신청을 처리하며, 둘을 잇는 곳은 위젯(`CourseCatalog`)입니다.

### 파일 경로를 읽는 세 가지 질문

```text
src / features / enroll-course / model / use-enroll-course.ts
      레이어      슬라이스         세그먼트   파일
```

| 구분 | 질문 |
|------|------|
| 레이어 | 어떤 책임을 맡고, 어디까지 참조할 수 있나? |
| 슬라이스 | 어떤 업무를 함께 바꾸나? |
| 세그먼트 | 그 안에서 어떤 일을 하나? (api, model, ui 등) |

### 레이어와 참조 방향

| 레이어 (위 → 아래) | 이 프로젝트의 책임 | 예 |
|---------------------|--------------------|-----|
| _app | 공통 레이아웃과 캐시 제공 | RootLayout, QueryProvider |
| _pages | 주소별 화면 구성 | CoursesPage |
| widgets | 목록 조회와 항목별 행동 연결 | CourseCatalog |
| features | 사용자 행동 처리 (신청, 결제) | EnrollCourseButton |
| entities | 강좌, 수강, 결제의 데이터와 표현 | Course, CourseCard, isCourseFull |
| shared | HTTP, 표시 형식, 기본 UI | http, formatWon, Button |

규칙은 하나입니다. **다른 슬라이스를 참조할 때는 아래 레이어로만 향합니다.** Next.js가 루트의 `app/`에서 주소를 찾기 때문에, FSD의 App과 Pages 이름에는 밑줄(`_app`, `_pages`)을 붙여 충돌을 피했습니다.

### 카드가 버튼을 가져오지 않는 법: 자리(slot) 넘기기

카드가 버튼을 직접 import하면 `entities → features`로 의존 방향이 뒤집힙니다. 그래서 카드는 `actionSlot`이라는 자리에 **전달받은 React 요소**를 그리기만 하고, 어떤 요소를 넣을지는 위젯이 정합니다.

```tsx
// 예시 코드 (수업 코드를 단순화): 위젯이 카드에 넣을 행동을 결정한다
<EnrollmentRow
  enrollment={enrollment}
  actionSlot={
    <PayEnrollmentButton enrollmentId={enrollment.enrollmentId} payable={enrollment.status === "APPLIED"} />
  }
/>
```

이렇게 하면 화면에서의 포함 관계와 코드의 의존 방향을 따로 설계할 수 있습니다. 마감 여부 같은 "강좌에 대한 판단"은 `isCourseFull` 하나로 엔티티에 두어 카드와 버튼이 같은 기준을 쓰고, 실제 정원 검증은 서버가 맡습니다.

### 공개 API: index.ts로 열어 둔 것만 가져온다

슬라이스의 `index.ts`는 "다른 곳에서 써도 된다"고 허용한 항목의 목록입니다. 위젯이 `@/entities/course/model/course` 같은 내부 파일을 직접 가져오면 파일을 옮길 때 위젯까지 고쳐야 하므로, `@/entities/course`로만 가져옵니다.

### 신청과 결제 뒤의 캐시 갱신

TanStack Query를 쓰면서, **조회 방법은 엔티티에 모으고 행동의 후처리는 기능에 둡니다.** 신청에 성공하면 강좌와 수강 관련 캐시를 무효화해서 목록이 다시 조회되게 합니다. 결제는 202를 받은 뒤 결제가 진행 중일 때만 1초 간격으로 조회합니다.

### 새 코드는 어디에 둘까

| 바뀌는 요구 | 먼저 볼 위치 | 근거 |
|-------------|--------------|------|
| 강좌 목록의 안내 문구 | _pages/courses/ui | 이 페이지에만 필요하다 |
| 강좌 마감 표시 기준 | entities/course/model | 카드와 버튼이 같은 판단을 쓴다 |
| 신청 성공 후 갱신할 데이터 | features/enroll-course/model | 신청 행동의 후처리다 |
| 카드 아래에 넣을 버튼 | widgets/course-catalog/ui | 카드와 행동을 함께 아는 곳이다 |
| 모든 기본 버튼의 모서리 모양 | shared/ui | 업무 지식 없이 바꿀 수 있다 |

FSD 2.1의 "Pages First" 관점도 함께 배웠습니다. 한 화면에서만 쓰는 코드는 일단 그 페이지에 두고, 여러 화면이 같은 업무를 공유하게 되면 분리를 검토합니다. 수업 예제는 각 레이어의 역할을 비교하려고 일부러 잘게 나눴고, "한 곳에서만 쓰는 슬라이스" 검사를 꺼 두었습니다. 모든 프로젝트에 여섯 레이어를 만들 필요는 없습니다.

### 규칙 위반은 Steiger가 알려 준다

백엔드의 ArchUnit처럼 프론트에도 검사 도구(Steiger)가 있어서 `npm run fsd`로 import 방향과 공개 API 사용을 검사합니다. 자주 만난 메시지와 해결 방법은 이렇습니다.

| 메시지 | 의미 | 해결 |
|--------|------|------|
| Forbidden import from higher layer | 위 레이어를 참조했다 | 위젯에서 조립해 아래로 넘긴다 |
| Forbidden cross-import | 같은 레이어의 다른 슬라이스를 직접 참조했다 | 둘을 함께 쓰는 상위 슬라이스에서 조합한다 |
| Forbidden sidestep of public API | 내부 파일을 직접 참조했다 | 필요한 항목을 index.ts로 공개한다 |

이 검사는 import 구조만 봅니다. 업무상 적절하게 나눴는지는 사람이 판단해야 합니다.

## 정리

| | 백엔드 | 프론트엔드 |
|---|--------|-----------|
| 나누는 기준 | 계층, 컨텍스트 | 레이어, 슬라이스, 세그먼트 |
| 의존 규칙 | 안쪽으로만, 다른 컨텍스트는 공개한 문으로만 | 아래 레이어로만, 슬라이스는 index.ts로만 |
| 어길 때 | ArchUnit 테스트 실패 | Steiger 검사 실패 |
| 같은 발상 | 오래 가는 것을 안쪽에, 자주 바뀌는 세부사항을 바깥에 | 자주 바뀌는 화면을 위에, 공통 기반을 아래에 |

이번 수업의 핵심은 "좋은 구조"를 외우는 것보다 **어떤 코드가 무엇을 알아도 되는지를 정하고, 그 약속을 자동으로 검사하는 습관**이었습니다. 프론트의 `Course`는 백엔드가 목록에 주는 `CourseView`의 모양이지만, 백엔드의 애그리거트나 커맨드 수로 프론트의 슬라이스 개수를 정하지는 않는다는 점도 기억해 둘 만합니다.

## 더 학습하면 좋은 개념

- **Outbox 패턴과 이벤트 신뢰성**: 수업의 이벤트는 같은 서버 안의 메모리 이벤트라서 서버가 죽으면 유실될 수 있습니다. 서비스가 분리되면 이벤트를 DB에 함께 저장하고 별도로 발행하는 방식이 필요합니다.
- **사가(Saga)와 보상 트랜잭션**: 결제 실패 시 자리를 반환하는 흐름은 작은 사가입니다. 여러 서비스에 걸친 일관성을 맞추는 일반적인 방법입니다.
- **CQRS**: 수업 코드가 CommandService와 QueryService를 나눈 이유입니다. 읽기와 쓰기 모델을 분리하는 사고를 더 깊이 볼 수 있습니다.
- **모듈러 모놀리스**: 컨텍스트를 나누되 한 서버로 배포하는 방식으로, 마이크로서비스로 가기 전의 현실적인 단계입니다.
- **의존성 역전 원칙(DIP)**: 포트와 어댑터가 성립하는 근본 원리입니다.

## 참고 자료

- [Feature-Sliced Design 공식 문서](https://feature-sliced.design/docs)
- [ArchUnit 공식 사이트](https://www.archunit.org/)
- [Spring Framework 공식 문서 - 트랜잭션 바인딩 이벤트 리스너](https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html)
- [TanStack Query 공식 문서 - 쿼리 무효화](https://tanstack.com/query/latest/docs/framework/react/guides/query-invalidation)
- [Hexagonal Architecture (Alistair Cockburn)](https://alistair.cockburn.us/hexagonal-architecture/)
