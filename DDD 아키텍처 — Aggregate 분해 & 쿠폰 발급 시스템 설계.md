### 진단: Aggregate가 커지는 원인

#### ① "같이 저장된다" = "같은 Aggregate"로 오해

- DB join이 필요하다는 이유로 묶는 경우
- ❌ 영속성 최적화는 Aggregate 경계의 기준이 아님
- ✅ **도메인 불변조건(invariant)이 경계 기준**

#### ② 트랜잭션을 한 번에 처리하려는 설계

- "이것도 같이 저장되어야 하니까 같은 Aggregate"
- DDD에서 Aggregate는 강한 일관성 보장 단위
- 모든 걸 ACID로 묶으려 하면 반드시 비대해짐

#### ③ 읽기 모델과 쓰기 모델을 분리하지 않음

- 조회 편의 때문에 Aggregate가 계속 확장
- CQRS 미적용 상태에서 자주 발생

#### ④ 도메인 개념이 아닌 "UI 화면 단위"로 설계

- 화면 하나에서 보여주니까 하나의 Aggregate로 묶음

---

### 해결 전략

#### 전략 1 — Invariant 기준으로 재분해

핵심 질문: **"이 객체들이 반드시 같은 트랜잭션에서 일관성을 보장해야 하는가?"**

```
// ❌ 과도한 설계
Order
 ├─ OrderItem
 ├─ Payment
 ├─ Shipment
 └─ Coupon

// ✅ 분해 후
Order Aggregate      → OrderItem, OrderStatus
Payment Aggregate
Shipment Aggregate
Coupon Aggregate
```

> Aggregate는 객체 그래프가 아니라 **consistency boundary**다.

---

#### 전략 2 — Reference by ID 원칙

다른 Aggregate는 객체 참조하지 말고 **ID만 참조**한다.

```java
// ❌ 잘못된 설계
class Order {
    private Payment payment; // 다른 Aggregate 직접 참조
}

// ✅ 올바른 설계
class Order {
    private PaymentId paymentId;
}
```

> 이 원칙만 지켜도 Aggregate 크기 50% 이상 줄어든다.

---

#### 전략 3 — Domain Event + Eventually Consistent

```
OrderCreated Event 발행
 → PaymentService 처리
 → ShipmentService 처리
```

강한 일관성이 꼭 필요하지 않은 경우, 이벤트 기반으로 분리한다.

---

#### 전략 4 — 내부 Entity vs 외부 Aggregate 구분 기준

|질문|Yes → 내부 Entity|No → 별도 Aggregate|
|---|:-:|:-:|
|독립적 생명주기 존재?|❌|✅|
|독립적으로 조회/수정 필요?|❌|✅|
|다른 Aggregate에서 참조됨?|❌|✅|
|고유 ID가 도메인적으로 중요?|❌|✅|

---

### 적정 Aggregate 크기 기준 (실전)

- 루트 1개
- 내부 엔티티 2~5개
- 컬렉션 1~2개
- 트랜잭션 시간 < 50ms
- 한 번에 로딩해도 성능 이슈 없음

> 이 기준을 넘어가면 거의 항상 경계 재검토 필요.

---

### 성능 관점: 비대한 Aggregate의 문제

- JPA lazy loading 지옥
- N+1 쿼리 폭발
- Optimistic lock 충돌 증가
- 트랜잭션 경합 증가
- 스케일 아웃 어려움

---

### 핵심 한 줄 정리

> "Aggregate는 트랜잭션 경계가 아니라 일관성 경계입니다. 불변조건이 필요한 최소 범위만 포함하고, 그 외는 ID 참조 + Domain Event 기반으로 분리합니다."

---

---

## Q2. 쿠폰 발급 시스템에서 Aggregate 분해 실전 예시

---

### 흔한 실패 설계 (비대해지는 형태)

```
CouponCampaign (루트)
 ├─ 정책 (기간/재고/대상/한도)
 ├─ 쿠폰 템플릿 (할인율/정액/최대할인)
 ├─ 발급 히스토리 목록 (issuedUsers)
 ├─ 사용/취소/만료 상태
 ├─ 유저별 1회 제한 체크
 └─ 재고 감소
```

**문제:** 발급 한 번에 유저 검증 → 중복 발급 검증 → 재고 감소 → 쿠폰 인스턴스 생성 → 히스토리 적재를 한 트랜잭션에 다 넣으려 함 → Aggregate 비대화 + 락 경합

---

### 강한 일관성이 진짜 필요한 것

쿠폰 도메인에서 강한 일관성이 **반드시** 필요한 것은 2가지뿐이다.

1. **재고(발급 가능 수량) 차감**이 정확해야 함
2. **유저별 발급 제한**(1회/일 N회 등)이 정확해야 함

나머지(히스토리, 조회 모델, 통계, 사용자 화면)는 eventual consistency로 빼도 된다.

---

### Aggregate 분해안 (권장)

#### A. CouponCampaign Aggregate — 정책/규칙의 주인

> **역할:** "이 캠페인이 어떤 쿠폰을 어떤 조건으로 발급하는가"

- `campaignId`
- `templateId`
- `validFrom ~ validTo`
- `eligibilityRuleRef` (대상 규칙은 별도 참조)
- `perUserLimitPolicy` (예: 1회 / 일 3회)
- `status` (DRAFT / ACTIVE / ENDED)

✅ **재고/발급 기록을 들고 있지 않음 → 정책은 작게 유지**

---

#### B. CouponInventory Aggregate — 재고의 주인

> **역할:** "발급 가능한 수량 관리 (정확한 감소)"

- `campaignId` (또는 `inventoryId`)
- `total`
- `remaining`
- `version` (Optimistic Lock)

```java
public void decrease(int quantity) {
    if (remaining < quantity) throw new SoldOutException();
    this.remaining -= quantity;
}
```

✅ **강한 일관성은 여기서만 보장**  
✅ 트래픽 많으면 DB 대신 Redis/Lua + outbox도 가능하지만, DDD 경계는 동일

---

#### C. CouponIssuanceLimit Aggregate — 유저별 제한의 주인

> **역할:** `userId + campaignId` 기준으로 제한 체크/증가

- `key: (campaignId, userId)`
- `issuedCount`
- `windowStart` (일/주/월 등)
- `version`

```java
public void checkAndConsume(int quantity) {
    // 검사 + 증가 원자화
}
```

✅ "유저별 1회 제한" 때문에 Campaign 안에 `issuedUsers` 리스트를 들고 있지 않아도 됨  
✅ 샤딩 키 잡기 쉬움: `(campaignId, userId)` 또는 `userId`

---

#### D. IssuedCoupon Aggregate — 발급된 쿠폰 인스턴스

> **역할:** "발급된 1장의 생명주기"

- `couponId`
- `campaignId`
- `userId`
- `status` (ISSUED / USED / CANCELED / EXPIRED)
- `issuedAt`, `usedAt`
- `orderId` (used 시점 연결)

✅ 발급 후의 상태 전이는 여기서만 관리  
✅ "사용"은 Coupon Aggregate에서 강한 일관성

---

### 발급 유스케이스 — Application Service Orchestration

Application Service가 아래 순서로 orchestration 한다.

```
1. Campaign 조회 + ACTIVE/기간 검증 (읽기)
2. IssuanceLimit.checkAndConsume()  ← 강한 일관성 #1
3. Inventory.decrease()             ← 강한 일관성 #2
4. Coupon 생성 저장 (쓰기)
5. Domain Event 발행: CouponIssued
```

> **포인트:** 발급 이력/통계/조회 모델 업데이트는 이벤트로 비동기 처리

---

### 실패/보상 전략

#### 시나리오 1 — Limit 성공 후 Inventory 실패(재고 없음)

- Limit 카운트는 증가했는데 재고가 없어 발급 실패 → **보상 필요**
- 해결: `InventoryDecreaseFailed` 시 `Limit.rollback(1)` 이벤트/명령
- 실무 권장: **Reservation 패턴** (LimitReservation + InventoryReservation → 최종 확정 시 Coupon 생성)

#### 시나리오 2 — Inventory 감소 후 Coupon 저장 실패(DB 오류)

- 재고가 줄었는데 쿠폰이 없음 → **치명적**
- 해결: Inventory 감소와 Coupon 저장을 같은 DB 트랜잭션으로 묶기
- 못 묶으면: **outbox + 재시도 + idempotency key**

---

### CQRS — 조회 요구사항 분리

|화면 요구사항|Read Model|
|---|---|
|내 쿠폰 목록|`coupon_wallet_view (userId → coupons)`|
|캠페인별 발급 현황|`campaign_stats_view (campaignId → issuedCount/remaining)`|
|잔여 수량|Inventory read model|
|오늘 발급 가능 여부|IssuanceLimit read model|

> `CouponIssued` / `CouponUsed` 이벤트를 소비해서 read model 구성

---

### 테이블/키 설계 예시 (관계형)

|테이블|PK|특징|
|---|---|---|
|`coupon_campaign`|`campaign_id`|정책 정보|
|`coupon_inventory`|`campaign_id`|1:1 관계, 자주 갱신|
|`coupon_issuance_limit`|`(campaign_id, user_id)`|자주 갱신|
|`issued_coupon`|`coupon_id`|append + 상태 전이|

---

### "Aggregate가 다시 커지는" 경고 신호

- Campaign 안에 `issuedUserIds` 컬렉션이 생기기 시작
- 발급과 동시에 통계/리포트/랭킹까지 트랜잭션에 넣고 싶어짐
- "한 API에서 다 보여줘야 해서" Aggregate에 조회용 필드 추가

**해결:** Read Model로 해결 / Domain Event로 분리 / ID 참조 강제

---

### 핵심 한 줄 정리

> "쿠폰 발급에서 강한 일관성은 재고와 발급 제한에만 두고, 캠페인 정책은 분리된 Aggregate로 유지하며, 발급/사용 쿠폰은 별도 Aggregate로 관리합니다. 발급은 Application Service가 orchestration하고, 이력/통계는 이벤트 기반 CQRS로 처리합니다."

---

---

## Q3. JPA 낙관락 vs 비관락 — Inventory Aggregate에 적용 (충돌률 기반 판단)

---

### 전제 상황

```java
class CouponInventory {
    private Long campaignId;
    private int total;
    private int remaining;

    @Version
    private Long version;

    public void decrease(int quantity) {
        if (remaining < quantity) throw new SoldOutException();
        this.remaining -= quantity;
    }
}
```

---

### 낙관적 락 (Optimistic Lock)

**동작 방식:** `@Version` 필드 사용, update 시 version mismatch → `OptimisticLockException`

```sql
UPDATE coupon_inventory
SET remaining = ?, version = version + 1
WHERE campaign_id = ?
  AND version = ?
```

|장점|단점|
|---|---|
|DB 락 점유 시간 거의 없음|충돌 시 재시도 필요|
|Deadlock 없음|고트래픽에서 실패율 증가|
|구현 단순|remaining이 1일 때 동시 요청 몰리면 실패 폭증|

**적합한 조건:** QPS < 200 / 충돌률 낮음 / 소량 한정 쿠폰 아님

---

### 비관적 락 (Pessimistic Lock)

```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
CouponInventory findByCampaignId(Long id);
```

```sql
SELECT * FROM coupon_inventory
WHERE campaign_id = ?
FOR UPDATE;
```

|장점|단점|
|---|---|
|충돌 시 재시도 없음|트랜잭션 동안 row lock 점유|
|remaining 정확히 제어|lock wait → 응답 지연|
|한정 수량 이벤트에 강함|스케일 아웃 어려움|

**적합한 조건:** QPS 낮음 / 한정 수량 선착순 / 정확성 최우선

---

### 충돌률 기반 판단 공식

```
충돌률 ≈ 동시 요청 수 / 남은 재고
```

|상황|충돌률|전략|
|---|---|---|
|재고 1,000 / 초당 동시 10|매우 낮음|낙관락 OK|
|재고 50 / 초당 동시 500|폭발|DB 락 전략 자체가 문제|

---

### 고트래픽 실전 대응 — Redis + Lua 원자 감소

```
API
 ↓
Redis (Lua atomic decrease)
 ↓
성공 시 DB async 반영
```

```lua
if tonumber(redis.call("get", KEYS[1])) > 0 then
    return redis.call("decr", KEYS[1])
else
    return -1
end
```

DB는 최종 정산용으로만 사용.

---

### 전략 비교

|전략|TPS|정확성|확장성|복잡도|
|---|:-:|:-:|:-:|:-:|
|낙관락|중|높음|중|낮음|
|비관락|낮|매우 높음|낮음|낮음|
|Redis + Lua|매우 높음|높음|매우 높음|중|
|메시지 큐 직렬화|높음|매우 높음|높음|높음|

---

### 고급 — 혼합 전략

- **평시:** 낙관락
- **`remaining < threshold`** (예: 100 이하)가 되면 Redis 전환
- → 마지막 소진 구간만 고정밀 제어

---

### 쿠폰 재고 문제의 본질

> 쿠폰 재고 문제는 **DB 락 문제가 아니라 "핫 키 문제"**다.  
> `campaign_id` 하나에 트래픽이 몰리기 때문에, 이걸 어떻게 분산시킬지가 본질이다.

---

---

## Q4. 멀티 AZ 환경에서 락 전략

---

### 핵심 원칙

> **락은 클러스터 전체에서 단일한 진실을 가진 저장소에서만 잡아라.**  
> 읽기 레플리카/캐시/다른 AZ에 분산된 락으로 "전역 상호배제"를 만들려 하면 사고 난다.

---

### 멀티 AZ에서 락이 꼬이는 대표 원인

#### A. 읽기/쓰기 분리로 인한 "락 착시"

- Writer에서 `SELECT ... FOR UPDATE`로 락을 잡았는데
- 다른 요청이 Reader(리드 레플리카)로 가서 "남은 수량"을 보고 동작
- 레플리카는 락을 공유하지 않고 복제 지연도 있어서 **초과 발급 발생**

> ✅ 재고/제한 같은 강일관성 로직은 **무조건 Writer에서만 처리**

---

#### B. 장애 조치(Failover) 동안 중복 처리

```
앱 인스턴스 A: 락 잡고 처리 중 (기존 Writer)
    ↓ Failover 발생
앱 인스턴스 B: 새 Writer에서 동일 캠페인 처리 시작
    → 동일 쿠폰이 두 번 발급될 수 있음
```

> ✅ 락만으로는 부족 → **펜싱(fencing) + 멱등성(idempotency)** 이 같이 가야 함

---

#### C. 분산 락(Redis) 오해

- 멀티 AZ Redis에서 단순 `SETNX`로 락 잡고 DB 업데이트 시
- 네트워크 분할, GC stop-the-world, 리더 선출 지연 등으로 "유사 split-brain" 상황 발생

> ✅ Redis 락을 쓸 거면 "락"이 아니라 **"원자적 재고 감소(카운터)"**로 쓰는 게 더 안전

---

### DB 락 패턴 (멀티 AZ에서 사용 시)

#### 패턴 1 — Writer 단일화 + DB Row Lock

```sql
SELECT * FROM coupon_inventory
WHERE campaign_id = ?
FOR UPDATE;
```

- 장점: 강일관성, 구현 단순
- 단점: QPS 높으면 락 경합으로 응답시간 폭발
- 멀티 AZ에서 안전한 이유: Writer가 하나 → 락의 진실도 하나

---

#### 패턴 2 — 조건부 업데이트 (Compare-and-Set)

```sql
UPDATE coupon_inventory
SET remaining = remaining - 1
WHERE campaign_id = :id
  AND remaining >= 1;
```

- `affected row = 1` → 성공
- `affected row = 0` → 품절
- 장점: 락 대기보다 예측 가능 (짧고 빠른 충돌)
- Writer에서만 실행하면 정합성 안정적

---

#### 패턴 3 — 낙관락 + 재시도

- 남은 재고가 충분하고 동시성이 높지 않을 때만
- 선착순 이벤트 트래픽에서는 재시도 폭발로 오히려 느려짐

---

### 고트래픽 + 멀티 AZ 실전 해법

#### 해법 A — Redis를 원자적 재고 게이트로 사용

```
Redis Lua DECR (재고 게이트)
    ↓ 성공한 요청만 발급 진행권 획득
DB에 발급 결과 비동기 적재 (outbox/queue)
```

- Redis를 "락"이 아닌 **"카운터 게이트"** 로 사용 → 훨씬 안정적
- 주의: DB와 Redis 재고 정합성 복구 루틴(리빌드/리컨실리) 준비 필요

---

#### 해법 B — Kafka 파티션 직렬화

```
campaignId → Kafka 파티션 키
해당 캠페인은 소비자 1개가 순차 처리
DB 업데이트도 순차 → 락 경합 거의 사라짐
```

- 장점: 강력한 정합성 + 수평확장 (캠페인 수에 따라)
- 단점: 한 캠페인 처리량 상한 존재 (선착순 이벤트는 보통 충분)

---

### Failover 대비 — 펜싱 + 멱등성

#### A. 멱등성 키 (Idempotency Key)

- 발급 요청에 `requestId` 부여
- `issued_coupon`에 `(campaignId, userId)` Unique 제약
- 또는 `issuance_request`에 `requestId` Unique 제약
- 중복 요청/재시도/장애 상황에서도 **한 번만 발급** 보장

---

#### B. 펜싱 토큰 (Fencing Token)

- "락을 가진 주체가 최신 주체인지"를 DB에서 검증
- Redis/DB에서 증가하는 토큰을 얻고, 업데이트 시 조건으로 함께 검증
- 토큰이 더 작은 작업은 커밋되더라도 무효 처리
- **분산 락을 쓰는 경우 펜싱 토큰이 거의 필수**

---

### 의사결정 트리 (쿠폰 재고 기준)

|상황|추천 전략|
|---|---|
|QPS 낮음 / 이벤트 아님|Writer + CAS 업데이트 또는 비관락|
|QPS 중간 / 재고 넉넉|낙관락(`@Version`) + 짧은 재시도|
|QPS 폭증 / 선착순 이벤트|Redis 원자 감소(게이트) 또는 Kafka 파티션 직렬화|
|전체 공통|DB 멱등성(유니크 키) + outbox|

---

### 핵심 한 줄 정리

> "강일관성 재고/제한은 Writer 단일 진실에서 CAS로 처리하고, 이벤트성 폭증 캠페인은 Redis 원자 감소 또는 Kafka 직렬화를 붙인다. 멀티 AZ 장애 조치 대비로는 유니크 키 기반 멱등성(필수)과, 분산락을 쓴다면 펜싱 토큰을 추가한다."