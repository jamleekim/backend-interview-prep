## 1. 문제 배경

Kafka는 pull 기반 + 매우 높은 처리량을 가지기 때문에 **Consumer → DB 직결 구조는 매우 취약**하다.

```
consumer poll 속도 >> DB write throughput
```

|증상|원인|
|---|---|
|DB connection pool exhaustion|Consumer가 너무 빠르게 INSERT 시도|
|insert latency 증가|DB 처리 한계 초과|
|transaction timeout / lock contention|동시 write 과다|
|consumer lag 폭증|DB 병목으로 처리 지연|

---

## 2. 위험한 구조 vs 안정적인 구조

### ❌ 위험한 구조 (Kafka → DB 직결)

```
Kafka Topic → Consumer → DB INSERT
```

### ✅ 안정적인 구조 (권장 아키텍처)

```
Kafka Topic
     │
     ▼
Kafka Consumer (poll loop)
     │
     ▼
Internal Queue (Buffer)     ← Backpressure 제어 포인트
     │
     ├──────────┬──────────┐
     ▼          ▼          ▼
  Worker 1   Worker 2  Worker N     ← concurrency 제한
     │          │          │
     └──────────┴──────────┘
                │
                ▼
          Batch Writer              ← 단건 → batch로 효율화
                │
                ▼
               DB
```

**핵심 포인트:** Consumer와 DB를 내부 Queue로 분리해 속도 차이를 흡수한다.

---

## 3. Backpressure 제어 전략

### Queue 기반 Backpressure (가장 일반적)

```
queue size > threshold  →  consumer.pause()
queue size < threshold/2  →  consumer.resume()
```

Queue = 압력 게이지 역할. Queue가 꽉 차면 Kafka ingestion을 멈춰 DB를 보호한다.

### Circuit Breaker 기반 Backpressure

```
DB 정상  →  Circuit CLOSED  →  consumer 계속 처리
DB 장애 (timeout, deadlock 등)  →  Circuit OPEN  →  consumer.pause()
DB 회복  →  Circuit HALF_OPEN → CLOSED  →  consumer.resume()
```

> Circuit Breaker + pause/resume 조합이 DB 과부하를 막는 가장 세련된 실무 기법이다.

### 두 전략의 비교

|전략|DB 보호|구현 난이도|실무 적용성|
|---|---|---|---|
|Queue 기반 Backpressure|✅ 매우 좋음|낮음|매우 높음|
|Circuit Breaker|✅ 매우 좋음|중간|높음|
|**두 가지 조합**|✅✅ 최고|중간|실무 권장|

---

## 4. pause/resume 핵심 주의사항

### ❌ 잘못된 구현 — rebalance 발생

java

```java
consumer.pause();
Thread.sleep(60_000);   // poll 없음 → max.poll.interval.ms 초과 → rebalance!
consumer.resume();
```

### ✅ 올바른 구현 — poll은 유지하되 처리만 중단

java

```java
while (paused) {
    consumer.poll(Duration.ofMillis(0));  // poll은 계속 (rebalance 방지)
    Thread.sleep(1000);
}
```

> Spring Kafka의 `container.pause()`는 poll은 유지하고 record dispatch만 중단하므로 안전하다.

---

## 5. 전체 동작 시나리오

|상황|동작 흐름|
|---|---|
|**정상**|poll → Queue → Worker → Batch Insert → DB → offset commit|
|**DB 느려짐**|Queue 쌓임 → threshold 초과 → `pause()` → DB 보호|
|**DB 장애**|timeout → Circuit OPEN → `pause()`|
|**DB 회복**|Circuit CLOSED + Queue 정상 → `resume()`|

---

## 6. Spring Kafka 실무 구현 코드

### 6-1. Consumer — Queue에만 적재

java

```java
@KafkaListener(id = "order-consumer", topics = "order-topic", groupId = "order-group")
public void consume(OrderEvent event) {
    queue.offer(event);  // DB 작업은 Worker가 담당
}
```

### 6-2. pause/resume 제어

java

```java
@Component
public class KafkaConsumerController {
    private final KafkaListenerEndpointRegistry registry;

    public void pause(String listenerId) {
        MessageListenerContainer container = registry.getListenerContainer(listenerId);
        if (container != null && container.isRunning()) {
            container.pause();
        }
    }

    public void resume(String listenerId) {
        MessageListenerContainer container = registry.getListenerContainer(listenerId);
        if (container != null && container.isContainerPaused()) {
            container.resume();
        }
    }
}
```

### 6-3. Queue 기반 Backpressure 모니터

java

```java
@Scheduled(fixedDelay = 1000)
public void monitor() {
    int size = queue.size();
    if (size > THRESHOLD)          controller.pause("order-consumer");
    if (size < THRESHOLD / 2)      controller.resume("order-consumer");
}
```

### 6-4. Circuit Breaker 연동 모니터

java

```java
@Scheduled(fixedDelay = 1000)
public void monitor() {
    if (circuitBreaker.getState() == CircuitBreaker.State.OPEN) {
        controller.pause("order-consumer");
    } else if (circuitBreaker.getState() == CircuitBreaker.State.CLOSED) {
        controller.resume("order-consumer");
    }
}
```

### 6-5. Worker Pool — Batch Insert

java

```java
private void process() {
    while (true) {
        try {
            OrderEvent event = queue.take();
            repository.insert(event);   // batch insert 권장
        } catch (Exception e) {
            // retry or DLQ
        }
    }
}
```

### 6-6. Offset Commit 전략 (At-Least-Once 보장)

```
DB INSERT 성공 → offset commit
```

DB INSERT 전에 commit하면 장애 시 유실 발생. **반드시 INSERT 성공 후 commit**해야 한다.

---

## 7. 실무 튜닝 파라미터

|항목|권장 설정|비고|
|---|---|---|
|`max.poll.records`|500|한 번에 가져올 메시지 수|
|Queue capacity|10,000|Backpressure threshold의 기준|
|Worker threads|DB connection pool / 2|connection 경합 방지|
|Batch size|100 ~ 1,000|DB write throughput 10~100배 향상|
|Consumer concurrency|3|`@KafkaListener(concurrency = "3")`|

---

## 8. 3단계 보호 레이어 요약

```
Layer 1 — Internal Queue     : 속도 흡수 (Consumer ↔ DB 속도 차이 완충)
Layer 2 — Worker Pool        : DB concurrency 제한
Layer 3 — Backpressure       : Kafka ingestion 제어 (pause/resume)
```

**최종 권장 조합**

```
Queue Backpressure  +  Circuit Breaker  +  pause/resume  +  Batch Insert
```

## 전체 동작 시나리오 요약
```
[정상]
Kafka → Consumer poll → Queue push → Worker batch insert → DB → Offset commit

[DB 느려짐]
DB latency 증가 → Queue 쌓임 → threshold 초과 → consumer.pause() → DB 보호

[DB 장애]
DB timeout → Circuit Breaker OPEN → consumer.pause()

[Recovery]
Queue 정상 + Circuit CLOSED → consumer.resume()
```

---

## 핵심 요약

> **가장 안정적인 Kafka → DB write 패턴**
> `Queue Backpressure` + `Circuit Breaker` + `pause/resume` 조합
```
Kafka → Consumer → Internal Queue → Worker Pool → Batch Insert → DB
```

- `Consumer`와 `DB`를 분리해 속도 차이를 흡수
- `Queue full` 또는 `Circuit Breaker OPEN` 시 `consumer.pause()` 호출
- DB 회복 시 `consumer.resume()`으로 재개