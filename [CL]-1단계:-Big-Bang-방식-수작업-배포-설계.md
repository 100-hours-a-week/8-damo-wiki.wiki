<h2>1.1 도입 배경</h2>
<h3>서비스 현황</h3>
<p>현재 서비스 현황:</p>
<ul>
<li><strong>구성 요소</strong>: 프론트엔드(React), 백엔드(Spring Boot), AI (FastAPI)</li>
<li><strong>사용자 규모</strong>: 일일 활성 사용자 약 150명 (카카오테크 부트캠프로 출근하는 사람들 대상)</li>
<li><strong>트래픽 패턴</strong>: 오후 (12시 ~ 16시)에 장소 추천 시 사용 / 퇴근 직전에 장소 투표 및 확정 시 사용하여 트래픽이  발생할 것으로 예상</li>
<li><strong>배포 빈도</strong>: 주 1회 정기 배포</li>
<li><strong>개발팀 규모</strong>: FE 1명, BE 1명, AI/ML 2명, 클라우드 2명</li>
</ul>
<h3>빅뱅 배포 방식 선택 이유</h3>

- MVP 단계에서 빠른 배포를 우선으로 하여 인프라 복잡도를 최소화해 개발 속도와 시장 반응을 확보하기 위함

- 초기에는 서비스 구조가 단순해 수작업 배포로도 운영 가능 

- 향후 트래픽 상승 시 단계적으로 CI/CD → 무중단 배포로 고도화 계획 
<br>
<h3>아키텍처</h3>
<img width="541" height="529" alt="Screenshot 2026-01-08 at 10 45 23" src="https://github.com/user-attachments/assets/1a5cfaaf-b345-43f9-81b6-0bd98305855f" />
<br><br/>

### AWS 선택 이유
- AWS와 다른 클라우드 서비스의 비슷한 스펙의 인스턴스 예상 비용 비교
    - AWS가 다른 서비스 대비 비용면에서 큰 장점이 있지는 않지만, 팀이 AWS에 예산이 존재하며 MVP 기준 비용차이가 크지 않아 현재 예산 내에서 충분히 처리가능함

클라우드 | 스펙이 비슷한 타입 | 시간당 | 2주(336h)
-- | -- | -- | --
AWS | t4g.large (2 vCPU, 8GiB) | $0.0867/h | $29.13/2w
GCP | e2-standard-2 (2 vCPU, 8GiB) | $0.07/h | $23.52/2w
Azure | D2ads v5 (2 vCPU, 8GiB) | - | $30.99/2w(1년 플랜 시)
OCI (Oracle Cloud) | Ampere A1 Flex (2 OCPU + 8GB) | $0.032/h (= 2×$0.01 + 8×$0.0015) | $10.75/2w
Scaleway | POP2-2C-8G (2 vCPU, 8GB) | €0.0735/h | €24.69/2w

- AWS는 클라우드 서비스 중 가장 높은 사용률을 보여주기 때문에 많은 레퍼런스 존재
    - 문제가 발생했을 때 이에 대한 빠른 대응에 유용
    - Synergy Research Group의 분기 리포트(https://www.srgresearch.com/articles/cloud-market-share-trends-big-three-together-hold-63-while-oracle-and-the-neoclouds-inch-higher)
    - Stack Overflow 설문조사(https://survey.stackoverflow.co/2024/technology)
    - Stack Overflow 태그 기준 ([https://stackoverflow.com/questions/tagged/amazon-web-services](https://stackoverflow.com/questions/tagged/amazon-web-services))
       - amazon-web-services: 159,038 questions
       - google-cloud-platform: 50,395 questions
- AWS는 이미 익숙하게 많이 사용해왔고 러닝커브 적음
    - MVP 속도
       - AWS는 이미 익숙해 러닝커브가 낮고, 초기 구성(계정/IAM/VPC/배포)을 빠르게 잡아 개발–배포 사이클을 단축
    - 단계 확장성
       - 이후 캐시·메시징·모니터링·보안·오토스케일링 등 구성 요소가 늘어나도, AWS 관리형 서비스를 동일한 운영 체계(IAM/VPC/모니터링) 안에서 단계적으로 확장할 수 있어 운영 복잡도와 전환 비용이 줄어듬


<details>
<summary>출처</summary>
<div markdown="1">
<img width="676" height="98" alt="aws" src="https://github.com/user-attachments/assets/bb43ef30-4232-407a-9b06-26fdc39314e3" />
<img width="1088" height="458" alt="gcp" src="https://github.com/user-attachments/assets/78510ae6-67ae-471e-ab1a-2ac9ae0fa166" />
<img width="1309" height="177" alt="azure" src="https://github.com/user-attachments/assets/b712a390-77d6-405e-8d7c-554ea17a2daa" />
<img width="953" height="176" alt="oracle" src="https://github.com/user-attachments/assets/5f4700a4-9cc9-4fa1-b284-cd83f1f62a2d" />
<img width="1039" height="112" alt="scaleway" src="https://github.com/user-attachments/assets/39cf8dc4-9660-4cee-9f1e-3281bea7a188" />
</div>
</details>

### Nginx 선택 이유
#### 현재 기준 필요한 기능
- 정적 파일 서빙
    - next.js 정적 리소스 제공
    - 이미지, js, css등 정적 파일에 대한 캐시 필요
- 리버스 프록시
    - 단일 도메인에서 `/api` 등 경로 기반으로 spring, fastAPI로 라우팅
- SPA 라우팅 지원
    - 새로고침 또는 직접 URL을 사용하여 진입할 때 정상 라우팅되도록 `try_files` 기반 fallback 처리 필요
- 운영 단순성
    - 하나의 설정 파일로 라우팅, 정적 파일 서빙, 캐시 등 일관된 관리
    - 장애 대응 시 원인 범위를 빠르게 좁힐 수 있는 구성
- 리소스 효율성
    - mvp 단계에서 단일 인스턴스에 FE, BE, AI, DB가 모두 올라가 프록시 및 정적 서버 계층이 메모리를 과하게 점유하지 않아야 함

#### 웹서버 비교
포인트 | Nginx | Apache httpd | Caddy | H2O | IIS
-- | -- | -- | -- | -- | --
연결/메모리 효율 | 강점(이벤트 기반) | MPM 따라 편차 | GO(고루틴) | 고성능/저자원 지향 | 강점(리소스 바닥이 높은편-IIS + CLR..)
SPA 정적 서빙 | try_files로 가능 | URL Rewrite/RewriteRule로 가능(상대적으로 번거로움) | try_files로 가능(간단) | 정적 서빙/리버스 프록시 가능(템플릿/사례는 적은 편) | 가능(URL Rewrite + web.config)
캐시 | 템플릿 많음 | mode_expires, mod_headers | header 지시자로 가능 | expires 등으로 가능(immutable 템플릿은 드묾) | staticContent(clientCache) 등
설정 통제 | location으로 깔끔 | 가능(모듈/구성 복잡) | 가능(간단) | 가능(설정 체계는 다름), 고급 HTTP/2 튜닝 지향 | 가능하지만 GUI(IIS Manager) 병행 운영이 흔해 팀에 따라 설정이 분산돼 보일 수 있음

#### 우리 서버에서 nginx가 다른 웹서버(Apache, caddy, H2O, IIS)에 비해 가지는 장점
- **동시 연결 증가에 강한 구조**
    - nginx는 이벤트 기반 아키텍처로 연결 수가 증가해도 스레드와 프로세스가 선형으로 늘지 않음
    - 동시 요청이 늘어나는 상황에서도 비교적 적은 오버헤드로 처리가 가능해 메모리를 Spring, DB, AI에 더 배분해야하는 MVP 단계에서 유리
- **`location` 중심 설정으로 라우팅, 정적, 캐시 한 곳에서 통제 가능**
    - `location` 블록으로 `/`(정적, SPA)와 `/api`(BE), `/ai`(AI) 같은 라우팅을 단일 설정 파일에서 명확히 관리 가능
    - `proxy_cache`, `limit_req` 등도 같은 흐름으로 확장 가능해 운영 요구가 늘어날 때 설정 복잡도를 상대적으로 낮게 유지 가능
- **SPA 라우팅 단순**
    - SPA는 새로고침, 직접 URL 접근 시 404 나기 쉬운데 Nginx는 `try_files` 패턴으로 fallback 처리를 표준적으로 구성 가능해 프론트 라우팅 요구사항 충족
- **레퍼런스, 운영 사례 많아 리스크 낮음**
    - Nginx는 실서비스에서 많이 사용해 트러블슈팅, 설정 패턴 등 참고 자료 풍부
    - MVP 단계에서 검증된 선택지를 택해 도입, 운영 리스크 줄임
- **팀원들의 경험 기반으로 도입, 운영 리스크 낮음**
    - 이미 Nginx 설정과 기본적인 운영 흐름을 경험해 초기 도입과 운영 표준화에 드는 학습 비용 낮음
    - 익숙한 도구 선택해 구현 속도와 운영 안정성 동시 확보 가능


<h2> 1.2 목표 트래픽 </h2>
<h3> 산정 방식</h3>
1. 예상 사용자 규모를 가정
<br>
2. 시간대 특성(점심/저녁 피크)을 반영
<br>
3. 최대 동시 처리 피크 RPS 계산
<h3> 초기 유입 가능한 사용자 규모 </h3>
- MVP의 목표 타겟은 현 카카오테크 부트캠프 수강생으로 대략 150명이 주요 타겟층<br>
- 초기 유입 풀은 교육 참여자 150명을 기준으로 설정

### 월간 활성(MAU) 가정
서비스 특성 상 MVP 초기에는 우선 가입만 해도 최소 1회 이상 사용할 확률 높음
- 대상 풀: 150명
- 가입/최소 1회 사용까지 도달 비율: 70~90%
- 초기 MAU: 100~130명

이유: 
호기심 + 실제 필요 사용으로 MVP 초기에는 참여율이 비교적 높음

---
### MAU → DAU 계산
- 밥, 회식이 필요한 날에 몰아서 쓰는 이벤트성 사용에 가까움
- 따라서 DAU/MAU는 높지 않지만, 특정 요일/시간대에 집중
- DAU/MAU 비율 가정: 25~45%
- DAU 추정:
    - 최소: MAU 100명 × 25% ≈ 25명
    - 최대: MAU 130명 × 45% ≈ 60명
- MVP 목표 DAU 범위: 25~60명

---

### 최대 동시 접속자 가정
- 점심 추천 피크: 11:30~13:30
- 회식 추천 피크: 17:30~20:30
- 특정 날짜: 금요일

### 스파이크 측정
특정 날짜, 시간대와 같이 하루 트래픽의 상당 부분이 짧은 피크 시간대에 집중
금요일 저녁과 같이 다수 혹은 다수의 팀이 회식을 진행하게 될 경우 예상 DAU의 상당 부분이 동시 접속 가능
- 스파이크 동접: 최대 DAU의 (80% ~ 100%) = 50~60명
---

### 피크 요청량(RPS) 계산
### 요청 패턴
사용자가 피크 때 하는 행동:
- 회식 참석 여부 투표 1회
- 팀 단위 추천 요청 1회
- 결과 확인 추천 음식점 만족 여부 투표 1회
- 마음에 안 들면 재추천 1~2회
- 예약 확정 1회
- 리뷰 작성 1회

---
- 사용자 1명이 피크 구간에서 1분 동안 평균 4~5회 요청
- 팀 단위 요청이 평균 1분당 2~3회
    → 초당 요청률: `6~8 / 60 = 0.100~0.133 RPS`
    
### 피크 RPS 계산식
`PeakRPS = 동접 × (사용자당 초당 요청률)`
- 스파이크 (동접 50 ~ 60명)
    - `50 × 0.100 ~ 60 × 0.133`
    - `5 ~ 8 RPS`
---
### 요약

- 초기 사용자 풀: 150명
- MVP 예상 MAU: 100~130명
- MVP 예상 DAU: 25~60명
- 스파이크 동접: 50~60명
- 피크 RPS(대비): 5~8 RPS

# 부하 테스트 기반 메모리 추정

> 목적: MVP 규모에서 인스턴스 메모리 계획을 위한 요청 처리 중 메모리 증가량(RSS)을 대략적으로 추정  
> 본 실험은 **실제 서비스가 아닌 개인 프로젝트(커뮤니티 사이트)** 코드로 수행한 **참고용** 측정이며, 실제 서비스에서 수치는 변동 가능

---

## RSS 측정 결과

<img width="818" height="58" alt="image" src="https://github.com/user-attachments/assets/0d2f26e1-37b3-4b9e-9607-c00747c6ddad" />

<img width="814" height="62" alt="image" src="https://github.com/user-attachments/assets/55cb1493-510d-417a-a936-075a5b3fd7fc" />


- **부하 전 RSS**: `333,388 KB`
- **부하 후 RSS**: `337,764 KB`

### RSS 증가량

- 증가량: `4,376 KB` = **4.27 MB** (약 4.3MB)

> RSS는 OS 관점의 실제 프로세스 점유 메모리 지표로, GC, 캐시 등의 영향 포함 가능

---

## k6 실행 결과 요약

- 테스트: `signup.js`
  <details>
  <sumamry>signup.js</summary>
  <div markdown="1">

    ```jsx
    import http from "k6/http";
    import { check, sleep } from "k6";
    
    export const options = {
      stages: [
        { duration: "10s", target: 5 },
        { duration: "20s", target: 20 },
        { duration: "10s", target: 0 },
      ],
      thresholds: {
        http_req_failed: ["rate<0.01"],
        http_req_duration: ["p(95)<1000"],
      },
    };
    
    const BASE_URL = "http://15.165.5.131:8080";                 
    const SIGNUP_PATH = "/users";
    
    function uniqueEmail() {
      return `k6_${__VU}_${__ITER}_${Date.now()}@test.com`;
    }
    
    function uniqueNickname() {
      // nickname 최대 10자 제한
      const vu = String(__VU).padStart(2, "0");      
      const it = String(__ITER % 10000).padStart(4, "0"); 
      return `u${vu}i${it}`; // 총 1+2+1+4 = 8자
    }
    
    export default function () {
      const url = `${BASE_URL}${SIGNUP_PATH}`;
    
      const payload = JSON.stringify({
        email: uniqueEmail(),
        password: "Test1234!@",
        nickname: uniqueNickname(),
      });
    
      const params = {
        headers: { "Content-Type": "application/json" },
        timeout: "10s",
      };
    
      const res = http.post(url, payload, params);
    
      check(res, {
        "signup status is 200/201": (r) => r.status === 200 || r.status === 201,
      });
    
      sleep(0.2);
    }
    ```
  </div>
  </details>

- 실행 결과:
  ```bash
  █ THRESHOLDS 

    http_req_duration
    ✓ 'p(95)<1000' p(95)=915.77ms

    http_req_failed
    ✓ 'rate<0.01' rate=0.00%


  █ TOTAL RESULTS 

    checks_total.......: 568     14.109108/s
    checks_succeeded...: 100.00% 568 out of 568
    checks_failed......: 0.00%   0 out of 568

    ✓ signup status is 200/201

    HTTP
    http_req_duration..............: avg=461.95ms min=112.62ms med=442.03ms max=1.19s p(90)=856.56ms p(95)=915.77ms
      { expected_response:true }...: avg=461.95ms min=112.62ms med=442.03ms max=1.19s p(90)=856.56ms p(95)=915.77ms
    http_req_failed................: 0.00%  0 out of 568
    http_reqs......................: 568    14.109108/s

    EXECUTION
    iteration_duration.............: avg=663.66ms min=313.75ms med=643.36ms max=1.39s p(90)=1.05s    p(95)=1.11s   
    iterations.....................: 568    14.109108/s
    vus............................: 1      min=1        max=20
    vus_max........................: 20     min=20       max=20

    NETWORK
    data_received..................: 201 kB 5.0 kB/s
    data_sent......................: 124 kB 3.1 kB/s




  running (0m40.3s), 00/20 VUs, 568 complete and 0 interrupted iterations
  default ✓ [======================================] 00/20 VUs  40
  ```
- 최대 VU: `20`
- 실행: 약 `40s`
- 총 요청: `568`
- 평균 RPS: **14.109 req/s**
- 평균 응답시간: **461.95 ms**
- p95 응답시간: **915.77 ms**
- 실패율: **0%**

---

## 동시 처리 중인 요청 수

Little’s Law 기반으로 평균 동시 처리 요청 수  추정

- RPS: `14.109`
- 평균 응답시간: `461.95ms` = `0.46195s`

**동시 처리 요청 수 = RPS × avg latency**

- `14.109 × 0.46195 = 6.52`

→ 평균적으로 **약 6.5개 요청이 동시에 처리 중**

---

## 요청당 일시 메모리

부하로 인해 증가한 RSS가 동시 처리 중인 요청들에 의해 발생했다고 가정하면

- 총 RSS 증가량: `4.27MB`
- 동시 처리 요청 수: `6.52`

**요청 1개 처리 중 일시 메모리 = RSS / 동시요청수**

- `4.27 / 6.52 = 0.65MB`

**→ 요청 1개 처리 동안 최소 수준의 추가 점유 메모리 = 0.65MB**

> 이 값은 순간 관측된 RSS 변화 기반이며, JVM 힙, GC 타이밍, 캐시 등에 따라 변동 가능

---

## 1GB 기준 최대 동시요청

- 1GB = `1024MB`
- 요청당 메모리 = `0.65MB`

**메모리만 고려**한 **최대 동시요청 = 1024 / 0.65 = 약 1575**

이를 응답시간으로 RPS로 환산하면

- avg(0.462s) 기준: `1575 / 0.462 = 약 3400 RPS`
- p95(0.916s) 기준: `1575 / 0.916 = 약 1700 RPS`

> 단, 이는 메모리만 고려한 이론치이며 실제 병목은 DB, CPU, 락, IO 등에서 먼저 발생할 가능성 높음

---

# 구성요소별 요청당 메모리 러프 산정

> 아래는 실제 서비스 설계(추천 api, SSR 등)를 가정한 러프 추정치이며, 실제 구현, 데이터 크기, 프레임워크 설정에 따라 변동

---

## FastAPI (추천 결과 JSON 응답) 메모리 추정

### 음식점 1개 필드 크기(문자열 가정)

- 이름: 10/~20자 → 20B/~40B
- 주소: 20/~40자 → 40B/~80B
- 메뉴: 20/~80자 → 40B/~160B
- 이미지 URL: 80/~250자 → 80B/~250B
- 위도, 경도: 각 10/~12자 → 10B/~12B

→ 합계: **200B ~ 554B**

JSON 형식에 필요한 키 이름, 따옴표, 중괄호 등 오버헤드 포함 시

→ **0.25KB ~ 0.6KB (음식점 1개 당)**

### 15개 리스트 응답

- 응답 JSON 크기: **약 3.8KB ~ 9.0KB**

직렬화, 파싱, 전송버퍼 등 오버 헤드를 고려해 **응답 크기의 10~20배**를 메모리로 잡으면

- **0.05MB ~ 0.2MB**

→ FastAPI 요청당 메모리: **약 0.2MB** (worst case)

---

## Next.js (SSR HTML 응답) 메모리 추정

- 기본 HTML 뼈대: 10~30KB
- 식당 카드 15개 렌더링: 15~45KB
- SSR HTML 크기 가정: **25~75KB**

파싱, 직렬화, 전송버퍼 오버 헤드 고려 (약 10~20배):

- **0.25MB ~ 1.5MB**

→ Next.js 요청당 메모리: **1.5MB** (worst case)

이미지 최적화, 렌더링 비용 등 여유 버퍼:

- `2MB × 5개의 이미지` = **10MB**

---

# 수용 가능 동접(메모리 기준 러프 추정)

## 가정

- 인스턴스: **t4g.large (8GiB)**
- 고정 사용 메모리(OS/상주 프로세스 등): **약 4GiB**
  - 메모리 계산

    | 구성요소 | 메모리 |
    | --- | --- |
    | OS + 필수 데이터 | 1.4 GiB |
    | Frontend | 0.55 GiB |
    | Backend | 1~1.5 GiB |
    | AI | 0.01 GiB |
    | DB | 0.5 GiB |
    | 합계 | 최대 3.96GiB (고정메모리) |

- 여유/버퍼 확보: **약 1GiB**
- 실제 트래픽 처리에 사용 가능한 메모리: `8 - 5 = 3GiB`
  - 3GiB = `3072MB`

## 요청 1회 메모리 가정

- Spring: **2~5MB**
  - (참고 실험 0.65MB + 가정 여유 크기)
- Next.js: **0.25MB ~ 1.5MB + 가정 여유 크기**
- FastAPI: **0.2MB**

→ 전체 플로우 1회 수행 시 **약 20MB**

## 동시 처리 수(메모리만 고려)

- `3072MB / 20MB = 153`

→ **동시 처리 가능 요청 수 ≈ 153개 (메모리 기준 이론)**

## 동시 접속자 수

- 사용자가 **10초당 1번 클릭**:
  - 10초/1번 = 0.1
  - 동접 = `153 / 0.1 = 1530명`
- 사용자가 **7.5초당 1번 클릭**:
  - 7.5초/1번 = 0.133
  - 동접 = `153 / 0.133 = 1150명`

→ **메모리만 보면 이론상 1,150명이상 동접 가능**

---

## 현실적인 안정 범위

- 위 수치는 **메모리만**으로 계산한 이론치
- 실제 서비스에서는 병목이 보통 다음에서 발생
  - DB 커넥션 풀, 락, 쿼리 지연
  - CPU 사용률 증가(SSR, 직렬화, 암호화 등)
  - IO/네트워크, 스레드 포화
- 따라서 **50 ~ 70% 수준**으로 계산

→ 안정 수용 범위(러프): **약 500 ~ 700 동접수** 정도로 추정

---

## MVP 트래픽과의 비교

우리 MVP 예상:

- 초기 사용자 풀: 150명
- MAU: 100~130명
- DAU: 25~60명
- 스파이크 동접: 50~60명
- 피크 RPS: 5~8 RPS

→ 메모리 관점에서는 t4g.large(8GiB) 기준 **충분히 여유가 있는 편**으로 추정

(단, 실제 안정성 판단은 CPU, DB 병목 및 실제 워크로드 기반 재측정 필요)

---

## 한계 및 다음 단계

- 본 측정은 과거 개인 프로젝트 기반이므로 **실제 서비스와 완전 동일하지 않음**
- signup 시나리오는 데이터 누적에 따른 왜곡 가능성이 있어,
  - 다음에는 **read-only API(조회)** 중심으로
  - **50 VU 이상**을 걸어 **반복 가능한 측정**으로 보완해 볼 것

<h2>1.3 현행 배포 방식의 한계와 개선 필요성</h2>
<h3>배포 리드타임 및 다운 타임 문제</h3>
<ul>
<li>현행 빅뱅 배포는 프론트엔드, 백엔드, AI 서비스를 한 번에 배포하는 구조로, 전체 배포에 최소 4분이 소요</li>
<li>구성요소 별 배포 예상 시간
<ul>
<li>프론트엔드(Next): 3분</li>
<li>백엔드(Spring): 30초</li>
<li>AI(FastAPI): 15초</li>
<li>전체 빌드 + 배포: 약 4분</li>
<li>git pull 과정 + 헬스 체크 최대(1분) + 추후 서비스 규모가 커질 경우 빌드 + 배포 시간 증가 가능</li>
</ul>
</li>
<li>배포 과정에서 서비스 전환이 수동으로 이뤄져 최소 약 4분 동안 전체 서비스 접근이 불가능한 다운타임이 발생</li>
<li>이로 인해 배포를 자주 수행하기 어렵고, 기능 개선, 버그 수정의 피드백 사이클이 길어져 전체 개발 효율이 저하</li>
</ul>
<h3>품질·안정성 리스크</h3>
<ul>
<li>수작업 기반 배포는 절차가 길고 단계가 많아 인적 오류 가능성 존재
<ul>
<li>명령어 입력 실수, 배포 순서 착오, 서버 환경 반영 누락 등 발생 가능</li>
</ul>
</li>
<li>현재 구조에서는 배포 순서 의존성(예: BE API 변경 → FE 반영)이 존재
<ul>
<li>그러나 이를 자동으로 검증하거나 강제하는 메커니즘이 없어 팀 내 수동 조율에 의존</li>
</ul>
</li>
<li>테스트 자동화/QA 자동화 부족
<ul>
<li>기능 검증이 수동 확인에 기대고 있으며, 이로 인해 배포 후 결함이 발견될 위험 증가</li>
</ul>
</li>
<li>즉각적인 장애 대응력 부족
<ul>
<li>장애가 발생했을 때도 빠른 재배포나 롤백이 어렵고 대응 시간이 길어져, 실서비스 영향 범위 증가</li>
</ul>
</li>
</ul>
<br>
<h3>실행 환경 표준화 부족(버전·설정·보안)</h3>
<ul>
<li>로컬과 운영 환경 간 차이도 빅뱅 배포의 주요 리스크</li>
<li>Java/Node/Python 버전 및 런타임 설정 차이
<ul>
<li>이로 인해 로컬에서 정상 동작하던 코드가 운영에서 예기치 않게 실패 가능</li>
</ul>
</li>
<li>설정 파일(.env, config 등)을 수작업으로 복사, 반영하는 과정에서 누락/오타가 발생할 가능성 존재
<ul>
<li>이는 장애 원인 파악을 어렵게 만들며 배포 안정성 하락</li>
</ul>
</li>
<li>민감 정보(키/토큰 등) 관리 체계 불명확
<ul>
<li>이럴 경우 보안 및 감사 관점에서도 취약</li>
</ul>
</li>
</ul>
<br>
<h2>1.4 결론 및 발전 방향</h2>
<p>Big Bang 방식의 수작업 배포는 초기 리소스 제약과 짧은 개발 일정으로 빠른 배포 가능</p>
<ul>
<li>단기(운영 안정화 기반 마련)
<ul>
<li>배포 스크립트 정비 및 표준화(반복 작업 최소화)</li>
<li>배포 체크리스트 도입(순서/필수 검증 항목 고정)</li>
<li>환경 설정 자동화 및 설정 관리 체계화(.env/Config 반영 방식 통일)</li>
<li>Git 기반 CI(빌드·테스트 자동 실행) 및 최소 수준의 CD 도입</li>
</ul>
</li>
<li>중기(배포 체계화 및 검증 강화)
<ul>
<li>Docker 기반 실행 환경 표준화(로컬-운영 불일치 축소)</li>
<li>Staging 환경 분리 및 배포 전 검증 흐름 확보</li>
<li>배포/장애 알림(SNS·Discord 등) 연동으로 운영 가시성 강화</li>
</ul>
</li>
<li>장기(무중단·확장 기반 완성)
<ul>
<li>EKS 기반 무중단 배포(Blue/Green 등) 적용</li>
<li>HPA 기반 오토스케일링 도입 및 트래픽 대응력 강화</li>
<li>서비스 분리 확장(MSA 전환을 위한 경계 정의 및 운영 체계 준비)</li>
</ul>
</li>
</ul>
<br>
<h1>2. 배포 프로세스 설계</h1>
<h2>2.1 서비스 개요</h2>

항목 | 내용
-- | --
배포 대상 | 전체 서비스 (프론트엔드 + 백엔드 + AI 서버)
아키텍처 구성 | AWS 기반 운영 FE + BE + AI + DB(MySQL, MongoDB, Redis)
서비스 구성 | - BE: Spring Boot <br> - AI: FastAPI |  
배포 방식 | 개발자가 로컬 서버에서 build -> build file을 sftp로 EC2에 전송 → ssh로 접속하여 deploy_*_remote.sh 실행
담당자 | 클라우드 팀 (2명)
평균 소요 시간 | 전체 20분
예상 다운타임 | 전체 최소 4분

<br>
<h2>2.2 예상 비용</h2>

구성요소 | 메모리(대략)
-- | --
OS + 필수 데이터 | 1.4 GiB
Frontend | 0.55 GiB
Backend | 1~1.5 GiB
AI | 0.01 GiB
DB | 0.5 GiB
합계 | 3.46GiB ~ 3.96GiB

구성 | 설명 | 월간 비용
-- | -- | --
BE+FE+AI+DB 서버 | t4g.large (2 vCPU / 8GiB) ⇒ 하루 24시간 x 30일 (월 720시간) + gp3 100GB ($9.10 / 월) | $71.524

<br>
<h2>2.3 배포 시점</h2>

항목 | 내용
-- | --
배포 주기 | 주 1회 정기 배포 (월요일) (main 브랜치)
긴급 배포 | 기능 장애, 보안 패치 발생 시 수시 진행
배포 시간대 | 06:00 ~ 06:30
배포 소요 시간 | 약 5분
운영팀 사전 공지 | Discord에 최소 6시간 전 공지
서비스 사전 공지 | 서비스 배너에 최소 6시간 전 공지

<br>
<h2>2.4 역할</h2>

역할 | 담당자 | 주요 업무
-- | -- | --
배포 관리자 | 클라우드 엔지니어 (nyne.goo/jayden.seo) | 배포 실행 및 총괄
서비스 오너 | AI (jerry.kim/hayden.jeong) | 배포 승인 및 공지
검증 담당자 | 풀스택 (soy.kwon/kyle.park) | 기능 확인 및 검증

<br>
<h1>3. 구성도 및 명세 작성</h1>
<h2>3.1 도구 및 환경</h2>
<p>실행파일 전송 (로컬 스크립트) → 배포 (서버 스크립트) 방식</p>
<hr>

도구/기술 | 용도
-- | --
sftp | 실행파일 전송
Shell Script | 배포 자동화
PM2 | 통합 앱 실행
Uvicorn | FastAPI 서버 실행

<h3>SFTP vs SCP vs rsync</h3>

항목 | SFTP | SCP | rsync(SSH) | 왜 그런가
-- | -- | -- | -- | --
서버 추가 설치 필요 없음 | 5 | 5 | 3 | SFTP/SCP는 SSH만 있으면 가능. rsync는 서버에 rsync 설치가 필요한 경우 많음
배포 스크립트로 고정된 배포 | 5 | 4 | 3 | SFTP는 here-doc로 업로드 절차를 블록으로 고정하기 쉬움. rsync는 옵션/패턴 결정 필요
옵션 설계 부담(결정해야 할 것의 수) | 5 | 5 | 2 | rsync는 --delete, --exclude, 권한/심링크 등 선택지가 많아서 초기엔 부담
실수/사고 리스크(초기 단계) | 4 | 4 | 2 | rsync는 --delete 같은 옵션을 잘못 쓰면 삭제 사고 위험. SFTP/SCP는 복사라서 사고 범위가 비교적 좁음
팀원이 읽었을 때 직관성 | 5 | 4 | 3 | SFTP는 put 중심이라 직관적. rsync는 옵션을 이해해야 함
총점(25점 만점) | 24 | 22 | 13 | -


<p>→ 빠른 배포를 위해 가장 간단하게 업로드 자동화를 만들 수 있는 SFTP 선택</p>

<br>
<h2>3.2 구성도</h2>
<img width="1700" height="450" alt="image" src="https://github.com/user-attachments/assets/dff78a1c-c4af-4eb4-a0fa-aee30a4d2ccb" />


<br>
<h3>단계별 담당자</h3>

단계 | 작업 내용 | 담당자 | 사용 도구 | 예상 최소 소요 시간
-- | -- | -- | -- | --
1 | Spring Boot .jar 빌드 | nyne.goo | IntelliJ, Gradle (./gradlew clean build) | 약 30초
2 | React 정적 파일 빌드 (dist/) | nyne.goo | VSCode, Node/npm (npm ci && npm run build) | 약 20초
3 | Fast API .py 파일 준비 | jayden.seo | Git + requirements 설치 | 약 20초
4 | .jar, dist/ 파일을 서버에 업로드 | nyne.goo | SFTP | 약 1분
5 | .py 파일을 서버에 업로드 | jayden.seo | SFTP | 약 20초
6 | SSH 접속 및 기존 프로세스 종료 | nyne.goo, jayden.seo | SSH, pm2, systemd (필요 시 kill) | 약 20초
7 | Spring, React, FastAPI 새 버전 실행 | nyne.goo, jayden.seo | java -jar, uvicorn app.main:app, systemctl reload | 약 20초
8 | 브라우저를 통해 정상 작동 확인 (UI & API) | nyne.goo, jayden.seo | Chrome, Postman 등 | 약 2~3분
9 | 로그 모니터링 및 에러 확인 | nyne.goo, jayden.seo | pm2 logs, journalctl | 필요 시 진행

<br>
<h2>3.3 배포 절차</h2>
<h3>초기 설정</h3>

<details>
<summary>setup.sh (BE + FE + AI + DB)</summary>
<div markdown="1">

   ```bash
   #!/usr/bin/env bash

   # 에러 발생 or 오타 or | 앞쪽 명령어 실패 시 즉시 종료
   set -euo pipefail

   # 설정 값
   APP_HOME="/home/ubuntu/app"
   BE_DIR="$APP_HOME/backend"
   FE_DIR="$APP_HOME/frontend"
   AI_DIR="$APP_HOME/ai"
   SCRIPTS_DIR="$APP_HOME/scripts"

   MYSQL_DB="appdb"
   MYSQL_USER="appuser"

   echo "1. 기본 패키지 설치"
   sudo apt update
   sudo apt install -y \
     nginx git curl unzip \
     python3 python3-venv python3-pip \
     openjdk-17-jdk \
     ca-certificates gnupg lsb-release

   echo "2. Node.js LTS 설치 + PM2"
   curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
   sudo apt install -y nodejs
   sudo npm install -g pm2

   echo "3. 앱 디렉토리 생성"
   mkdir -p "$BE_DIR" "$FE_DIR" "$AI_DIR" "$SCRIPTS_DIR"

   echo "4. Python venv + FastAPI 설치"
   python3 -m venv "$AI_DIR/venv"
   "$AI_DIR/venv/bin/pip" install -U pip
   "$AI_DIR/venv/bin/pip" install "fastapi" "uvicorn[standard]"

   echo "5. Redis 설치/활성화"
   sudo apt install -y redis-server
   sudo systemctl enable redis-server
   sudo systemctl restart redis-server

   echo "6. MySQL 설치/활성화"
   sudo apt install -y mysql-server
   sudo systemctl enable mysql
   sudo systemctl restart mysql

   echo "7. MongoDB 설치/활성화"
   if ! command -v mongod >/dev/null 2>&1; then
     curl -fsSL https://pgp.mongodb.com/server-7.0.asc | \
       sudo gpg -o /usr/share/keyrings/mongodb-server-7.0.gpg --dearmor

     echo "deb [ signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] \
   https://repo.mongodb.org/apt/ubuntu $(lsb_release -cs)/mongodb-org/7.0 multiverse" | \
       sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list >/dev/null

     sudo apt update
     sudo apt install -y mongodb-org
   fi

   sudo systemctl enable mongod
   sudo systemctl restart mongod

   echo "8. Nginx 활성화"
   sudo systemctl enable nginx
   sudo systemctl restart nginx

   echo "9. PM2 재부팅 자동실행 설정"
   sudo env PATH=$PATH:/usr/bin pm2 startup systemd -u ubuntu --hp /home/ubuntu

   echo ""
   echo "== 완료 =="
   ```

</div>
</details>

    
<br>
<h3>배포 사전 체크리스트</h3>

- [ ]  인스턴스 별 초기 설정 수행
- [ ]  환경 변수 설정 확인 (`.env` 및 config 설정)
- [ ]  SSH Key 및 FTP 계정 확인
- [ ]  배포 대상 서버 SSH 접근 확인
- [ ]  로컬 배포 스크립트에 실행 권한 부여: `chmod +x deploy_*.sh`
- [ ]  배포 일정 Discord 공지

<br>
<h3>로컬 배포</h3>

X = fe, be, ai

```bash
./deploy_X_local.sh
```
<br>
<h3>서버 배포</h3>

```bash
ssh -i key.pem deploy@<X_IP>
cd /home/ubuntu
./deploy_X_remote.sh
```
<br>
<h3>전체 배포 체크리스트</h3>

- [ ]  프론트엔드 FTP 업로드 완료 - `deploy_fe_local.sh` 실행 여부
- [ ]  프론트엔드 서버 배포 완료 - `deploy_fe_remote.sh` 실행 후 헬스체크 통과
- [ ]  백엔드 FTP 업로드 완료 - `deploy_be_local.sh` 실행 여부
- [ ]  백엔드 서버 배포 완료 - `deploy_be_remote.sh` 실행 후 헬스체크 통과
- [ ]  AI 서버 FTP 업로드 완료 - `deploy_ai_local.sh` 실행 여부
- [ ]  AI 서버 배포 완료 - `deploy_ai_remote.sh` 실행 후 헬스체크 통과
- [ ]  PM2 상태 확인 - `pm2 ls` → 앱 정상 실행 확인
- [ ]  에러 로그 확인 - `pm2 logs [앱명]` 또는 `curl`로 헬스체크
- [ ]  배포 완료 보고 - Discord 공유 (커밋 해시 포함)

<br>
<h3>배포 스크립트</h3>

- 로컬 빌드, 서버로 산출물 전송 `deploy_X_local.sh`
- 서버 실행 `deploy_X_remote.sh`

FE(next.js)
<details>
<summary>FE (local)</summary>

```bash
# === [로컬 PC] deploy_fe_local.sh ===
#!/bin/bash

set -e

# 설정
SSH_HOST=13.124.107.88          # 예: 34.xxx.xxx.xxx
SSH_USER=ubuntu
SSH_PORT="22"
SSH_KEY="$(cd "$(dirname "$0")" && pwd)/kakao-community-keypair.pem"
REMOTE_DIR="/home/ubuntu/frontend_temp"

# 1. 로컬 빌드 (선택)
echo "Next.js 빌드 시작..."
npm ci
npm run build

# (선택) 용량 줄이기: prod에 거의 불필요한 캐시 제거
rm -rf .next/cache || true

# 2. 전송 폴더 구성
echo "전송 디렉토리 구성 중..."
rm -rf deploy_fe
mkdir deploy_fe
cp -r .next public package.json package-lock.json deploy_fe/

# (있으면 권장) Next 설정 파일도 같이
[ -f "next.config.js" ] && cp next.config.js deploy_fe/ || true
[ -f "next.config.mjs" ] && cp next.config.mjs deploy_fe/ || true

# 3. 원격 업로드 폴더 준비 + 기존 파일 정리
echo "원격 디렉토리 준비/정리..."
chmod 400 "$SSH_KEY"
ssh -i "$SSH_KEY" -p "$SSH_PORT" "${SSH_USER}@${SSH_HOST}" \
  "mkdir -p '$REMOTE_DIR' && rm -rf '$REMOTE_DIR'/*"


# 4. SFTP 업로드
echo "SFTP로 업로드 중..."
sftp -i "$SSH_KEY" -P "$SSH_PORT" "${SSH_USER}@${SSH_HOST}" <<EOF
put -r deploy_fe/* $REMOTE_DIR/
put -r deploy_fe/.next $REMOTE_DIR/
bye
EOF

echo "업로드 완료. 서버에서 배포 스크립트를 실행하세요."
```

</details>
    
<details>    
<summary>FE (remote)</summary>

```bash
# === [서버] deploy_fe_remote.sh ===
#!/bin/bash

set -e

# ===== 설정 =====
DEPLOY_DIR="/home/ubuntu/frontend"
BACKUP_DIR="/home/ubuntu/frontend_backup"
FTP_TARGET_DIR="/home/ubuntu/frontend_temp"
APP_NAME="next-app"
PORT=3000
MAX_WAIT=60
SLEEP=2

echo "🚀 FE 배포 시작"

# (선택) nvm 쓰는 서버면 npm/node 경로 잡히게
if [ -s "$HOME/.nvm/nvm.sh" ]; then
  . "$HOME/.nvm/nvm.sh"
fi

# 1) 기존 앱 종료
echo "🛑 기존 Next 앱 종료 중..."
pm2 stop "$APP_NAME" || echo "실행 중인 앱 없음"

# 2) 기존 앱 백업(삭제하지 않음)
echo " 기존 앱 백업 중..."
if [ -d "$DEPLOY_DIR" ]; then
	rm -rf "$BACKUP_DIR" 
  mv "$DEPLOY_DIR" "$BACKUP_DIR"
  echo " 백업 완료: $BACKUP_DIR"
else
  echo " 백업 대상 없음, 스킵"
fi

echo "📦 새 버전 적용 중..."
mv "$FTP_TARGET_DIR" "$DEPLOY_DIR"

# 3) 의존성 설치(운영용)
echo "📦 의존성 설치 중..."
cd "$DEPLOY_DIR"

# package-lock.json을 같이 올렸으니 ci 권장 (dev 제외)
if [ -f "package-lock.json" ]; then
  npm ci --omit=dev
else
  npm install --omit=dev
fi

# 4) PM2 재실행
echo "🔁 PM2로 Next 앱 실행..."
pm2 delete "$APP_NAME" || true
# npm start가 next start여야 함 (package.json의 scripts.start 확인)
pm2 start npm --name "$APP_NAME" --cwd "$DEPLOY_DIR" -- start -- -p "$PORT"

# 5) 헬스체크
echo "🩺 FE 헬스체크 대기..."
HEALTH_OK=0
for ((t=0; t<MAX_WAIT; t+=SLEEP)); do
  if curl -sf "http://localhost:${PORT}/" >/dev/null; then
    echo "✅ 헬스체크 성공"
    HEALTH_OK=1
    break
  fi
  echo " ...대기 중 (${t}s)"
  sleep "$SLEEP"
done

# 6) 실패 시 롤백
if [ "$HEALTH_OK" -ne 1 ]; then
  echo "❌ 헬스체크 실패(타임아웃). 롤백합니다."

  cd /home/ubuntu
  rm -rf "$DEPLOY_DIR"
  mv "$BACKUP_DIR" "$DEPLOY_DIR"

  pm2 delete "$APP_NAME" || true
  pm2 start npm --name "$APP_NAME" --cwd "$DEPLOY_DIR" -- start -- -p "$PORT"
  pm2 save
  exit 1
fi

pm2 save

# 7) 성공 시 백업 제거
echo "🧹 배포 성공. 백업 제거"
rm -rf "$BACKUP_DIR"

echo "✅ FE 배포 완료"
```

</details>
        
BE(spring)

<details>
<summary>BE (local)</summary>

```bash
# === [로컬 PC] deploy_be_local.sh ===
#!/bin/bash

set -e

# 설정
SSH_HOST=13.124.107.88          # 예: 34.xxx.xxx.xxx
SSH_USER=ubuntu                 # 예: ubuntu
SSH_PORT="22"
SSH_KEY="$(cd "$(dirname "$0")" && pwd)/kakao-community-keypair.pem"
REMOTE_DIR="/home/ubuntu/backend_temp"

JAR_NAME="app.jar"

# 1. 로컬 빌드
echo " Spring Boot 프로젝트 빌드 중..."
./gradlew clean build -x test

# 2. 전송 폴더 구성
echo " 전송 디렉토리 구성 중..."
rm -rf deploy_be
mkdir deploy_be

# bootJar만 선택(plain 제외)
JAR_PATH=$(ls -t build/libs/*.jar | grep -v -- '-plain\.jar$' | head -n 1)
echo "선택된 JAR: $JAR_PATH"
cp "$JAR_PATH" "deploy_be/$JAR_NAME"

# 3. 원격 업로드 폴더 준비 + 기존 파일 정리
chmod 400 "$SSH_KEY"
ssh -i "$SSH_KEY" -p "$SSH_PORT" "${SSH_USER}@${SSH_HOST}" \
  "mkdir -p '$REMOTE_DIR' && rm -rf '$REMOTE_DIR'/*"

# 4. SFTP 업로드
sftp -i "$SSH_KEY" -P "$SSH_PORT" "${SSH_USER}@${SSH_HOST}" <<EOF
put deploy_be/$JAR_NAME $REMOTE_DIR/
bye
EOF

echo " 업로드 완료. 서버에서 deploy_be_remote.sh를 실행하세요."
```

</details>
        
<details>
<summary>BE (remote)</summary>

```bash
# === [서버] deploy_be_remote.sh ===
#!/bin/bash

set -e

# 설정
DEPLOY_DIR="/home/ubuntu/backend"
BACKUP_DIR="/home/ubuntu/backend_backup"
FTP_TARGET_DIR="/home/ubuntu/backend_temp"
JAR_NAME="app.jar"
APP_NAME="spring-app"

# 기존 앱 종료 
echo " 기존 Spring Boot 앱 종료 중..."
pm2 stop $APP_NAME || echo " 실행 중인 앱 없음"

# 기존 앱 백업(삭제하지 않음)
echo " 기존 앱 백업 중..."
if [ -d "$DEPLOY_DIR" ]; then
	rm -rf "$BACKUP_DIR" 
  mv "$DEPLOY_DIR" "$BACKUP_DIR"
  echo " 백업 완료: $BACKUP_DIR"
else
  echo " 백업 대상 없음, 스킵"
fi

echo " 새 앱 이동 중..."
mv $FTP_TARGET_DIR $DEPLOY_DIR

# 실행 준비 
cd $DEPLOY_DIR
chmod +x $JAR_NAME

# pm2 재실행 
echo " PM2로 Spring Boot 앱 실행..."
pm2 delete "$APP_NAME" || true
pm2 start java --name "$APP_NAME" --cwd "$DEPLOY_DIR" -- -jar "$DEPLOY_DIR/$JAR_NAME"

echo " 백엔드 헬스체크 대기..."
MAX_WAIT=60   # 최대 대기(초)
SLEEP=2

for ((t=0; t<MAX_WAIT; t+=SLEEP)); do
  if curl -sf http://localhost:8080/actuator/health >/dev/null; then # /localhost:8080
    echo " 헬스체크 성공"
    HEALTH_OK=1
    break
  fi
  echo " ...대기 중 (${t}s)"
  sleep $SLEEP
done

if [ "${HEALTH_OK:-0}" -ne 1 ]; then
  echo " 헬스체크 실패(타임아웃). 롤백합니다."
  cd /home/ubuntu
  rm -rf "$DEPLOY_DIR"
  mv "$BACKUP_DIR" "$DEPLOY_DIR"
  pm2 delete "$APP_NAME" || true
  pm2 start java --name "$APP_NAME" --cwd "$DEPLOY_DIR" -- -jar "$DEPLOY_DIR/$JAR_NAME"
  pm2 save
  exit 1
fi

pm2 save

echo " BE 배포 완료"
```

</div>
</details>
        
AI(fastapi)
<details>
<summary>AI (local)</summary>

```bash
# === [로컬 PC] deploy_ai_local.sh ===
# !/bin/bash

set -e

# 설정 
SSH_HOST="server"          # 예: 34.xxx.xxx.xxx
SSH_USER="ubuntu"
SSH_PORT="22"
SSH_KEY="~/.ssh/aws/ai-key.pem    # key 위치
REMOTE_DIR="/home/ubuntu/ai-temp"

# 1. 로컬 파일 준비 
echo " 전송 디렉토리 구성 중..."
rm -rf deploy_ai
mkdir deploy_ai
cp -r app.py deploy_ai/
cp -r deploy_ai_remote.sh deploy_ai/
cp -r ecosystem.ai.config.js deploy_ai/

# 2. 원격 업로드 폴더 준비 + 기존 파일 정리
echo "원격 디렉토리 준비/정리..."
ssh -i "$SSH_KEY" -p "$SSH_PORT" "${SSH_USER}@${SSH_HOST}" \
  "mkdir -p '$REMOTE_DIR' && rm -rf '$REMOTE_DIR'/*"

# 3. SFTP 업로드 
echo "SFTP로 업로드 중..."
sftp -i "$SSH_KEY" -P "$SSH_PORT" "${SSH_USER}@${SSH_HOST}" <<EOF
put -r deploy_ai/* $REMOTE_DIR/
bye
EOF

echo " 업로드 완료. 서버에서 배포 스크립트를 실행하세요."
```

</details>
        
<details>
<summary>AI (remote)</summary>

```bash
# === [서버] deploy_ai_remote.sh ===
# !/bin/bash
set -e

# 설정
DEPLOY_DIR="/home/ubuntu/ai-server"
BACKUP_DIR="/home/ubuntu/ai-backup"
FTP_TARGET_DIR="/home/ubuntu/ai-temp"
APP_NAME="fastapi-app"
ECOSYSTEM="/home/ubuntu/ai-server/ecosystem.ai.config.js"

# 기존 버전 백업 
echo " 이전 버전 백업 중..."
mkdir -p "$BACKUP_DIR"
rm -rf "$BACKUP_DIR"/*
if [ -d "$DEPLOY_DIR" ]; then
  mv "$DEPLOY_DIR"/* "$BACKUP_DIR"
  cd "$DEPLOY_DIR"
  ls
  cd /home/ubuntu
else
  echo "이전 버전 없음"
fi

# 새 파일 반영 
echo " 새 파일 적용 중..."
mv "$FTP_TARGET_DIR"/* "$DEPLOY_DIR"
cd "$DEPLOY_DIR"

# PM2 재실행 (restart 우선, 없으면 start) 
echo " PM2 프로세스 재시작..."
pm2 restart "$APP_NAME" || pm2 start "$ECOSYSTEM" --only "$APP_NAME"

# 헬스체크 
echo " AI 서버 헬스체크 중..."

ok=0
for i in $(seq 1 10); do
  if curl -sf http://localhost:8000/ >/dev/null; then
    ok=1
    break
  fi
  sleep 1
done

if [ "$ok" -ne 1 ]; then
  echo " 헬스체크 실패 → 롤백 중..."
  cd /home/ubuntu
  rm -rf "$DEPLOY_DIR"/*
  mv "$BACKUP_DIR"/* "$DEPLOY_DIR" || true
  pm2 delete "$APP_NAME" || true
  pm2 start "$ECOSYSTEM" --only "$APP_NAME"
  exit 1
fi

pm2 save

# 백업 제거
echo " 성공 → 백업 제거"
rm -rf "$BACKUP_DIR"

echo " AI 서버 배포 완료"
```

</details>
        
<br>
<h3>롤백</h3>

배포 과정에서 기존의 폴더에 있던 파일을 백업 폴더로 이동시킵니다. 

매번 배포하는 과정에서 현재 실행중인 app.jar를 매번 백업 폴더에 저장합니다.

새롭게 배포가 진행되었을 때, 2초 단위로 헬스체크를 진행합니다. 

MAX_WAIT(60초)이 지나도 헬스체크가 성공하지 않는다면 실패 처리하고 롤백을 진행합니다.

헬스체크 실패 시 백업 폴더를 기반으로 재실행합니다.

```bash
# 기존 앱 백업(삭제하지 않음)
echo " 기존 앱 백업 중..."
if [ -d "$DEPLOY_DIR" ]; then
  mv "$DEPLOY_DIR" "$BACKUP_DIR"
  echo " 백업 완료: $BACKUP_DIR"
else
  echo " 백업 대상 없음, 스킵"
fi

#...

#헬스 체크 - BE 예시
for ((t=0; t<MAX_WAIT; t+=SLEEP)); do
  if curl -sf http://localhost:8080/actuator/health >/dev/null; then 
    echo " 헬스체크 성공"
    HEALTH_OK=1
    break
  fi
  echo " ...대기 중 (${t}s)"
  sleep $SLEEP
done

if [ "${HEALTH_OK:-0}" -ne 1 ]; then
  echo " 헬스체크 실패(타임아웃). 롤백합니다."
  cd /home/ubuntu
  rm -rf "$DEPLOY_DIR"
  mv "$BACKUP_DIR" "$DEPLOY_DIR"
  pm2 delete "$APP_NAME" || true
  pm2 start java --name "$APP_NAME" --cwd "$DEPLOY_DIR" -- -jar "$DEPLOY_DIR/$JAR_NAME"
  pm2 save
  exit 1
fi
```

<br>
<h3>추가 자료</h3>

**수작업 배포 vs 자동화 배포**

  | 수작업 배포 | 자동화 배포
-- | -- | --
정의 | 사람이 직접 서버에 접속해 배포 절차 수행 | 파이프라인이 빌드, 테스트, 배포를 자동으로 수행
트리거 | SSH 접속, 명령어 실행, 파일 업로드 등 사람이 시작 | push, merge 또는 버튼 클릭으로 파이프라인 시작
절차 일관성 | 낮음 / 사람마다 순서 및 방법 다름 | 높음 / 항상 동일한 스크립트로 실행됨
속도/예측 가능성 | 개인의 숙련도, 상황에 따라 시간 편차 큼 | 실행 시간이 비교적 일정하고 예측 가능
휴먼 에러 | 높음 / 서버 착각, 누락, 환경변수 실수 등 | 낮음 / 정의된 절차대로 수행하나 파이프라인 설정 오류 존재 가능
테스트/검증 | 선택적이며 수동 확인에 의존 | 테스트, 빌드, 헬스체크 등 자동 검증을 단계로 포함 가능
롤백 | 수동 (버전, 이미지 관리 필요) | 자동
배포 기록 | 수동 | 자동
운영 부담 | 단기에는 낮으나 배포 빈도가 높을 수록 부담 높음 | 초기 구축 부담은 크지만 빈도가 높을수록 운영 부담 낮음
보안/권한 관리 | 서버 SSH 키 / 권한이 사람에게 분산되기 쉬움 | 파이프라인 권한 및 시크릿 관리로 통제 가능
장애 대응 | 실수 시 전체 중단으로 이어지기 쉬움 | 구성에 따라 검증 및 단계화로 위험 감소
적합한 상황 | MVP 초기, 배포 빈도 낮을 때, 빠른 시작이 필요할 때 | 배포 빈도 높을 때, 팀 규모가 클때, 안정성이 중요할 때