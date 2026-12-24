---
layout: post
title: "서버 안을 들여다보는 법: Actuator, Prometheus, Grafana, Loki로 만드는 관측 가능성(Observability)"
date: 2026-12-24 14:30:00 +0900
categories: [git]
tags: [observability, actuator, micrometer, prometheus, grafana, loki, alerting, k6]
mermaid: true
---

## 들어가며

서버를 배포하고 나면 "지금 잘 돌아가고 있나?"라는 질문에 답할 방법이 필요합니다. 사용자가 "결제가 안 돼요"라고 말해 줄 때까지 기다리면 이미 늦습니다. **관측 가능성(Observability)**은 서버가 밖으로 내보내는 신호(메트릭, 로그)를 보고 안에서 무슨 일이 벌어지는지 알아내는 능력입니다.

이번 수업에서는 수강 신청과 결제 기능이 있는 LMS(학습 관리) 서버 하나를 두고, 모듈을 하나씩 더해 가며 관측 도구를 쌓았습니다. 결제는 외부 결제 시스템을 흉내 낸 가짜 객체가 3초 뒤에 승인하는 구조이고, 스레드 풀(@Async)에서 비동기로 처리합니다. 이 구조 덕분에 "결제 시스템이 거절한다", "결제 대기열이 찬다" 같은 장애를 직접 만들어 볼 수 있습니다.

| 모듈 | 주제 | 답하려는 질문 |
|------|------|---------------|
| 1 | Actuator | 서버가 지금 건강한가? |
| 2 | 메트릭 설계 | 무엇을, 어디서 셀 것인가? |
| 3 | Prometheus, Grafana | 시간 흐름 속에서 한눈에 알아차릴 수 있는가? |
| 4 | Loki, 알람 | 왜 그랬는지 찾고, 사람이 알게 할 수 있는가? |

```mermaid
flowchart LR
    subgraph App["LMS 서버"]
        API["API 포트 8080"]
        MGMT["관리 포트 8081 (Actuator)"]
    end
    MGMT -- "5초마다 수집" --> P["Prometheus"]
    API -- "JSON 로그 전송" --> L["Loki"]
    P --> G["Grafana"]
    L --> G
    G -- "알람" --> S["Slack"]
```

## 1. Actuator: 서버 밖에서 서버 안을 보는 창

Spring Boot Actuator는 의존성 하나(`spring-boot-starter-actuator`)로 서버 상태, 메트릭, 로그 레벨을 HTTP로 볼 수 있게 해 줍니다. 코드를 한 줄도 쓰지 않았는데 메모리, CPU, 스레드 수 같은 메트릭이 60개 가까이 나옵니다.

설정에서 신경 쓴 부분은 "무엇을, 누구에게 여는가"입니다.

```yaml
management:
  server:
    port: 8081            # 관리용 포트를 API 포트(8080)와 분리
  endpoints:
    web:
      exposure:
        include: health, metrics, loggers   # 필요한 것만 연다
  endpoint:
    health:
      show-details: always   # 사내망에만 열리는 포트라서 세부 정보까지 보여 준다
```

| 선택 | 이유 |
|------|------|
| 관리 포트 분리 | API 포트는 인터넷 사용자에게, 관리 포트는 운영자와 모니터링 도구에만 열기 위해서입니다. API 포트로 /actuator를 부르면 404가 나옵니다. |
| 노출 엔드포인트 제한 | heapdump, shutdown처럼 위험한 것은 열지 않습니다. 웹에는 기본적으로 health만 열려 있습니다. |
| health 세부 정보 | 밖에 열린 포트라면 기본값(never)을 유지하고, 사내망 포트에서만 always로 둡니다. |

### 외부 시스템 상태를 health에 더하기

우리 서버는 외부 결제 시스템에 기대고 있습니다. 결제 시스템이 거절 모드가 되면 서버 자체는 멀쩡해도 서비스는 사실상 장애입니다. 그래서 `HealthIndicator`를 구현해 결제 시스템 상태를 health에 포함했습니다.

```java
// 예시 코드 (수업 코드를 단순화)
@Component
@RequiredArgsConstructor
public class PaymentGatewayHealthIndicator implements HealthIndicator {

    private final PaymentGateway paymentGateway;

    @Override
    public Health health() {
        return paymentGateway.isFailMode()
                ? Health.down().withDetail("message", "외부 결제 시스템 거부").build()
                : Health.up().build();
    }
}
```

결제 시스템을 거절 모드로 바꾸고 /actuator/health를 부르면 **503과 DOWN**이 나옵니다. 구성 요소 중 하나라도 DOWN이면 전체가 DOWN이 되기 때문에, 모니터링 도구는 이 503만 보고도 알릴 수 있습니다.

### 재시작 없이 로그 레벨 바꾸기

`loggers` 엔드포인트로 운영 중인 서버의 특정 패키지 로그를 DEBUG로 올렸다가 되돌릴 수 있습니다. 원인 조사가 끝나면 반드시 되돌려야 합니다. DEBUG 로그는 양이 많기 때문입니다.

### 모듈 1에서 발견한 문제

정원이 가득 찬 강좌에 신청하면 500이 응답되고 메트릭에도 서버 오류로 잡혔습니다. 이는 정상적인 거절인데 서버 오류로 세어지는 문제이고, 다음 모듈에서 고칩니다.

## 2. 메트릭 설계: 무엇을, 어디서 셀 것인가

Actuator의 기본 메트릭(`http.server.requests` 등)에는 우리 서비스의 **도메인**이 없습니다. "결제 API만 느려졌나?"를 보려면 직접 측정 지점을 만들어야 합니다. 같은 Micrometer 위에서 지점별로 다른 도구를 썼습니다.

| 측정 지점 | 메트릭 | 무엇을 재는가 |
|-----------|--------|---------------|
| Interceptor (모든 API) | lms.api{domain, api, status} | 도메인별 API 요청 수와 응답 시간 |
| AOP (*Service 메서드) | lms.command{domain, command, exception} | 서비스 메서드(수강 신청, 결제 등) 처리 시간 |
| AOP (@ExternalSystem) | lms.external{system, exception} | 외부 시스템 호출 시간 |
| RestControllerAdvice | lms.api.errors{domain, status, exception} | 오류 수 (오류율 계산용) |
| 도메인 코드 | lms.payment.results{result} | 결제 완료 / 실패 수 |

```java
// 예시 코드: AOP로 메서드 앞뒤에서 시간을 잰다 (수업 코드를 단순화)
@Around("within(com.wanted.lms..*Service)")
public Object command(ProceedingJoinPoint pjp) throws Throwable {
    Timer.Sample sample = Timer.start(meterRegistry);
    String exception = "none";
    try {
        return pjp.proceed();
    } catch (Throwable e) {
        exception = e.getClass().getSimpleName();
        throw e;
    } finally {
        sample.stop(Timer.builder("lms.command").tag("exception", exception).register(meterRegistry));
    }
}
```

### 이 모듈에서 얻은 설계 기준

- **Interceptor가 아니라 AOP가 필요한 곳이 있습니다.** 결제 완료 처리는 웹 요청이 아니라 @Async 스레드에서 돕니다. Interceptor는 웹 요청만 보기 때문에 이 구간은 AOP로만 잴 수 있습니다.
- **정상적인 거절은 4xx로 응답합니다.** 정원 초과를 409로 바꾸자, 서버 오류율(5xx 수 ÷ 전체 요청 수)에 섞여 진짜 장애를 가리는 일이 사라졌습니다.
- **태그에는 경로 패턴을 씁니다.** /payments/1 같은 실제 값을 태그로 쓰면 id마다 시계열이 생겨 메트릭이 끝없이 늘어납니다. 이것이 카디널리티 문제이고, /payments/{paymentId} 같은 패턴을 넣어야 합니다.
- **"실패"의 뜻은 도메인만 압니다.** 결제 시스템이 거절해도 API는 202로 성공합니다. Advice도 Interceptor도 모르는 실패이므로, 서비스 코드에서 직접 센 카운터가 필요합니다. 결제 성공률은 completed ÷ (completed + failed)로 계산합니다.

## 3. Prometheus와 Grafana: 시간 축에 쌓고 한 화면에 모으기

Actuator의 숫자는 지금 이 순간의 값입니다. 시간에 따른 변화를 보려면 값을 주기적으로 가져가 저장하는 도구가 필요하고, 그 역할이 Prometheus입니다.

### 연결하기

1. 의존성 추가: `micrometer-registry-prometheus`를 더하면 /actuator/prometheus에 Prometheus 형식으로 노출됩니다. 코드는 Micrometer에만 의존하므로 자바 코드는 바꿀 것이 없습니다.
2. Prometheus 설정에서 수집 대상을 지정합니다. 관리 포트(8081)에만 열려 있으므로 거기를 가리킵니다.

```yaml
global:
  scrape_interval: 5s      # 수업용. 기본값(1분)이면 그래프가 너무 늦게 움직인다.
scrape_configs:
  - job_name: lms
    metrics_path: /actuator/prometheus
    static_configs:
      - targets: ['localhost:8081']
```

수집이 되는지는 Prometheus의 targets 화면에서 lms가 UP인지로 확인합니다.

### PromQL로 읽기

Counter는 계속 쌓이는 값이라 그대로 보지 않고 `rate()`로 "초당 얼마나 늘었나"를 봅니다.

```text
# 최근 1분 동안 초당 결제 결과 수
sum by (result) (rate(lms_payment_results_total[1m]))

# 외부 결제 시스템 응답 시간 p95
histogram_quantile(0.95, sum by (le) (rate(lms_external_seconds_bucket{system="payment-gateway"}[1m])))
```

p95 같은 백분위를 계산하려면 구간(bucket)별 개수가 필요해서, 설정에서 `percentiles-histogram`을 켜 두어야 합니다. 이때 실제 응답 시간은 3.0초인데 p95는 3.2초쯤으로 나옵니다. 히스토그램 구간 안에서 비율로 어림하기 때문이고, 평균(_sum ÷ _count)은 3.0으로 정확히 나옵니다.

### Grafana 대시보드 구성

대시보드는 "지금 괜찮은가?"에서 시작해 원인 쪽으로 내려가도록 위에서 아래로 짰습니다.

| 영역 | 보는 것 |
|------|---------|
| 한눈에 보기 | 서버 상태(up), 초당 요청, 5xx 오류율, API p95, 결제 성공률, 결제 대기 수 |
| API (RED) | 요청 수(Rate), 오류(Errors), 응답 시간(Duration): 수강생이 느끼는 것 |
| 결제 비즈니스 지표 | 수강 신청 → 결제하기 → 결제 완료 흐름, 결제 성공률 추이 |
| 시간은 어디서 쓰나 | Command 처리 시간, 외부 시스템 응답 시간, DB 커넥션 풀 |
| 자원 (USE) | @Async 스레드와 큐, 힙 메모리, CPU, GC 정지 시간, 경고·오류 로그 수 |

평균 응답 시간만 보면 느린 꼬리가 숨습니다. 그래서 같은 패널에 평균, p50, p95, p99를 함께 그렸습니다.

### k6로 부하를 걸어 보기

대시보드가 움직이려면 트래픽이 있어야 해서 k6로 가상 수강생을 돌렸습니다. 동시 사용자를 5, 10, 20, 40명으로 단계별로 늘리면서, 단계마다 SLO(서비스 약속)를 지키는지 판정했습니다. 결제하기부터 결과 확인까지 p95 5초, 실패율 1% 미만, 강좌 목록 p95 0.3초가 기준이었습니다. 스레드 풀(코어 4, 최대 8, 큐 20)은 일부러 작게 잡아서, 40명 단계에서 큐가 차고 결제 요청이 거절되는 모습을 볼 수 있습니다.

## 4. Loki: 로그를 데이터로 쓰기

메트릭은 "얼마나"를 알려 주지만 "왜, 어느 결제가"는 모릅니다. 그 답은 로그에 있습니다. 로그는 쌓는 것보다 **다시 찾는 것**이 일이어서, 찾을 수 있게 세 가지를 정하고 썼습니다.

| 기준 | 내용 |
|------|------|
| 레벨 = 중요도 | ERROR는 사람이 고치고, WARN은 많아지면 보고, INFO는 세어서 씁니다. 결제 시스템이 거절한 것은 우리 코드의 오류가 아니므로 ERROR가 아니라 WARN으로 남겼습니다. |
| key = 거르고 세는 이름 | 값은 문장 속이 아니라 JSON 필드(courseId, paymentId, amount, event 등)로 남깁니다. 같은 뜻은 어디서나 같은 이름을 씁니다. |
| 라벨로 좁히고 필드로 거르기 | 라벨은 값의 종류가 적은 것(app, instance, level)만 씁니다. |

라벨에 paymentId처럼 값이 많은 것을 쓰면 값마다 스트림이 생겨 Loki가 버티지 못합니다. 메트릭의 카디널리티와 같은 교훈입니다.

### 요청 하나, 사람 한 명을 따라가기

`requestId`(요청마다 새로 만든 UUID)와 `userId`(가명 ID)를 MDC에 넣어 두면 그 요청의 모든 로그에 자동으로 붙습니다.

```java
// 예시 코드 (수업 코드를 단순화)
MDC.put("requestId", UUID.randomUUID().toString());
MDC.put("userId", currentUserId(request));   // 인증이 정한 값. 클라이언트가 보낸 값을 그대로 믿지 않는다.
// 요청이 끝나면 반드시 MDC.remove(...) : 스레드는 다음 요청에 다시 쓰이기 때문
```

두 가지 함정이 있었습니다.

- **MDC는 스레드마다 따로입니다.** @Async 스레드로 넘어가면 비어 있으므로, `TaskDecorator`로 작업을 넘길 때 MDC를 함께 복사해야 결제 완료 로그에도 requestId가 남습니다.
- **개인정보는 로그에 넣지 않습니다.** 이름 대신 가명 ID만 남기고, 누구인지는 DB에서 enrollmentId로 찾습니다.

### LogQL로 찾고 세기

```text
{app="lms", level="WARN"}                         # 라벨로 WARN 스트림만 고른다
{app="lms"} | json | userId="user-1"             # 한 사람의 행동을 시간 순서로
{app="lms"} | json | requestId="..."             # 요청 하나의 흐름 (CS 문의 대응)
sum(sum_over_time({app="lms"} | json | event="결제 실패됨" | unwrap amount [1h]))   # 결제 실패로 놓친 금액
```

로그도 숫자로 바꿀 수 있습니다. 강좌 조회 → 수강 신청 → 결제 완료의 **퍼널**과 전환율, 많이 본 강좌, 결제 실패로 놓친 금액이 그 예입니다. "결제가 좀 실패했다"보다 "15분 동안 몇 원 놓쳤다"로 말하면 우선순위가 바로 정해집니다. 다만 로그로 세는 쿼리는 매번 로그를 읽으므로, 자주 보는 숫자는 메트릭으로 옮기고 로그는 새로 생긴 질문에 쓰는 편이 맞습니다.

## 5. 알람: 사람이 먼저 알게 하기

대시보드는 누가 봐야만 의미가 있습니다. 임계점을 정해 두고 넘으면 Slack으로 알리도록 Grafana 알람을 만들었고, 알람마다 "임계점을 무엇으로 정할까"가 달랐습니다.

| 알람 | 임계점의 근거 | 데이터 출처 |
|------|---------------|-------------|
| 결제 성공률 하락 | 약속(SLO) 90% | Prometheus |
| 결제가 밀린다 | 한계(k6로 잰 용량), 대기열 10 | Prometheus |
| 서버 오류 로그 | 평소(기준선) 0, 0이 아니면 사람이 본다 | Loki |
| 서버가 응답하지 않는다 | 상태(있다 / 없다) | Prometheus |
| API 응답이 느리다 | 약속(SLO) 0.3초 | Prometheus |

실습에서 확인한 점은 이렇습니다.

- **알람은 장애보다 늦습니다.** 결제 시스템을 거절 모드로 켜면 성공률이 임계 아래로 내려가는 데 30초, Pending 1분, 그룹 대기를 합쳐 Slack까지 1분 40초쯤 걸렸습니다. 지표를 평균 내는 창이 길수록 알람은 더 늦습니다.
- **느림은 오류율에 보이지 않습니다.** 결제가 밀려도 결국 모두 완료되므로 성공률과 오류는 그대로이고 대기열만 늘어납니다. 그래서 대기열 알람이 따로 필요합니다. 이때 외부 결제 시스템의 응답 시간은 3초 그대로여서, 원인이 결제사가 아니라 우리 스레드 풀의 처리량이라는 판단 근거가 됩니다.
- **"데이터 없음"을 어떻게 볼지 정해야 합니다.** 서버가 꺼지면 다른 알람들의 값은 "데이터 없음"이 되어 Normal로 처리됩니다. 그래서 up 지표로 만든 생존 알람은 데이터가 없을 때도 울리도록 따로 설정해야 합니다.
- **울리지 않는 알람도 있습니다.** API p95는 결제하기가 202로 바로 응답하기 때문에 부하 40명에서도 10ms 안팎이었습니다. 느림이 어디서 보이는지(여기서는 큐)를 알아야 알맞은 지표에 알람을 걸 수 있습니다.

## 정리

세 가지 도구는 서로 다른 질문에 답합니다. **메트릭은 "얼마나", 로그는 "왜, 어느 결제", DB는 "누가"**입니다. 장애가 나면 알람이 알려 주고, 대시보드에서 범위를 좁히고, 로그에서 원인을 찾고, DB에서 영향받은 사람을 찾는 순서로 이어집니다. 이를 위해서는 처음부터 측정 지점, 태그, 로그 필드 이름을 일관되게 설계해 두어야 한다는 것이 이번 수업의 핵심이었습니다.

## 더 학습하면 좋은 개념

- **SLI / SLO / 에러 버짓**: 알람의 임계점을 "약속"에서 도출하는 방식입니다. 이번에 쓴 결제 성공률 90%, API p95 0.3초가 SLO의 예이고, 에러 버짓까지 알면 알람과 배포 판단의 기준이 명확해집니다.
- **분산 트레이싱 (OpenTelemetry)**: 메트릭과 로그에 이어 관측의 세 번째 축입니다. 서비스가 여러 개로 나뉘면 requestId를 직접 넘기는 방식만으로는 한계가 있습니다.
- **카디널리티 관리**: 태그와 라벨의 값 종류가 시계열 수를 결정합니다. 메트릭과 Loki 모두에서 부딪힌 문제의 근본 원리입니다.
- **히스토그램과 백분위의 오차**: 3.0초가 3.2초로 보인 이유처럼, 버킷 구간이 결과 정확도에 미치는 영향을 이해하면 지표를 해석하기 쉽습니다.
- **알람 설계 (Alertmanager, 알람 피로)**: 알람이 너무 많으면 무시하게 되므로, 알람마다 "사람이 해야 할 일"이 분명한지 따져 봐야 합니다.

## 참고 자료

- [Spring Boot 공식 문서 - Actuator](https://docs.spring.io/spring-boot/reference/actuator/index.html)
- [Micrometer 공식 문서](https://docs.micrometer.io/micrometer/reference/)
- [Prometheus 공식 문서](https://prometheus.io/docs/introduction/overview/)
- [Grafana Loki 공식 문서](https://grafana.com/docs/loki/latest/)
- [Grafana k6 공식 문서](https://grafana.com/docs/k6/latest/)
