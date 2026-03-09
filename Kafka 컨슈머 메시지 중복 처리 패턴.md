
---
## 핵심 원칙

Kafka는 기본적으로 **at-least-once delivery**이므로 중복 소비 가능성은 정상 동작의 일부다. "중복이 절대 발생하지 않게 한다"보다, **중복이 발생해도 시스템 상태가 깨지지 않게 설계**하는 것이 핵심이다.

> 실무 조합: **Idempotent Consumer + Inbox + Outbox + Retry Topic/DLQ + Ordering 보완 + (필요 시) Kafka EOS**

---

## 1. 왜 중복이 생기는가

|원인|상황|
|---|---|
|**offset commit 전 장애**|처리 성공 후 commit 전에 crash → 재기동 시 같은 메시지 재소비|
|**rebalance**|Consumer A 처리 중 rebalance → 다른 Consumer가 같은 offset부터 재처리|
|**producer retry**|ack timeout, network glitch로 producer가 재전송|
|**DLQ/Retry 재처리**|실패 후 재처리 시 일부 반영된 작업이 다시 실행|
|**EOS 오해**|Kafka 내부 exactly-once는 외부 DB/API write에는 적용되지 않음|

---

## 2. 멱등성 (Idempotency) 기본 개념

같은 요청/이벤트를 여러 번 처리해도 **최종 결과가 한 번 처리한 것과 동일**한 성질.

|멱등 O|멱등 X|
|---|---|
|주문 상태를 CONFIRMED로 변경|잔액에 1만 원 더하기|
|쿠폰 상태를 USED로 전이|포인트 100점 적립|

> "Kafka의 중복은 인프라에서 완전히 제거하려 하기보다, 소비자 애플리케이션을 멱등하게 설계해서 흡수하는 것이 일반적입니다."

---

## 3. Idempotent Consumer Pattern

가장 기본이자 가장 많이 쓰는 패턴. 메시지에 중복 여부를 판별할 **stable key**가 있어야 한다. (`eventId` / `messageId` / `aggregateId + version` / `orderId + eventType + sequence`)

### 구현 방식 1 — Processed Message 테이블

```sql
-- processed_message 테이블
message_id (UNIQUE), consumer_name, processed_at
```

1. 메시지 수신 → `message_id`로 insert 시도
2. insert 성공 → 비즈니스 처리 진행
3. unique constraint 충돌 → 이미 처리된 메시지, skip

**⚠️ 주의: dedupe insert와 비즈니스 처리는 반드시 같은 트랜잭션으로 묶어야 한다.**

```
❌ processed_message insert 성공 → 비즈니스 처리 실패
   → 재처리 때 "이미 처리됨"으로 skip → 실제 반영은 유실

✅ 하나의 DB 트랜잭션 안에서:
   processed_message insert + business update → commit
```

### 구현 방식 2 — 비즈니스 상태 기반 멱등 처리

별도 dedupe 테이블 없이, **도메인 엔티티 상태 자체**가 처리 여부를 말해주게 설계한다.

```
orders 테이블: order_id, status, last_event_version

OrderConfirmed(orderId=1, eventVersion=3) 수신 시
→ last_event_version >= 3 이면 skip
→ 아니면 상태 변경 후 last_event_version = 3
```

|구분|Processed Table|상태 기반 멱등|
|---|---|---|
|구현 복잡도|낮음|도메인 설계 성숙 필요|
|dedupe 테이블|필요|불필요|
|ordering 제어|별도 필요|version으로 동시 해결|
|side effect 처리|별도 보완 필요|별도 보완 필요|

> "가장 이상적인 멱등성은 dedupe 테이블이 아니라 aggregate의 lastProcessedVersion을 통한 상태 전이로 보장하는 것입니다. duplicate뿐 아니라 out-of-order 이벤트도 제어할 수 있습니다."

---

## 4. Redis 기반 Dedupe Pattern

```
SETNX dedupe:{messageId} 1 EX 86400
→ 성공: 처음 보는 메시지 → 처리
→ 실패: 이미 처리 → skip
```

|장점|단점|
|---|---|
|매우 빠름, DB 부하 감소|TTL 지나면 중복 허용|
|핫패스 dedupe에 유리|eviction/장애 시 보장 약화|

**적합한 곳:** 알림, 조회수 집계, 로그성 이벤트 (완화된 정확성 허용)  
**부적합한 곳:** 금전/주문 등 강정합 업무 (단독 사용 위험)

> 실무에서는 **Redis 1차 dedupe + DB unique key 최종 보장** 조합을 자주 쓴다.

---

## 5. Inbox Pattern (Consumer 측 신뢰성)

Kafka 메시지를 **자기 서비스의 Inbox 테이블에 먼저 저장**하고, 그 Inbox를 기준으로 비즈니스 처리를 진행한다.

```
Kafka Topic → Consumer → Inbox Table (raw event 저장)
                               ↓
                        Inbox Processor → Business Logic
```

```sql
-- inbox_event 테이블
inbox_id, message_id (UNIQUE), topic, partition, offset,
payload, status(RECEIVED/PROCESSING/DONE/FAILED), received_at
```

|장점|단점|
|---|---|
|Kafka와 도메인 처리 느슨하게 분리|테이블 추가, latency 증가|
|장애 복구/재처리/운영 추적 용이|구현 복잡도 증가|
|backpressure 제어 쉬움||

**적합한 곳:** 정산, 결제 후속 처리, 주문 이벤트 수신, 회원 데이터 동기화

> "Inbox pattern은 수신한 이벤트를 자기 서비스의 영속 저장소에 먼저 기록해 Kafka 처리와 도메인 처리를 분리하고, 재처리 가능성을 높이는 패턴입니다."

---

## 6. Outbox Pattern (Producer 측 신뢰성)

DB 상태 변경과 이벤트 생성 의도를 **같은 로컬 트랜잭션으로 묶어** double write 문제를 피한다.

```
❌ 문제: DB update 성공 + Kafka publish 실패 → 불일치
         Kafka publish 성공 + DB update 실패 → 불일치

✅ 해결:
Application Service
  └─ DB Transaction
       ├─ Domain state update
       └─ Outbox row insert  ← 같은 트랜잭션
            ↓ Commit
       Outbox Relay → Kafka Publish
```

```sql
-- outbox_event 테이블
event_id, aggregate_id, event_type, payload,
status(NEW/PUBLISHED/FAILED), created_at
```

> ⚠️ Outbox는 **producer 쪽 신뢰성**을 강화하는 패턴이지, consumer 중복을 없애지는 않는다. relay 재시도로 중복 발행이 가능하므로 downstream consumer는 여전히 idempotent해야 한다.

---

## 7. Retry Topic Pattern

```
main-topic → (실패) → retry-1m → (실패) → retry-10m → (실패) → retry-1h → (실패) → DLQ
```

|장점|단점|
|---|---|
|일시적 장애 흡수, main consumer 보호|topic 수 증가, 운영 복잡도 증가|
|외부 시스템 장애 시 완충|**순서(ordering)가 깨질 수 있음**|

> "Retry topic은 일시적 장애 흡수에 유효하지만, ordering이 중요한 시스템에서는 sequence 기반 보완이나 pending table이 필요합니다."

---

## 8. DLQ (Dead Letter Queue) Pattern

여러 번 재시도해도 실패하는 메시지를 메인 플로우에서 격리해 운영자 또는 별도 reprocessor가 처리한다.

> DLQ는 **메시지를 버리는 곳이 아니라 격리하는 곳**이다. 운영 가능한 DLQ를 위해 아래를 같이 저장해야 한다.

- 실패 원인 코드 / stack trace 요약
- first/last failed at / retry count
- 원본 topic / partition / offset / payload snapshot

---

## 9. Ordering 보완 패턴

중복보다 더 위험한 것이 **순서 역전(out-of-order)**이다.

|방법|설명|한계|
|---|---|---|
|**Key 기반 partitioning**|`orderId`를 Kafka key로 → 같은 partition에 순서 유지|retry/DLQ로 빠지면 보장 약화|
|**sequence/version 검사**|`incoming == last+1` 처리, `≤ last` skip, `> last+1` hold|aggregate 상태 저장 필요|
|**Hold table**|선행 이벤트 없으면 pending 저장 후 재처리|구현 복잡|
|**Orchestrated workflow**|상태머신이 전이 가능 여부 통제|구조 복잡도 증가|

```
sequence 검사 예:
incoming == last + 1  →  처리
incoming <= last      →  duplicate/stale → skip
incoming > last + 1   →  gap 발생 → hold/retry
```

---

## 10. Saga Event Deduplication Pattern

Saga의 각 단계 이벤트가 중복 전달되면 **보상 트랜잭션까지 중복 실행**될 수 있다.

```sql
-- saga_step_execution 테이블
saga_id, step_name, status, processed_at
UNIQUE(saga_id, step_name)  ← 핵심 제약

PaymentApproved를 이미 반영한 saga → 재수신 시 skip
```

> "Saga에서는 개별 이벤트 중복뿐 아니라 **보상 이벤트 중복**도 위험합니다. sagaId + step 기준 멱등성과 단조로운 상태 전이 설계가 필요합니다."

---

## 11. Kafka EOS (Exactly Once Semantics)

**Kafka 내부**의 consume-process-produce 파이프라인에서 exactly-once에 가깝게 처리 가능.

```
✅ 가능한 범위: topic A consume → processing → topic B produce → offset commit
❌ 불가능한 범위: Kafka consume → 외부 DB write → Kafka commit
                  (DB write는 Kafka transaction에 포함되지 않음)
```

> "Kafka의 EOS는 Kafka 안에서의 파이프라인에는 유용하지만, 외부 DB나 API를 포함하면 end-to-end exactly-once를 보장하지 않습니다. 결국 consumer idempotency가 필요합니다."

---

## 12. 패턴별 비교 요약

|패턴|해결하는 문제|강점|약점|
|---|---|---|---|
|**Idempotent Consumer**|duplicate consume|기본적, 실전적|dedupe 저장소 필요|
|**Inbox Pattern**|consumer 장애 복구/재처리|운영 친화적, 안정적|latency 증가, 복잡도 증가|
|**Outbox Pattern**|DB + event double write|producer 신뢰성 향상|relay 중복 발행 가능, consumer 멱등성 여전히 필요|
|**Retry Topic**|일시적 실패 흡수|본 처리 흐름 보호|순서 깨짐, topic 운영 복잡|
|**DLQ**|poison message 격리|파이프라인 보호|재처리 전략 없으면 사실상 유실|
|**Version/Sequence**|duplicate + out-of-order|상태머신 설계와 궁합 좋음|aggregate 상태 저장 필요|
|**Kafka EOS**|Kafka 내부 중복 축소|Kafka-native 파이프라인 유리|외부 DB/API 포함 시 불완전|

---

## 13. 업무 유형별 실무 조합

|케이스|추천 조합|
|---|---|
|**주문/결제/재고** (강정합)|Outbox + Idempotent Consumer + version 상태 전이 + Retry Topic + DLQ + (필요 시 Inbox)|
|**알림/이메일/푸시**|Redis dedupe + Retry Topic + DLQ + 발송 이력 unique key|
|**로그/통계/조회수**|producer idempotence + Redis/stream dedupe + 윈도우 집계 보정|
|**Saga 오케스트레이션**|step별 unique constraint + saga state store + compensation idempotency + Retry/DLQ + Outbox/Inbox|

---

## 14. 꼬리 질문 & 답변 포인트

|질문|핵심 답변|
|---|---|
|Kafka 중복을 완전히 없앨 수 없나?|at-least-once 전제 설계. EOS로 줄일 수 있지만 end-to-end는 불가. consumer 멱등성이 필수|
|DB unique key만 있으면 끝 아닌가?|dedupe insert + business update의 원자성 필요. 외부 API side effect는 별도 idempotency key 필요. ordering 문제는 unique key로 해결 안 됨|
|Redis dedupe만 써도 되나?|고성능 1차 방어로는 좋음. 강정합 업무는 DB/도메인 상태 기반 최종 보장 필요|
|Retry topic 쓰면 순서 깨지지 않나?|맞다. aggregate key partitioning + version 검사 + pending hold table 조합 필요|
|DLQ는 언제 보내야 하나?|transient error → retry. permanent error / 재시도 한계 초과 / schema mismatch / 필수 참조 데이터 누락 → DLQ|

---

## 15. 면접 답변 템플릿

> "Kafka 컨슈머의 메시지 중복은 at-least-once delivery 특성상 자연스럽게 발생할 수 있습니다. 예를 들어 처리는 끝났지만 offset commit 전에 consumer가 죽으면 같은 메시지가 재처리됩니다.
> 
> 그래서 저는 중복을 완전히 제거하려 하기보다 consumer를 멱등하게 설계합니다. messageId나 aggregateId+version으로 DB unique key 또는 도메인 상태 전이를 통해 duplicate를 무시합니다.
> 
> 강정합성이 중요한 시스템이라면 producer 측에는 **Outbox pattern**으로 DB 상태 변경과 이벤트 생성을 원자적으로 묶고, consumer 측에는 **Idempotent Consumer** 또는 **Inbox pattern**으로 수신 안정성과 재처리 가능성을 확보합니다.
> 
> 실패 처리는 **Retry topic + DLQ**로 분리하되, 순서 역전이 생길 수 있으므로 aggregate key partitioning, sequence/version 검사, pending event 저장소 같은 ordering 보완 전략도 함께 설계합니다.
> 
> 결국 실무에서는 exactly-once를 맹신하기보다, **at-least-once 전달 위에 멱등성과 상태 전이 제어를 얹어서 결과적으로 exactly-once처럼 보이는 시스템**을 만드는 것이 현실적이라고 봅니다."

---

## 16. 강조 포인트 한 줄 모음

- "Kafka에서는 duplicate delivery를 예외가 아니라 **정상 케이스**로 보고 설계합니다."
- "Exactly-once는 브로커 기능이 아니라 **시스템 전체 경계**에서 봐야 합니다."
- "중복 방지는 인프라보다 **애플리케이션 멱등성**에서 최종 보장하는 경우가 많습니다."
- "Retry를 넣는 순간 ordering 문제가 따라오므로, **version 기반 상태 전이까지 같이** 봐야 합니다."
- "**Outbox는 producer 신뢰성**, **Inbox는 consumer 신뢰성**을 높이는 패턴입니다."
- "DLQ는 버리는 곳이 아니라 **운영 가능한 격리 구역**이어야 합니다."