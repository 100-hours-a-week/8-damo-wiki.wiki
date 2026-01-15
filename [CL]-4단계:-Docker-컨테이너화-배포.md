# 1. 도입 배경 및 목적

## 1.1 기존 배포 방식의 구조

1. 수동으로 인스턴스 환경을 구축  
2. 소스 코드를 GitHub에 PR 및 Merge  
3. GitHub Actions를 사용한 CI/CD를 통해 실행 파일을 artifact에 저장  
4. 해당 파일을 서버에 전송하고 배포 스크립트를 실행  
5. 서비스를 시작  

---

## 1.2 기존 배포 방식의 문제점

- 배포 속도 느림
  - MVP 이후 기능 추가로 빈번한 배포가 발생하는데 수동 배포로 인해 속도가 느림
- 수동 설치로 인한 버전 차이
  - 인스턴스마다 JDK, Python, Node 등 실행 환경을 수동 설치 필요
  - 직접 서버에 설치하므로 실수나 오타로 인해 버전 차이가 발생하고 로컬과 서버 간 불일치 가능성 존재
- 확장 시 운영 부담 증가
  - 인스턴스 여러 대로 운영 시 각 서버에 파일 배포와 스크립트 실행이 복잡해짐

---

## 1.3 컨테이너화 결정 이유

- **추천 API 안정성**
    - 추천 서버는 ML 라이브러리(Transformers, torch 등), tokenizer 등 환경 의존성이 강한 구성요소가 많아 장애가 코드 버그보다 환경 차이에서 나는 비율이 높음
    - 컨테이너는 코드뿐만 아니라 런타임, OS 라이브러리, 의존성까지 묶어 동일한 실행 결과 보장
    - 최신 아티팩트를 실행하는 환경을 동일하게 유지하는 것이 핵심이며 이를 컨테이너 이미지로 해결 가능
- **트래픽 스파이크 대응**
    - 점심, 저녁 스파이크에서 동일한 버전을 많이 띄우는 것이 중요
    - 컨테이너는 스케일 아웃이 이미지 pull → 컨테이너 run으로 끝나서 인스턴스 확장이 표준화된 기동 작업
    - 스파이크 대응에서 제일 위험한 것은 ‘수동 설치, 서버마다 결과 달라짐’ 인데 컨테이너는 이 변수 최소화
- **빠른 롤백**
    - 우리 서비스의 UX에서 가장 영향을 많이 미치는 것이 추천 서버 장애
    - 컨테이너는 이미지 태그 단위로 이전 버전으로 즉시 되돌릴 수 있음
    - 롤백 시 이전 버전과 동일 환경이 같이 돌아가 롤백 후 환경 불일치 가능성 낮음
---

## 1.4 컨테이너 관리 도구

| 항목 | **Docker** | **Podman** |
| --- | --- | --- |
| **정의** | 컨테이너화 표준 도구 | 데몬 없는 보안 중심 엔진 |
| 컨테이너 실행 | 중앙 데몬 `dockerd` | 데몬 없음, 개별 프로세스 |
| **보안성** | 중간: 기본은 Root 권한이나 Rootless 가능 | **상: Rootless 기본, 설계부터 격리 강화** |
| **사용 용이성** | **최상: 압도적인 가이드와 자료** | 상: Docker 명령어와 비슷 |
| **이미지 호환성** | Docker 표준 | Docker 표준과 호환 |
| **오케스트레이션** | Swarm, Kubernetes(K8s) | Kubernetes YAML 직접 실행 가능 |
| **성능/확장성** | 안정적이지만 데몬 부하 존재 | 데몬 통신 없어 초기 기동 빠름 |
| **장점** | 거대한 생태계, Compose의 강력함 | 보안 우수, K8s 매니페스트 호환 |
| **단점** | 단일 실패 지점, 기업은 유료 구독 필요 | docker compose와 옵션/권한/빌드 구현 등 차이 존재 |

---

## 1.5 도커 선택 이유 및 영향

- **레퍼런스 풍부**
  - FE/BE/AI 각각 멀티 레포에서 이미지 빌드·푸시가 반복되어 CI 파이프라인을 빠르게 표준화하는 것이 중요
  - Docker는 문서/레퍼런스/트러블 슈팅 사례가 타 도구 대비 압도적으로 많음
  - 레포별로 각각 만들지 않고 공통 패턴으로 빠르게 정착해 초기 배포 체계를 단기간에 안정화 가능
  - <details>
    <summary>Stack Overflow 태그 검색 결과</summary>
    <div markdown="1">
    - docker: 155,476개<br>
    - podman: 902개
    <img width="1020" height="674" alt="image" src="https://github.com/user-attachments/assets/c50b6b0b-6334-4960-9445-ec6286801459" />
    <img width="1020" height="674" alt="image" src="https://github.com/user-attachments/assets/7e8b612f-80c8-4eab-9708-e91a52503c91" />
    </div>
    </details>

- **팀 내에서 익숙함**
  - 팀원들 모두가 이미 Docker 기반 개발/테스트/배포 경험 보유
  - 온보딩이 쉬워 레포가 여러 개여도 동일 규칙으로 맞추기 편함
  - 운영 중 장애 대응 시에도 공유 및 리뷰가 빠름

---

# 2. 인스턴스 결정

## 2.1 목표 트래픽

### 2.1.1 빅뱅 배포 단계에서 예측 트래픽

- 초기 사용자: 150명
- MAU: 100~130명
- DAU: 25~60명
- 피크 동접: 50~60명
- 피크 RPS: 5~8 RPS

---

### 2.1.2 확장 단계에서 예측 트래픽

- 사용자 규모 가정: 가입자 1,000,000명
- 사용자 전환율 기반 DAU 추정
    - 가입자 → MAU 전환 70% → MAU 700,000명
    - MAU → DAU 35% → DAU 245,000명
- 피크 트래픽을 RPS로 환산
    - 피크 동접 비율 가정 범위
        - 보통 피크: 5%
        - 스파이크: 10%
        - 폭주 20%
    - 1인당 요청률 가정 범위
        - 보통 사용: 0.05 req/s (1인당 평균 20초에 1회 요청)
        - 많은 사용: 0.1 req/s (1인당 평균 10초에 1회 요청)
    - 이 값은 화면 구성, 배치 호출, 캐시 여부에 따라 변동될 가능성이 있어 시나리오 기반으로 범위 제시

---

### 2.1.3 테스트 조건

- 백만 사용자 가정으로 확장 가능성을 보기 위한 목적이나 안정성과 비용 효율이 핵심
- FE: 상대적으로 CPU, 메모리 요구가 낮아 저비용 인스턴스부터 검증
- BE: Application 로직과 DB I/O로 병목 가능해 최소 운영 가능한 수준의 범용 인스턴스 기준으로 검증
- DB: 타임아웃, 락 등 발생 시 서비스 안정성에 직결되므로 안정성(실패율<1%) 확보 가능한 최소 스펙 탐색

## FE

**테스트 결과**  
**인스턴스: t4g.small 적용**

| VU | RPS (http_reqs/s) | 실패율 http_req_failed | error_rate | avg | p90 | p95 | max | Threshold(p95<3s) | Threshold(fail<1%) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 50 | 492.75 | 0.00% | 0.00% | 64.75ms | 98.51ms | 114.58ms | 361.91ms | Pass | Pass |
| 100 | 842.00 | 0.00% | 0.00% | 77.97ms | 114.88ms | 131.11ms | 280.19ms | Pass | Pass |
| 150 | 979.11 | 0.00% | 0.00% | 103.75ms | 152.78ms | 176.39ms | 1.16s | Pass | Pass |
| 200 | 927.27 | 0.00% | 0.00% | 150.17ms | 267.78ms | 331.82ms | 1.67s | Pass | Pass |
| 250 | 1236.76 | 0.00% | 0.00% | 140.49ms | 217.82ms | 247.83ms | 2.33s | Pass | Pass |
| 300 | 1274.32 | 0.00% | 0.00% | 165.35ms | 252.70ms | 277.64ms | 2.39s | Pass | Pass |

→ t4g.small 기반 FE 운영 가능으로 판단


## BE

**테스트 결과 1**  
**BE: t4g.medium + DB: t4g.small**

| VU | RPS (http_reqs/s) | 실패율 http_req_failed | error_rate | avg | p90 | p95 | max | Threshold(p95<3s) | Threshold(fail<1%) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 50 | 98.27 | 0.32% | 0.32% | 0.31s | 1.68s | 1.83s | 3.41s | Pass | Pass |
| 100 | 103.40 | 0.13% | 0.13% | 0.69s | 4.06s | 4.29s | 8.37s | Fail | Pass |
| 150 | 103.26 | 0.22% | 0.22% | 1.10s | 6.52s | 6.72s | 13.3s | Fail | Pass |
| 200 | 104.64 | 0.14% | 0.14% | 1.45s | 8.69s | 8.97s | 25.72s | Fail | Pass |
| 250 | 99.83 | 0.78% | 0.78% | 1.86s | 4.73s | 14.34s | 30.49s | Fail | Pass |
| 300 | 103.76 | 1.04% | 1.04% | 2.09s | 2.79s | 14.00s | 31.24s | Fail | Fail |

**에러 원인:** DB에서 타임아웃 발생  
<img width="1050" height="370" alt="image" src="https://github.com/user-attachments/assets/46e4722d-641f-4d40-a25c-4039236a14dd" />



**테스트 결과 2**  
**BE: t4g.medium + DB: t4g.medium**

| VU | RPS (http_reqs/s) | 실패율 http_req_failed | error_rate | avg | p90 | p95 | max | Threshold(p95<3s) | Threshold(fail<1%) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 50 | 81.49 | 0.00% | 0.00% | 0.390s | 2.00s | 2.24s | 4.47s | O | O |
| 100 | 94.32 | 0.00% | 0.00% | 0.772s | 4.23s | 4.55s | 12.42s | X | O |
| 150 | 96.09 | 0.00% | 0.00% | 1.18s | 7.09s | 7.27s | 20.64s | X | O |
| 200 | 94.20 | 0.00% | 0.00% | 1.63s | 9.44s | 9.66s | 18.97s | X | O |
| 250 | 94.06 | 0.52% | 0.52% | 1.96s | 8.50s | 10.71s | 30.51s | X | O |
| 300 | 99.30 | 0.61% | 0.61% | 2.20s | 5.10s | 11.08s | 31.15s | X | O |

---

### 2.1.4 결론

- **실패율 < 1%: DB는 t4g.medium로 채택**
  - DB가 t4g.small인 환경에서 VU=300 구간 실패율 1.04%로 기준 초과 발생
  - t4g.medium 환경에서는 VU=300 구간 실패율 0.61%로 기준 만족 유지
  - **부하가 높은 구간에서 안정성을 위해** t4g.medium 인스턴스로 결정
- **p95 < 3s: 발생한 병목이 DB 단독 요인이라고 설명하기 어려움**
  - 두 환경 모두 VU=50 구간에서만 p95 기준 충족
  - VU=100부터 p95 기준 미충족 지속
  - **응답 지연 병목이 DB 단독 요인으로 설명되기 어려운 상황**이라는 판단
- **RPS 지표 해석 기준: 처리량 단독 최적화 지양**
  - 지연 증가 시 서버/DB 내부 대기 발생 가능
  - k6는 응답이 느려지면 요청을 덜 보내는 구조라 RPS 수치가 처리 능력만 반영하지 않을 수 있음
  - **p95 악화 및 실패율 증가 동반 여부를 우선 평가하는 기준** 적용
- **최종 결정: 안정성 우선 기준에 따라 DB를 t4g.medium로 운영**

### 2.1.5 백만 가입자 가정에서의 용량 선정

## 백만명을 피크 RPS로 환산해야 하는 이유

- 서버 대수는 **사용자 수가 아니라 RPS**에 의해 결정됨
- 따라서 트래픽을 **RPS로 변환**한 뒤, 테스트로 얻은 **세트당 처리량**으로 나눠 용량을 산정



### 백만 가입자 기준 DAU 산정

- 가입자: **1,000,000명**
- 가입자 → MAU 전환 **70%**: **MAU 700,000명**
- MAU → DAU 전환 **35%**: **DAU 245,000명**



### 서버 한 대(세트)의 처리량 정의

부하테스트에서 **BE+DB**는 VU 증가에도 RPS가 **80~100 수준에서 포화**되는 양상으로 관찰됨.

- 안정성 기준: **~100 RPS / 세트**
- **p95 < 3s** 고려 기준: **~80 RPS / 세트**

운영에서는 트래픽 편차, 장애, GC 등을 고려해 **30~50% 버퍼**를 추가로 반영.



### 시나리오별 피크 RPS 및 필요 세트 수

| 시나리오 | 피크 동접 비율 | 1인당 요청률 (req/s) | 피크 동접(명) = DAU×비율 | 피크 RPS = 동접×요청률 |
| --- | ---:| ---:| ---:| ---:|
| S1 (보통 피크) | 5% | 0.05 | 12,250 | 612.5 |
| S2 (스파이크) | 10% | 0.05 | 24,500 | 1,225 |
| S3 (폭주) | 20% | 0.10 | 49,000 | 4,900 |



### 필요 서버 수(세트 수) 산정

### S1
- 이론상
  - 612.5 / 100 = **약 7대**
  - 612.5 / 80 = **약 8대**
- 운영 버퍼 30~50% 포함: **10 ~ 12대**

### S2
- 이론상
  - 1,225 / 100 = **약 13대**
  - 1,225 / 80 = **약 16대**
- 운영 버퍼 30~50% 포함: **18 ~ 24대**

### S3
- 이론상
  - 4,900 / 100 = **49대**
  - 4,900 / 80 = **약 62대**
- 운영 버퍼 30~50% 포함: **65 ~ 90대**

---

## 2.1.6 해석

- 본 산정은 **한 서버(세트)의 처리량이 일정하게 유지**된다는 가정 하에 계산한 예측치
- 현재 테스트 결과는 **p95 악화 및 RPS 포화** 양상이 있어, **BE만 늘린다고 처리량이 선형으로 늘지 않을 수 있음**
  - DB, 쿼리, 캐시 등 **공유 자원 병목** 발생 시 **DB 확장**이 병행되지 않으면 스케일 아웃 효과가 제한될 수 있음
- 따라서 백만 사용자 대응은 아래 전제를 포함한 용량 계획으로 정의
  - **BE 스케일 아웃 + DB 안정성 확보 + 캐시/쿼리 최적화**


---

# 2.2 인스턴스 타입 선택 이유

**선택: t계열(burstable)**

Damo 서비스는 회식 장소 추천 AI 서비스로 특정 시점(늦은 오전/늦은 오후)에 트래픽이 몰릴 확률이 높음.  
t계열이 m계열(non-burstable)에 비해 비용 대비 효율에서 유리한 경우:

- 평소 CPU 사용률이 낮음
- 피크가 짧게 오고 다시 내려감
- 피크 동안 크레딧(버스트)으로 버틸 수 있음

---

## t3 vs t4g

| 특징 | **T3 (Intel)** | **T4g (Graviton2)** |
| --- | --- | --- |
| 프로세서 | Intel x86 기반 | AWS Graviton2 (Arm 기반) |
| 성능 | 표준 | T3 대비 약 40% 향상 |
| 비용 | 표준 | T3 대비 약 20% 저렴 |
| 주요 장점 | 광범위한 호환성 | 높은 성능 대비 낮은 비용 |
| 단점 | 상대적으로 높은 비용 | Arm 아키텍처 지원 확인 필요 |

→ t4g가 t3보다 성능 및 비용 효율성에서 우수하여 **t4g로 선택**

---

## 2.3 데이터 저장 방식

| 서비스 | 데이터 저장 방식(권장, 단일 EC2 기준) |
| --- | --- |
| MySQL | **EBS 볼륨을 EC2에 연결 후 `/data`로 마운트** → 컨테이너는 `/data/mysql:/var/lib/mysql`로 연결해 **인스턴스 교체/재시작에도 데이터 유지** |
| Redis | 캐시 용도이기 때문에 데이터 손실 허용 가능. 복구가 필요하면 **EBS에 `/data` 마운트** → `/data/redis:/data`로 연결하고 **AOF(`appendonly yes`, `appendfsync everysec`) 영속성 사용** |
| Next.js, Spring Boot, WebSocket | **Stateless**로 운영(컨테이너 내부에 영속 저장 없음). 로그/업로드가 필요하면 별도 스토리지로 분리하여 배포 및 재시작 영향 최소 |
| 식당 이미지, 업로드 파일(정적 리소스) | **S3에 저장** → DB(MySQL)에는 **S3 객체 URL만 저장** |
| Docker 이미지 | **ECR에 저장**(이미지 레지스트리) → 배포 시 EC2가 ECR에서 pull 하여 실행 |

---

# 3. 컨테이너 관리 전략

## 3.1 이미지 레지스트리

- Amazon ECR(Elastic Container Registry) 사용
- 모든 컨테이너 이미지는 ECR에 저장 및 버전 관리됨
- CI/CD 파이프라인(GitHub Actions 등)에서 이미지 빌드 후 ECR로 push
- ECR Push → CodeDeploy → EC2 Pull & Deploy 구조

---

## 레지스트리 서비스 비교

| 관점(운영 포인트) | **ECR (선택)** | GHCR | Docker Hub |
| --- | --- | --- | --- |
| 권한 및 인증 | IAM Role로 pull 권한 부여 → 서버 늘어도 secret 관리 최소화 | GitHub 토큰/패키지 권한 중심 → 서버 쪽 토큰/자격증명 관리 필요 | 계정/토큰 기반 → 서버 수 늘수록 credential 관리 부담 |
| 네트워크, 보안 | VPC Endpoint로 인터넷 없이 pull 가능 → 보안/비용 설계에 유리 | 보통 인터넷 경유 pull | 보통 인터넷 경유 pull |
| 배포 확장성 | 인스턴스 늘어도 Role+태그 기반 운영 가능 | 인스턴스 증가 시 토큰 배포/로테이션 작업 증가 가능 | 동일하게 credential 운영 작업 증가 |
| 현 아키텍처와 결합 | EC2/ECS/CodeDeploy/CloudWatch 등 AWS 내 결합 유리 | GitHub 중심 운영에 유리 | 범용이지만 AWS 네이티브 결합 약함 |
| 운영 리스크(정책 변화 대응) | AWS 계정 단위로 정책 통제 쉬움 | GitHub 정책/권한 체계 영향 | 외부 서비스 정책(요금/제한) 영향 가능 |
| 정리 | AWS 안에서 권한/네트워크/운영 단순화 | GitHub 생태계 안에서 편함 | 범용적이며 간편(소규모/개발용 무난) |

---

## 3.2 태깅 정책

- 개발/배포환경: 커밋 기반 태그 (`branch-shortCommitHash`)
- 스크립트: `latest` 태그

### 3.2.1 태깅 형식

- main: `main-[version]-[짧은 커밋 해시]`  
  - 예: `main-1.0.1-23b2l1a`
- dev: `dev-[브랜치명]-[짧은 커밋 해시]`  
  - 예: `dev-feat-23b2l1a`

### 3.2.2 사용 이유 및 장점

1. **버전 추적성 확보**
   - 어떤 커밋 기준으로 이미지가 빌드되었는지 명확
   - 문제 발생 시 커밋 해시 기준으로 해당 이미지로 롤백 가능
2. **CI/CD 파이프라인과 연계 용이**
   - GitHub Actions에서 커밋 해시 기반 자동 태그 생성 가능
   - 배포마다 고유 태그 부여 → 동시 배포 충돌 방지 및 이전 이미지 보존에 유리
3. **브랜치별 관리 가능**
   - 접두어로 운영/테스트 환경 구분 가능
   - 태그 기반 룰(예: 운영은 `main-*`만 허용 등) 설정 가능

### 3.2.3 Latest Tag

- 항상 최신 빌드본을 가리키는 태그
- 모든 인스턴스 및 deploy script는 `latest` 태그만 pull하도록 설정
- 스크립트 수정 없이 배포 명령어 단순화/통일

---

## 3.3 개발 환경과 운영 환경의 컨테이너 활용 차이

| 항목 | 개발 환경(Dev) | 운영 환경(Prod) |
| --- | --- | --- |
| 인프라 구성 | 단일 EC2 인스턴스에서 각 서비스 독립 실행 | Auto Scaling Group(ASG) 기반 멀티 인스턴스 구성 |
| 배포 구조 | Blue-Green 없이 직접 덮어쓰기 방식 배포 | Blue-Green 배포 전략 적용 (ALB + 2개 TG) |
| 컨테이너 실행 방식 | GitHub Actions → ECR → CodeDeploy 자동 배포 | GitHub Actions → ECR → CodeDeploy 자동 배포 |
| 네트워크 구성 | ALB가 모든 트래픽을 받아 FE/BE로 분산 | ALB가 모든 트래픽을 받아 FE/BE로 분산 |
| 리버스 프록시 | ALB가 Next.js 컨테이너 앞에서 포워딩 | ALB가 Next.js 컨테이너 앞에서 포워딩 |
| 데이터베이스 | EC2 내부에서 MySQL/Redis 컨테이너 실행 (Private subnet) | EC2 내부에서 MySQL/Redis 컨테이너 실행 (Private subnet) 또는 관리형 서비스 |
| 헬스체크 | ALB Health Check 연동 | ALB Health Check 연동 |
| 인증/보안 구성 | 개발 편의 우선(제한 완화) | SG/ALB 보안 정책으로 IP 및 포트 제한 강화 |

> 운영 환경은 가용성/확장성/장애 대응을 고려해 Blue-Green 및 ASG(미정) 등을 갖추고,  
> 개발 환경은 빠른 테스트와 단순 구성을 우선시하여 최소 구성으로 유지한다.

---

# 4. 배포 절차 변화

## 4.1 배포 방식 비교

| 항목 | 기존 방식(소스 배포) | Docker 기반 배포 |
| --- | --- | --- |
| 배포 속도 | 약 4~6분 (서버에서 빌드 포함) | 2~3분 (이미지 실행만) |
| 환경 일관성 | 낮음 | 매우 높음 |
| 확장성 | 낮음 | 높음 (이미지 복제) |
| 버전 관리 | Git commit 기반 | 이미지 태그 기반 |
| 실패 복구(롤백) | 재배포 필요 | 이미지 교체로 즉시 복구 |
| 운영 복잡도 | 운영 개입 필요 | 자동화 가능 |

---

## 4.2 배포 절차 비교

### Before) 기존 배포 절차 (CI/CD)

1. 각 서비스 별 초기 세팅
2. GitHub Actions 빌드, 빌드 산출물 전송 (SCP)
3. GitHub Actions → SSH 접속
4. `deploy.sh` 실행 (PM2)
5. 헬스체크 자동화
6. Discord 자동 알림(성공/실패)
7. 롤백 시 수동으로 서버에 저장된 이전 산출물 기반 재실행

### After) Docker 기반 배포 절차 (블루/그린)

1. GitHub Actions → Docker Image Build
2. ECR Push
3. CodeDeploy + ASG 템플릿(미정)
4. Green 인스턴스 재배포
5. 헬스체크 자동화
6. ALB 트래픽 전환 Blue → Green
7. Discord 자동 알림(성공/실패)
8. 롤백 시 이전 Target Group으로 라우팅 스위치

---

## 4.3 블루/그린 배포 이유

- 배포 안정성 확보에 유리
  - 트래픽을 통째로 스위치하므로 장애 발생 시 즉시 복구 가능
  - 초·중기 서비스에서 치명적인 요소는 배포로 인한 서비스 불가/장애
- 구현 대비 효과가 큼
  - ALB Target Group 스위치/라우팅 규칙 변경으로 빠르게 롤백 가능
- 롤링 배포 대비
  - 구/신버전이 동시에 운영돼 추천 품질이 섞이고 원인 추적이 어려울 수 있음
  - 장애 시 즉시 스위치백이 가능한 블루/그린 대비 롤백이 재배포에 가까워 초기 운영 안정성 측면에서 불리
- 카나리 배포 대비
  - 향후 AI 추천 품질을 A/B 테스트처럼 검증하기에 적합
  - 다만 Docker 기반 배포(Ver2) 단계에서는 지표/유의미성/트래픽 분배/관측 체계가 아직 고정되기 어려움
  - 따라서 **현재는 전환/롤백이 단순한 블루/그린을 먼저 적용**, 이후 필요 시 카나리로 확장

---

# 5. 아키텍처
<img width="850" height="738" alt="image" src="https://github.com/user-attachments/assets/7c544947-ef44-442d-b130-d0f0be9f367a" />

- 참고 링크
  [[CL] 아키텍쳐 설계 및 기술 사용 이유](https://github.com/100-hours-a-week/8-team-name-wiki/wiki/%5BCL%5D-%EC%95%84%ED%82%A4%ED%85%8D%EC%B3%90-%EC%84%A4%EA%B3%84-%EB%B0%8F-%EA%B8%B0%EC%88%A0-%EC%82%AC%EC%9A%A9-%EC%9D%B4%EC%9C%A0)

# 6. DB(직접 설치, 컨테이너, RDS)
## 1) DB 직접 설치 대신 Docker Container를 쓰는 이유

- 재현성/표준화
    - 로컬과 서버 환경을 이미지로 고정해 환경을 일관되게 유지하며 구성 표준화 쉬움
- 배포/롤백 단순화
    - 이미지 버전 태그로 쉽게 교체 가능
    - 서버에 직접 설치하고 설정을 변경하지 않아 운영 및 자동화가 단순
- 환경 격리와 데이터 지속성 확보
    - DB 런타임/설정을 컨테이너로 격리해 호스트 환경 오염과 의존성 충돌을 감소
    - 영속 스토리지(EBS/PV 등)와 결합해 재시작, 재배포에도 데이터 디렉터리를 안정적으로 유지할 수 있음

---

## 2) Docker Container 대신 RDS(관리형 DB)를 쓰는 이유

### damo 서비스에서 중요한 부분

1. 트래픽 탄력성(스파이크 대응 성능):
    - 특정 시간대 트래픽 급증에도 응답 지연/에러 없이 처리
2. 가용성(안정성): 
    - 추천 과정에서 다운되면 재초대/재알림/재투표로 사용자 비용이 커지므로 장애를 최소화

### DB 서버가 필요한 기본 역량

- 읽기 확장성(읽기 요청이 많아질 경우)
    - 조회가 늘어날수록 SELECT 부하를 분산할 수 있어야 함(Replica/Reader)
- 가용성(장애 대응)
    - DB 장애 시 추천/투표 흐름이 끊기면 재 실행 과정 사용자 비용이 커서, 빠른 복구/Failover가 필요
- 데이터 보호(백업/복구)
    - 추천/투표 결과는 서비스 품질뿐 아니라 데이터 자산(학습 데이터로 활용)이 될 수 있어, 시점 복구/백업 체계가 중요

## 3) 비교

컨테이너 만으로도“구성”은 가능하지만 운영에서의 문제(백업/복구/장애 대응/패치/모니터링)까지 직접 구현해서 대응하기에는 어려움 존재

스파이크형 서비스(점심/저녁 집중)에서 장애가 나면 바로 UX/신뢰도 타격 →  복구/운영 리스크 > RDS 비용

회식 장소 추천 과정은 그룹원 참여 요청 → 투표 → 장소 추천 과정이 비교적 길게 유지되기 때문에 서비스 다운시 해당 과정을 다시 진행해야 함

또한 회식 장소 추천은 투표/추천 결과/식당 선택 여부 같은 핵심 데이터가 있어 “데이터 꼬임/유실” 대응이 중요 → 자동 백업/복구 체계가 큰 가치

---

## 4) DB 설계/확장 로드맵

- 초기: RDS Single-AZ 1대로 시작
- 확장 조건
    - 트래픽 증가에 따른 HA 필요(장애가 치명적) → Multi-AZ로 전환(가용성 목적)
    - SELECT 병목 확인(피크 시간 CPU/슬로우쿼리/Top SQL이 SELECT 등등) → Read Replica 추가(예: large+medium)
    - 쓰기/락 병목이면 Replica보다 Writer 스케일업/쿼리, 인덱스/캐시 최적화가 우선
### 로드맵
    
### Stage 1 — V1 ~ V2 런칭 (최소 비용, 관측 중심)
    
목표: 아키텍처를 구축하고 서비스 구현이 우선 + 병목을 관측할 수 있는 상태
    
- RDS: Writer `db.t4g.medium` or `db.t4g.large` × 1 (Single-AZ)
- Read Replica: 없음
- 대상 피크 RPS: ~200
- 대상 MAU(예상): ~16만
개발, 운영 포인트:
- 슬로우쿼리/인덱스
- Hikari pool
- RDS CPU/Connections/Latency
    
예상 비용:
- db.t4g.medium 1대  or db.t4g.large 1대
   - 2주: $34.27 ~ $68.21
---
    
### Stage 2 — 성장 + 스파이크(최대 1,225 RPS) 대응 (비용 우선)
목표: “최대 1,225 RPS까지 버틸 수 있는 구성(읽기 분산 중심)”
    
- RDS Writer: `db.t4g.large × 1`
- RDS Reader: `db.t4g.medium ~ 3`
    - 운영 단순화가 더 중요하면: `db.t4g.large × 2`로 대체 가능
- 대상 피크 RPS: ~400 ~ 1,225
- 대상 MAU(예상): ~32만 ~ 100만
    
개발, 운영 포인트:
- 스파이크에서 대부분은 “투표/결과 보기”로 읽기 트래픽이 많아지기 쉬움
    - read replica로 수평 확장
- writer는 정합성, 분산 기준등의 구현 어려움 존재. 고려 X
- HA를 위한 추가 인스턴스 1개
    
예상 비용:
- db.t4g.large (Single-AZ, Multi-AZ) + Reader db.t4g.medium ~ 3
    - 2주: Max $239.23
---
    
### Stage 3 — 한계 (Writer 병목/지속 부하 구간)
목표: “read replica 추가로 해결 안 되는 구간(쓰기/락/커밋)이 병목이면 구조 전환”
- RDS Writer 스케일업: `db.t4g.large → db.m7g.large 이상`(지속성능형) *또는 더 상위*
- RDS Reader: 현 구성 유지 + 필요 시 증설
- 대상 피크 RPS 1,225 초과, 또는 1,225 내에서도 writer가 병목일 때
- 대상 MAU(예상): 100만+
    
개발, 운영 포인트:
- 데이터 모델 개선:
    - 투표/카운터 핫스팟(UPDATE cnt=cnt+1) 제거(append-only/Redis 카운터/배치 집계 등..)
    - 폴링 최소화(SSE/WebSocket/캐시 등)
    
예상 비용
- db.m7g.large (Multi-AZ) + Reader db.t4g.medium × 3
    - 2주: Max: $260.33 (Writer를 추가로 scale up하거나 Writer 분산 도입하면 비용 +)

---

### 5) 비용
- EC2+컨테이너가 일반적으로 저렴
    - HA와 읽기 분산을 직접 구현하더라도, 결국 필요한 DB 인스턴스 수(Primary + Replica)는 RDS 구성과 동일
- RDS는 일반적으로 비쌈(관리형 프리미엄 - 장애 감지·승격·엔드포인트 전환·백업/복구·모니터링)

구분 | 타입 | 시간당 | 비고
-- | -- | -- | --
EC2 | t4g.medium | 0.0416 | 서울(ap-northeast-2)
EC2 | t4g.large | 0.0832 | 서울(ap-northeast-2)
RDS | db.t4g.medium | 0.102 | 서울(ap-northeast-2)
RDS | db.t4g.large | 0.203 | 서울(ap-northeast-2)
RDS | db.m7g.large | 0.2344 | 서울(ap-northeast-2)


<!-- notionvc: 2df7ba47-5c58-4865-b8b5-770b00e566e1 -->
---

# 6. CI/CD 다이어그램
<img width="982" height="426" alt="image" src="https://github.com/user-attachments/assets/b2511c77-cd10-42ce-90a4-70b9dfe2fbc3" />

1. 개발자가 GitHub에 PR 생성 및 merge
2. GitHub Actions(CI/CD) 워크플로우 트리거
3. GitHub Actions에서 deploy artifacts 준비
   - `appspec.yml` + deploy scripts 포함한 **deploy zip** 생성
   - 애플리케이션 **Docker 이미지 build**
4. GitHub Actions에서 업로드
   - deploy zip을 **S3에 업로드**
   - Docker 이미지를 **ECR에 push**
   - CodeDeploy Deployment 생성
5. CodeDeploy가 Deployment Group의 EC2 대상으로 배포 시작
6. 각 EC2의 CodeDeploy Agent가 배포를 받아 처리
   - S3에서 deploy zip 다운로드
   - `appspec.yml` lifecycle 순서대로 스크립트 실행
7. deploy scripts
   - ECR에서 새 이미지 pull
   - 기존 컨테이너 stop/remove
   - 새 컨테이너 run

---

# 7. Docker 기술 요소 요약

| 구성 요소 | 베이스 이미지 | 컨테이너 수 | 주요 포트 | 역할 |
| --- | --- | --- | --- | --- |
| Next.js | `node:24-alpine` | EC2 당 1개 | 3000 | 클라이언트 UI 및 SSR |
| Spring Boot | `eclipse-temurin:21-jdk`, `eclipse-temurin:21-jre-alpine` | EC2 당 1개 | 8080 | API 서버 |
| FastAPI | `python:3.10-slim` | EC2 당 1개 | 8000 | AI API 서버 + 추론 모델 |
| MySQL | `mysql:8.4` | EC2 당 1개 | 3306 | 서비스 데이터 저장 |
| Redis | `redis:7.2-alpine` | EC2 당 1개 | 6379 | 캐시 및 Pub/Sub |

---

## 7.1 Base 이미지 선택 이유

### FE: `node:24-alpine`

- ARM 지원: O
- 사이즈: 57.33 MB
- 선택 이유:
  - FE는 배포 빈도 높고 이미지 pull/push가 잦아서 경량 베이스로 전송/부팅 속도 이득
  - `node:24`는 현 시점 기준 지원 기간이 길어 장기 운영에서 업그레이드 부담 낮춤
  - (단, `sharp` 같은 네이티브 모듈이 많으면 Alpine에서 호환 이슈가 날 수 있어 검증 필요)

### BE: `eclipse-temurin:21-jre-alpine`

- ARM 지원: O
- 사이즈: 72.63 MB
- 선택 이유:
  - Temurin은 `21-jre-alpine`처럼 JRE-only + Alpine 조합을 공식 이미지로 제공 → 런타임 경량화 전략을 표준적으로 구현 가능
  - 런타임에는 JRE만 포함되므로 이미지 크기와 취약점 표면을 줄여 배포/운영 효율 상승
  - Alpine 베이스로 이미지 전송 비용과 기동 시간을 줄이는 경량화 이점
  - API 서버는 스케일 아웃 가능성이 높아 이미지 교체가 잦아질 수 있어 멀티스테이지+경량 런타임이 배포 시간/네트워크 비용 절감에 유리

### AI: `python:3.10-slim`

- ARM 지원: O
- 사이즈: 43.48 MB
- 선택 이유:
  - NumPy/Pandas 등은 C/Fortran 확장 모듈 포함
  - PyPI의 사전 빌드 wheel은 대부분 glibc 기반(manylinux) → musl 기반 Alpine과 호환 안 되는 경우 많음
  - Alpine에서는 소스 컴파일이 필요해 빌드 시간이 크게 증가(의존성 많은 AI에서 CI 병목)
  - slim 이미지는 glibc 기반이라 PyPI wheel을 그대로 설치 가능

---

# 8. 환경 변수

## Next.js

| 환경변수 | 설명 | 예시 |
| --- | --- | --- |
| `NEXT_API_URL` | 브라우저에서 사용할 백엔드 API 주소 | `https://api.example.com` |
| `NODE_ENV` | 환경 구분(개발/운영) | `prod` 또는 `dev` |

## Spring Boot

| 환경변수 | 설명 | 예시 |
| --- | --- | --- |
| `SPRING_DATASOURCE_URL` | MySQL 접속 주소(JDBC) | `jdbc:mysql://db:3306/appdb` |
| `SPRING_DATASOURCE_USERNAME` | DB 접속 ID | `appuser` |
| `SPRING_DATASOURCE_PASSWORD` | DB 접속 비밀번호 | `securepassword` |
| `JWT_SECRET` | JWT 서명 키(보안 정보) | `super-secret-key` |
| `REDIS_HOST` | Redis 접속 주소 | `redis://redis:6379` |
| `FAST_API_URL` | AI 서버 URL | `https://ai-api.example.com` |
| `ENV` | 실행 환경 | `prod` 또는 `dev` |

## AI (FastAPI + AI Model) (임시)

| 환경변수 | 설명 | 예시 |
| --- | --- | --- |
| `API_HOST` | FastAPI 바인딩 호스트 | `0.0.0.0` |
| `API_PORT` | FastAPI 리스닝 포트 | `8000` |
| `ENV` | 실행 환경 | `prod` 또는 `dev` |
| `CHROMA_HOST` | ChromaDB 호스트 | `localhost` 또는 `chroma` |
| `CHROMA_PORT` | ChromaDB 포트 | `8001` |
| `HF_HOME` | HF 홈(캐시/설정) 루트 | `/cache/huggingface` |
| `TRANSFORMERS_CACHE` | transformers 캐시 디렉토리 | `/cache/huggingface/transformers` |
| `HF_HUB_DISABLE_TELEMETRY` | 텔레메트리 비활성화 | `1` |
| `HUGGINGFACE_HUB_TOKEN` | HF Hub 인증 토큰 | `hf_xxxxxxxxxxxxxxxxx` |

## MySQL

| 환경변수 | 설명 | 예시 |
| --- | --- | --- |
| `MYSQL_ROOT_PASSWORD` | 루트 비밀번호 | `rootpass` |
| `MYSQL_DATABASE` | 기본 DB 이름 | `ktb8` |
| `MYSQL_USER` | 유저명 | `ktb8user` |
| `MYSQL_PASSWORD` | 유저 PW | `ktb8pass` |

## Redis

- 별도 환경변수 없이 기본 설정으로 실행 가능

---

# 9. Dockerfile, docker-compose.yml

## FE (Next.js)

**Dockerfile**

```dockerfile
# 의존성 설치
FROM node:24-alpine AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci

# 빌드
FROM node:24-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

# 실행
FROM node:24-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production

COPY --from=builder /app/public ./public
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static

EXPOSE 3000
CMD ["node", "server.js"]
```

**docker-compose.fe.yml**

```yaml
version: "3.8"

services:
  nextjs:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: nextjs-app
    restart: always
    environment:
      PORT: "3000"
      NODE_ENV: "production"
    ports:
      - "3000:3000"
```

---

## BE (Spring)

**Dockerfile**

```dockerfile
FROM eclipse-temurin:21-jdk-alpine AS builder
WORKDIR /app

COPY gradlew .
COPY gradle/ gradle/
COPY build.gradle settings.gradle ./
RUN chmod +x gradlew
RUN ./gradlew --no-daemon dependencies

COPY src/ src/
RUN ./gradlew --no-daemon bootJar -x test

FROM eclipse-temurin:21-jre-alpine AS runner
WORKDIR /app
ENV JAVA_OPTS=""

COPY --from=builder /app/build/libs/app.jar /app/app.jar

EXPOSE 8080
ENTRYPOINT ["sh","-c","java $JAVA_OPTS -jar /app/app.jar"]
```

- Gradle에서 bootJar 이름을 `app.jar`로 고정
- `ENTRYPOINT ["java", ...]`(exec form)은 쉘을 안 거치므로 `$JAVA_OPTS`가 자동 적용되지 않음  
  → `sh -c`를 거쳐 `java $JAVA_OPTS ...` 실행

**docker-compose.be.yml**

```yaml
version: "3.8"

services:
  springboot-server:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: springboot-server
    ports:
      - "8080:8080"
    env_file:
      - .env
    environment:
      SPRING_PROFILES_ACTIVE: prod
      JAVA_OPTS: ""
    restart: always
```

---

## AI (FastAPI)

**Dockerfile**

```dockerfile
FROM python:3.10-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000
CMD ["gunicorn","-k","uvicorn.workers.UvicornWorker","app:app","--bind","0.0.0.0:8000","--workers","2"]
```

- gunicorn + uvicorn worker 조합(프로세스 여러 개로 CPU 활용)

**docker-compose.ai.yml**

```yaml
version: "3.8"

services:
  chroma-db:
    image: chromadb/chroma
    container_name: chroma-db
    ports:
      - "8001:8000"  
    volumes:
      - chroma_data:/chroma/.chromadb
    restart: always
    healthcheck:
      test: ["CMD-SHELL", "wget -qO- http://localhost:8000/api/v2/heartbeat >/dev/null 2>&1 || wget -qO- http://localhost:8000/api/v1/heartbeat >/dev/null 2>&1"]
      interval: 10s
      timeout: 5s
      retries: 10

  ai-server:
    build: ./ai-server
    container_name: ai-server
    ports:
      - "8000:8000"
    env_file:
      - .env
    environment:
      CHROMA_HOST: "http://chroma-db:8000"
      HF_HOME: "/cache/huggingface"
      TRANSFORMERS_CACHE: "/cache/huggingface"
      HF_HUB_DISABLE_TELEMETRY: "1"
      # private 모델이면 아래 토큰 필요
      # HUGGINGFACE_HUB_TOKEN: "${HUGGINGFACE_HUB_TOKEN}"
    volumes:
      - hf_cache:/cache/huggingface
    depends_on:
      chroma-db:
        condition: service_healthy
    restart: always

volumes:
  chroma_data:
  hf_cache:
```

---

## MySQL, Redis

```yaml
version: "3.8"

services:
  mysql:
    image: mysql:8.0
    container_name: mysql
    restart: always
    environment:
      MYSQL_DATABASE: ktb8
      MYSQL_USER: ktb8user
      MYSQL_PASSWORD: ktb8pass
      MYSQL_ROOT_PASSWORD: rootpass
      TZ: Asia/Seoul
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql
    command: >
      --character-set-server=utf8mb4
      --collation-server=utf8mb4_0900_ai_ci

  redis:
    image: redis:7-alpine
    container_name: redis
    restart: always
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    command: ["redis-server", "--appendonly", "yes", "--appendfsync", "everysec"]

volumes:
  mysql_data:
  redis_data:
```
