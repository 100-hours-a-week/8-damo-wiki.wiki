# Redis 설계

세션 캐시용 Redis. Redis Sentinel + gp3 EBS 기반 HA 구성.

---

## 개요

### Redis HA 구성 방식

**단일 인스턴스**

Master 1개만 운영. 장애 시 수동으로 개입해야 함.

- Client → Master

- 구성이 단순하고 클라이언트 변경 불필요
- Master 다운 시 서비스 중단, 수동 복구까지 다운타임 발생

---

**Sentinel**

Master + Replica 구성에 Sentinel이 상태를 감시. Master 장애 시 Sentinel이 Replica를 자동으로 Master로 승격.

- Client → Sentinel (master 주소 조회) → Master<- 장애 시 Replica를 자동 승격
- Sentinel 최소 3개 필요 (quorum 구성)
- 데이터 확장(sharding) 불가, 단일 Master에 모든 데이터 저장
- 클라이언트가 Sentinel 프로토콜을 지원해야 함

---

**Cluster**

데이터를 16384개 슬롯으로 나눠 여러 Master에 분산 저장. 각 Master마다 Replica 보유.

- 분산 저장
  - Master-1 (slot 0~5460)
  - Master-2 (slot 5461~10922)
  - Master-3 (slot 10923~16383)
- 수평 확장 가능, 대용량 데이터에 적합
- 최소 3개 Master 노드 필요
- 클라이언트가 Cluster 모드를 지원해야 하며 구성 복잡도 높음

---

### 왜 Sentinel인가

| | 단일 인스턴스 | **Sentinel** | Cluster |
|---|---|---|---|
| 구성 복잡도 | 낮음 | **중간** | 높음 |
| 자동 Failover | X | **O** | O |
| 수평 확장 | X | **X** | O |
| 최소 노드 수 | 1 | **2** | 3 |
| 클라이언트 변경 | 없음 | **sentinel 연결 방식** | cluster 지원 필요 |

1. **자동 Failover 필요**: 단일 인스턴스는 Master 장애 시 수동으로 개입해야 함. 세션 데이터를 저장하는 Redis가 다운되면 모든 로그인 세션이 끊기므로 자동 복구가 필요
2. **Cluster 불필요**: 데이터가 세션 캐시 수준이라 수평 확장(sharding)이 필요하지 않음. Cluster는 구성 복잡도만 높아짐
3. **노드 2개 환경에서 동작 가능**: Cluster는 최소 3개 Master 노드 필요. Sentinel은 노드 2개에서도 quorum(2) 구성 가능

---

## 아키텍처
- Node 1 (Availability Zone: AZ-a)
  - Pods:
    - redis-0 (Master)
    - sentinel-0
  - Storage: * EBS (gp3) 1Gi
- Node 2 (Availability Zone: AZ-b)
  - Pods:
    - redis-1 (Replica)
    - sentinel-1
    - sentinel-2
  - Storage: * EBS (gp3) 1Gi

**sentinel 배치 의도:**
- 노드 1(Master)에 sentinel 1개, 노드 2(Replica)에 sentinel 2개
- Master 장애 시 → sentinel-1, sentinel-2가 quorum(2) 달성 → failover 진행
- Replica 장애 시 → sentinel-0만 남지만, Master 살아있으므로 failover 불필요

---
## StatefulSet — Redis

### 리소스

```yaml
resources:
  requests:
    cpu: "100m"
    memory: "2Gi"   
  limits:
    cpu: "500m"
    memory: "2Gi"     # maxmemory(1800mb) + 내부 오버헤드 여유
```

- memory limit을 2Gi로 설정한 이유: maxmemory(1800mb)보다 limit이 낮으면 Redis가 메모리를 다 쓰기 전에 OOM으로 Pod가 강제 종료되기 때문

### Redis 설정

```
maxmemory 1800mb          # limit(2Gi)의 약 88% — 클라이언트 버퍼 등 내부 오버헤드 여유
maxmemory-policy allkeys-lru
protected-mode no         # NetworkPolicy로 접근 제어하므로 Redis 자체 인증 생략
```

- `allkeys-lru`: TTL 유무 관계없이 LRU 방식으로 eviction. 세션 캐시는 모든 키가 만료 대상이므로 적합
- `protected-mode no`: 클러스터 내부 통신이므로 별도 인증 없이 NetworkPolicy로만 접근 제어

### Pod 배치 (podAntiAffinity)

```yaml
requiredDuringSchedulingIgnoredDuringExecution:
  topologyKey: kubernetes.io/hostname
```

- hard antiAffinity: redis-0과 redis-1이 반드시 다른 노드에 배치
- 같은 노드에 스케줄링 시도하면 Pending 상태로 대기 -> 절대 같은 노드에 배치하지 않음
- 이유: 두 Pod가 같은 노드에 있으면 노드 장애 시 Master, Replica 동시에 사라져 HA 의미 없음

### volumeClaimTemplates

```yaml
storageClassName: gp3
accessModes: ["ReadWriteOnce"]
resources:
  requests:
    storage: 1Gi
```

- StatefulSet이 각 Pod마다 자동으로 PVC 생성: `redis-data-redis-0`, `redis-data-redis-1`
- `/data/dump.rdb`: Pod 재시작 시 메모리 초기화 → RDB 파일로 복구 (불필요한 유실 방지)
- dump.rdb는 단일 파일을 덮어쓰는 방식 → 스토리지 누적 없음 → 1Gi면 충분

### 시작 스크립트 동작 (configmap-redis.yaml)

1. Sentinel 서비스에 현재 Master IP 조회 (재시도 5회, 2초 간격)
2. 조회 결과에 따른 역할 설정
    - 2.1 응답이 있는 경우
        - 내 IP == Master IP: **Master**로 시작
        - 내 IP != Master IP: 해당 IP의 **Replica**로 시작
    - 2.2 응답이 없는 경우 (첫 부팅)**
        - ordinal == 0: **Master**로 시작
        - ordinal != 0: redis-0의 **Replica**로 시작

- replica-announce-ip $MY_IP: Pod IP를 sentinel/master에 명시적으로 알림
- Kubernetes에서는 Pod IP가 동적으로 바뀌므로 명시하지 않으면 잘못된 IP가 등록될 수 있음

---

## StatefulSet — Sentinel

### 리소스

```yaml
resources:
  requests:
    cpu: "50m"
    memory: "100Mi"
  limits:
    cpu: "100m"
    memory: "200Mi"
```

### Sentinel 설정

```
quorum: 2
down-after-milliseconds: 5000    # 5초 응답 없으면 SDOWN
failover-timeout: 60000          # failover 제한 시간 60초
parallel-syncs: 1                # failover 후 한 번에 동기화할 replica 수
```

### Pod 배치 (podAntiAffinity)

```yaml
preferredDuringSchedulingIgnoredDuringExecution:
  weight: 100
  topologyKey: kubernetes.io/hostname
```

- soft antiAffinity: 가능하면 다른 노드에 분산, 불가능하면 같은 노드도 허용
- 노드 2개에 sentinel 3개이므로 한 노드에 2개가 몰릴 수밖에 없음
- sentinel을 노드 2(Replica)에 2개 배치 → Master 장애 시 quorum(2) 확보 가능

### 시작 스크립트 동작 

1. sentinel 서비스에 현재 master 조회 (재시도 3회)
      - 없으면 redis-0을 초기 master로 설정
2. master ping 응답까지 대기 (master 준비 확인)
3. hostname → IP 변환 (nslookup 사용)
4. sentinel.conf 생성 후 redis-sentinel 실행

**hostname → IP 변환이 필요한 이유:**

redis-sentinel은 conf 파일 파싱 시 `sentinel monitor` 줄의 주소를 즉시 1회 DNS resolve한다.
실패하면 재시도 없이 바로 프로세스 종료. hostname 대신 IP를 쓰면 resolve 불필요.

- redis-cli -h "hostname"   → 연결 실패해도 재시도 가능
- redis-sentinel conf 파싱 → 1회 resolve, 실패하면 즉시 종료

**sentinel announce-ip $MY_IP 필요한 이유:**

sentinel끼리 서로의 주소를 공유할 때 announce-ip를 명시하지 않으면 내부 인터페이스 주소가 등록될 수 있음.
Kubernetes Pod는 IP가 동적으로 바뀌므로 실제 Pod IP를 명시해야 함.

---

## Sentinel 동작 원리

### SDOWN / ODOWN

- SDOWN (Subjectively Down): sentinel 1개가 master 응답 없음을 혼자 판단
- ODOWN (Objectively Down) : quorum(2) 이상의 sentinel이 SDOWN에 동의 → failover 진행 가능

### Sentinel 간 통신

- pub/sub 채널 (__sentinel__:hello):
  - sentinel이 redis master에 발행 → 다른 sentinel이 구독하여 수신
  - → 서로의 존재 인식, master 상태 공유

- SDOWN 확인 (직접 TCP):
  - sentinel-0 → sentinel-1: SENTINEL is-master-down-by-addr <ip> <port>
  - sentinel-1 → sentinel-0: 1 (동의) 또는 0 (비동의)

### Failover 흐름

1. 각 sentinel이 각자 master SDOWN 판단
2. sentinel끼리 SDOWN 동의 수집 → quorum(2) 달성 → ODOWN 선언
3. Leader Election: sentinel끼리 투표
   - ODOWN 감지 후 랜덤 딜레이로 leader 요청
   - majority(2) 이상 득표한 sentinel이 Leader 선출
   - 동시 요청으로 아무도 majority 못 받으면 타임아웃 후 재시도
4. Leader sentinel이 replica에게 REPLICAOF NO ONE → 새 Master
5. 나머지 sentinel에 새 Master 정보 전파
6. 클라이언트가 sentinel에 SENTINEL get-master-addr-by-name 요청 → 새 Master 주소 수신


### 노드 2개 환경에서 quorum 달성

- 전체 sentinel: 3개  |  quorum 설정값: 2  |  majority: floor(3/2)+1 = 2
- Master(노드 1) 장애 시:
  - sentinel-0 (노드 1) → 소멸
  - sentinel-1, sentinel-2 (노드 2) → 생존
  - → 남은 2개 >= quorum(2) → ODOWN 선언 가능
  - → 남은 2개 >= majority(2) → failover 진행 가능 

- Replica(노드 2) 장애 시:
  - sentinel-1, sentinel-2 (노드 2) → 소멸
  - sentinel-0 (노드 1) → 생존
  - → Master 살아있음 → failover 불필요 

---

## Service

| 이름 | 종류 | 포트 | 용도 |
|---|---|---|---|
| `redis-headless` | ClusterIP (None) | 6379 | StatefulSet Pod DNS 생성용 (`redis-0.redis-headless.prod.svc.cluster.local`) |
| `redis-sentinel-headless` | ClusterIP (None) | 26379 | Sentinel StatefulSet serviceName 요구사항 |
| `redis-sentinel` | ClusterIP | 26379 | 클라이언트가 현재 master 주소 조회 |

---

## NetworkPolicy

### Redis Pod 허용 인그레스

| 출발지 | 포트 | 이유 |
|---|---|---|
| `app=backend` | 6379 | 백엔드 → Redis 데이터 접근 |
| `app=redis-sentinel` | 6379 | Sentinel → Redis 상태 모니터링 (PING, INFO) |
| `app=redis` | 6379 | redis-0 ↔ redis-1 replication 트래픽 |

### Sentinel Pod 허용 인그레스

| 출발지 | 포트 | 이유 |
|---|---|---|
| `app=backend` | 26379 | 백엔드 → Sentinel master 주소 조회 |
| `app=redis-sentinel` | 26379 | Sentinel ↔ Sentinel 상태 공유 및 투표 |

---

## 백엔드 연동 (미적용)

현재 백엔드는 Redis에 직접 연결 중 (PROD_REDIS_HOST: "10.0.26.181").
Sentinel 연동을 위해서는 백엔드 코드와 환경변수 변경 필요.

**k8s/apps/be/helm/values.yaml 변경:**

```yaml
# 변경 전
PROD_REDIS_HOST: "10.0.26.181"
PROD_REDIS_PORT: "6379"

# 변경 후
REDIS_SENTINEL_MASTER: "redis-master"
REDIS_SENTINEL_NODES: "redis-sentinel.prod.svc.cluster.local:26379"
```

**백엔드 application.yml 변경:**

```yaml
# 변경 전
spring.data.redis.host: ${PROD_REDIS_HOST}
spring.data.redis.port: ${PROD_REDIS_PORT}

# 변경 후
spring.data.redis.sentinel.master: ${REDIS_SENTINEL_MASTER}
spring.data.redis.sentinel.nodes: ${REDIS_SENTINEL_NODES}
```

클라이언트 동작:
1. Spring Boot 시작
2. redis-sentinel.prod.svc.cluster.local:26379 접속
3. SENTINEL get-master-addr-by-name redis-master
4. 현재 Master IP:6379 수신
5. Master에 직접 연결
6. Master 장애 → Sentinel failover 완료 → Spring Boot 자동 재연결
