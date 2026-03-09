# Caffeine + Redis Near Cache 실무 아키텍처 (면접 대비)

---

## 1. 한 줄 정의

> Near Cache = **L1 Caffeine(로컬)** + **L2 Redis(공유)** 멀티 레벨 캐시 구조.
> 핵심 목적: 응답속도 개선 / Redis 네트워크 비용 절감 / DB 및 외부 의존성 보호

---

## 2. 왜 Redis만 쓰지 않고 Caffeine까지 붙이는가

Redis hit이어도 **네트워크 왕복 + 직렬화/역직렬화 + connection pool 사용**은 피할 수 없다.
홈 화면 카테고리, 공통 배너, 정책 데이터처럼 **모든 서버가 동일한 값을 매우 자주 읽는 데이터**는 Redis도 낭비다.

| 조회 경로 | 레이턴시 |
|---|---|
| L1 Caffeine (App memory) | ~10ns |
| L2 Redis (네트워크) | 0.5~1ms |
| DB | 수ms ~ 수십ms |

> "Redis는 shared cache, Caffeine은 near cache이다."

---

## 3. 적합/부적합 데이터

| 구분 | 예시 |
|---|---|
| **Near Cache 적합** | 홈 화면 공통 영역, 카테고리/메뉴, 지역 코드, 공통 설정값, 저변경 상품 메타정보, 정책 데이터 |
| **Redis만 적합** | 비교적 자주 바뀌는 인기 상품 목록, 세션성 중간 공유 데이터 |
| **DB 직행 또는 별도 저장소** | 주문/결제 (강한 정합성), 초고빈도 변경 상태, 감사 로그 |
| **Near Cache 부적합** | 실시간 재고/랭킹/입찰 가격, 결제 상태, 쿠폰 잔여 수량, 유저별 대규모 데이터 |

---

## 4. 기본 Read / Write 흐름

### Read Path (Cache-Aside)

```
Caffeine hit  →  즉시 응답
Caffeine miss →  Redis 조회
      Redis hit  →  Caffeine 적재 후 응답
      Redis miss →  DB 조회 → Redis 저장 → Caffeine 저장 → 응답
```

### Write Path (3가지 패턴)

| 패턴 | 흐름 | 특징 |
|---|---|---|
| **A. Invalidate only** | DB update → Redis delete → Caffeine invalidate | 구현 단순, 첫 조회 miss 발생 |
| **B. Update + Invalidate** | DB update → Redis 최신값 반영 → Caffeine invalidate | read-after-write latency 감소 |
| **C. Event 기반 (권장)** | DB commit → Redis delete/update → 이벤트 발행 → 전 인스턴스 Caffeine invalidate | 가장 안정적 |

> DB를 **source of truth**로 두는 것이 핵심. 읽기는 계층형, 쓰기 후 동기화는 이벤트 기반.

---

## 5. 실무 권장 아키텍처

### 읽기 구조

```
Client
  ↓
App Instance (L1: Caffeine)
  ↓ miss
Redis (L2: Shared Cache)
  ↓ miss
DB
```

### 쓰기 + 무효화 구조

```
Write Request → DB Commit → Redis Delete/Update
                                  ↓
                        Invalidate Event 발행 (Kafka / Redis Pub/Sub / Zookeeper)
                         ↙          ↓          ↘
                    App A        App B        App C
                  Caffeine     Caffeine     Caffeine
                 invalidate   invalidate   invalidate
```

---

## 6. Near Cache의 핵심 리스크와 해결

### 리스크: 서버 간 캐시 불일치

```
상품 가격 변경 발생
→ App A: 최신값 / App B: stale / App C: stale
→ 같은 시점에 어느 서버로 라우팅되느냐에 따라 응답값이 달라짐
```

### 해결 전략

| 방법 | 설명 | 한계 |
|---|---|---|
| **짧은 L1 TTL** | Caffeine TTL = 5~30s로 stale window 축소 | 완전한 해결 아님 |
| **이벤트 기반 무효화 (권장)** | 데이터 변경 → Kafka/Pub/Sub → 전 인스턴스 invalidate | invalidate 누락 시 stale 지속 |
| **Versioning** | 값과 함께 version/updatedAt 저장, 더 최신 버전만 인정 | 구현 복잡도 증가 |

> 실무 원칙: **Event invalidation = primary / TTL expiration = safety net**

---

## 7. TTL 전략

```
L1 Caffeine TTL: 5초 ~ 30초   ← 서버별 stale 차이 축소, 메모리 제어
L2 Redis TTL:   5분 ~ 30분    ← DB 보호, hit ratio 확보, 대량 트래픽 흡수
```

> L1 = ultra-fast, short-lived / L2 = shared, relatively stable

---

## 8. 4가지 핵심 장애 포인트

| 장애 | 설명 | 대응 |
|---|---|---|
| **Local Cache Staleness** | 서버마다 값이 다를 수 있음 | 짧은 TTL + 이벤트 invalidate |
| **Invalidation Failure** | 이벤트 누락 시 일부 서버가 계속 stale 유지 | TTL을 safety net으로 병행 |
| **Memory Pressure / GC** | 큰 객체 캐싱 시 Full GC 위험 | maximumSize 설정, 작은 객체만 저장 |
| **Cold Start Skew** | 재배포 직후 일부 인스턴스 캐시 비어 있어 Redis로 트래픽 쏠림 | warm-up 또는 graceful rollout |

---

## 9. Stampede 방지 (Near Cache에서도 발생)

```
L1 만료 → 동시에 수천 요청 → Redis miss → DB 폭주
```

| 전략 | 설명 |
|---|---|
| **Single-flight / Request coalescing** | 같은 인스턴스 내에서 동일 key 로딩은 하나만 수행 |
| **Redis 분산 락** | 전역적으로 단 하나만 DB 조회 |
| **Refresh-Ahead / Warm-up** | 만료 전에 미리 갱신 |
| **Jittered TTL** | `base TTL 60s + random(0~10s)` → 동시 만료 방지 |

---

## 10. 운영 체크리스트

```java
Caffeine.newBuilder()
    .maximumSize(10_000)          // 무한 캐시 금지
    .expireAfterWrite(Duration.ofSeconds(10))
    .build();
```

| 항목 | 내용 |
|---|---|
| maximumSize 설정 | 무한 캐시 금지 |
| 작은 객체만 저장 | 1.5MB 같은 대용량 응답은 부적합 → Redis only |
| metrics 수집 | L1/L2 hit ratio, eviction count, DB fallback ratio, memory usage |
| mutable object 캐싱 금지 | immutable DTO 또는 직렬화 형태로 저장 |
| 키 설계 | `product:summary:{id}`, `category:menu:{locale}` 등 locale/tenant/channel 포함 |

---

## 11. 구현 예시 (개념 수준)

```java
// Read
public ProductSummary get(Long productId) {
    String key = "product:summary:" + productId;

    ProductSummary local = localCache.getIfPresent(key);
    if (local != null) return local;

    ProductSummary remote = redisRepository.get(key);
    if (remote != null) {
        localCache.put(key, remote);
        return remote;
    }

    ProductSummary db = productRepository.findSummary(productId);
    redisRepository.set(key, db, Duration.ofMinutes(10));
    localCache.put(key, db);
    return db;
}

// Write
@Transactional
public void updateProductPrice(Long productId, int newPrice) {
    productRepository.updatePrice(productId, newPrice);
    String key = "product:summary:" + productId;
    redisRepository.delete(key);
    cacheInvalidationEventPublisher.publish(key); // Kafka / Pub/Sub
}

// 이벤트 수신 (각 인스턴스에서)
@EventListener
public void onInvalidate(CacheInvalidationEvent event) {
    localCache.invalidate(event.key());
}
```

---

## 12. 면접 답변 템플릿

**30초 버전**
> "Near Cache는 Caffeine을 L1, Redis를 L2로 두는 멀티 레벨 캐시 구조입니다. 자주 조회되지만 자주 바뀌지 않는 비개인화 데이터를 매우 빠르게 응답할 수 있고, Redis 네트워크 비용도 줄입니다. 다만 인스턴스 간 stale 불일치가 생길 수 있으므로 Kafka/Pub/Sub 기반 invalidate 이벤트와 짧은 L1 TTL을 함께 써야 합니다. 홈 화면 카테고리나 정책성 메타데이터에는 적합하지만, 주문/결제/재고처럼 강한 정합성이 필요한 데이터에는 신중해야 합니다."

**상세 버전**
> "자주 조회되고 개인화되지 않으며 변경 빈도가 낮은 데이터에 Caffeine + Redis Near Cache 구조를 사용합니다. 읽기는 L1 → L2 → DB 순으로, 쓰기 후에는 DB를 source of truth로 삼고 Redis와 로컬 캐시를 무효화합니다. 인스턴스 간 stale 불일치 리스크는 Kafka/Pub/Sub 기반 invalidate 이벤트 전파와 짧은 L1 TTL로 inconsistency window를 제한해 대응합니다. 또한 maximumSize, jittered TTL, single-flight, metrics를 적용해 메모리 압박과 stampede도 함께 방지합니다."

---

## 13. 실무 운영 세트 요약

| # | 항목 | 목적 |
|---|---|---|
| 1 | L1 짧은 TTL | stale window 축소 |
| 2 | L2 긴 TTL | DB 보호, hit ratio 확보 |
| 3 | 이벤트 기반 invalidate | 실시간 불일치 해소 |
| 4 | maximumSize 제한 | 메모리/GC 제어 |
| 5 | Single-flight | 동일 key 중복 로딩 방지 |
| 6 | Jittered TTL | 동시 만료 → Stampede 방지 |
| 7 | Metrics / Observability | 장애 탐지 및 성능 추적 |