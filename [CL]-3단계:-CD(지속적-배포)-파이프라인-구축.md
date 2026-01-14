# 1. CD 설계 배경

## 1.1 CD 도입 배경

현대 소프트웨어 개발 환경에서 지속적 배포(Continuous Deployment)는 빠른 피드백 루프와 안정적인 배포를 위해 필수적

서비스의 빠른 반복 개발과 신뢰할 수 있는 배포 프로세스를 구축하기 위해 GitHub Actions 기반의 CD 파이프라인을 도입

이를 통해 인적 오류를 최소화하고, 배포 과정의 일관성과 추적성을 확보하며, 개발팀의 생산성을 향상을 기대

---

## 1.2 기존 방식의 문제점 (수동 SFTP 배포)

기존의 수동 FTP 배포 방식은 다음과 같은 문제점이 존재

- **인적 오류 위험**: SFTP 클라이언트를 이용한 파일 업로드 중 잘못된 파일 선택이나 누락 발생 가능
- **일관성 부재**: 배포자마다 파일 업로드 순서나 구조가 다를 수 있어 실행 오류 유발 가능
- **추적성 부족**: 어떤 버전의 코드가 올라갔는지 확인이 불가능하고, 누가 언제 배포했는지 명확하지 않음
- **시간 소모**: 소스 수정 후 매번 수동으로 SFTP로 파일 전송 → SSH 접속 → 배포 등의 반복 작업 필요
- **팀원 간 공유 부족**: 배포 상황이나 성공 여부를 직접 팀원과 공유하거나 기록해야 함
- **배포 안정성 부족**: 서버 상태나 서비스 실행 결과를 자동으로 검증할 수 없어, 배포 후 오류가 늦게 발견될 수 있음

## 1.3 CD 도입 비교(before vs after)

**Before (수동 SFTP 배포):**

```text
[수동]
개발자 → 코드 작성 → GitHub 병합
       ↓
SFTP 접속 → 로컬 빌드 결과 수동 업로드 → 서버 설정 수동 변경 → 직접 배포 -> 브라우저로 직접 접속해 실행 확인
```

**After (자동화된 CD 파이프라인):**

```text
[수동]
개발자 → 코드 작성 → GitHub PR → 병합
       ↓
[자동]
CI 테스트 → CD 서버로 코드 자동 배포 → 자동 빌드 및 서비스 재시작 → 헬스체크 → Discord 알림
```

## 1.4 기대 효과

- **오류 감소**: 수동 파일 업로드나 설정 실수 등 인적 오류 가능성 최소화
- **일관성 확보**: 모든 배포가 동일한 스크립트와 자동화 로직에 따라 수행
- **가시성 향상**: 배포 이력, 상태, 실패 여부 등을 팀원들이 실시간 확인 가능
- **배포 시간 단축**: SFTP 접속 및 수동 업로드/설정 작업 제거로 배포 시간 단축 가능
- **개발자 생산성 향상**: 반복적이고 소모적인 배포 작업 제거 → 핵심 개발에 집중 가능
- **배포 안정성 향상**: 배포 후 자동 헬스체크와 오류 탐지로 안정성 보장 가능

## 1.5 결론

CD 파이프라인 도입을 통해 더 빠르고, 더 안정적이며, 더 투명한 배포 프로세스를 구축 가능. 

이는 개발 생산성을 향상시키고, 서비스 안정성을 높이며, 최종적으로 사용자에게 더 나은 가치를 제공하는 기반이 됨.

---

# 2. CD 도구 선택

**선택 도구: GitHub Actions (with SSH)**

**선택 배경 및 논리**

현재 프로젝트는 GitHub 저장소 기반의 CI 파이프라인을 운영 중이며, 동일한 도구 체계 내에서 CD까지 일관되게 구성하는 것이 유지보수 및 운영 측면에서 가장 효율적

GitHub Actions는 CD 자동화를 위한 충분한 유연성과 확장성을 제공하며, 특히 SSH를 통한 단순한 서버 배포 방식과도 쉽게 통합할 수 있어

**초기 서비스에 적합한 CD 플랫폼**으로 판단.

## 2.1 선택 이유 및 근거

| **항목** | **설명** |
| --- | --- |
| **CI-CD 일관성 확보** | 기존 CI 파이프라인(GitHub Actions)과 동일한 도구로 구성하여 학습 비용, 설정 복잡도 최소화 |
| **SSH 기반 배포 연동 용이** | `appleboy/ssh-action`과 같은 공식 액션을 활용하여, GCP/EC2 등 원격 서버에 쉽게 연결 가능 |
| **환경별 자동 분기 처리 지원** | 브랜치 또는 입력값에 따라 production/staging 환경 분기를 간단하게 구현 가능 |
| **자동 + 수동 배포 모두 지원** | `workflow_run`과 `workflow_dispatch` 이벤트로 자동/수동 트리거를 유연하게 운영 가능 |
| **실패 대응 편의성** | 배포 실패 시 Webhook 알림, 헬스체크 실패 처리 등도 손쉽게 설정 가능 |
| **GitHub 생태계 확장성** | AWS/GCP 배포, Docker 이미지 빌드, Discord/Slack 알림 등 풍부한 플러그인 지원 |
| **코드 기반의 배포 파이프라인 관리** | YAML 설정으로 배포 전략을 버전 관리 가능하며, 리뷰 및 협업 흐름에 자연스럽게 통합 |

- CI 설계에서 언급 한 현재 서비스 상황에서의 Github Actions의 장점

### GitHub Actions를 선택한 이유

1. **빠른 구축**: 지금은 고도화보다 **빠르게 CI/CD를 붙여서 돌아가게 하는 것**이 목표
2. **GitHub 기반 개발 흐름과 자연스럽게 연결**: 코드, PR, 리뷰, 이슈 관리가 GitHub 중심이라 **GitHub Actions CI/CD가 가장 직관적**
3. **운영 부담이 낮음**: Jenkins처럼 CI 서버, 플러그인, 에이전트를 직접 운영할 정도로 프로젝트 규모가 크지 않고 팀의 인력과 시간이 제한적
4. **버전 관리가 쉬움**: 워크플로우를 YAML로 관리해서 변경 이력 추적 및 리뷰가 가능

---

## 1) 비교표

| Feature | Jenkins | GitHub Actions | GitLab CI/CD |
| --- | --- | --- | --- |
| Ease of Setup | Moderate to Hard (self-hosted) | Easy (cloud-based) | Easy (cloud-based) |
| Customization | Extensive | Moderate | High |
| Integration | Plugin-based | GitHub-native | GitLab-native |
| Security Features | Plugin-dependent | Basic | Built-in DevSecOps |
| Best Hosting | Self-hosted | Cloud-hosted | Hybrid (cloud or self-hosted) |
| Learning Curve | Steep | Minimal | Moderate |
| Community Support | Large, open-source | Growing | Large, integrated |
| cost | server cost | public: free\nprivate: 2000min/month | public: free\nprivate: 400min/month |

출처: https://dev.to/574n13y/jenkins-vs-github-actions-vs-gitlab-ci-2k35

- Jenkins: 운영, 관리 비용 비쌈
- GitHub Actions: GitHub 중심 프로젝트에 빠르게 붙이기 좋음
- GitLab CI/CD: 파이프라인 기능이 강하고, 자체호스팅/통합 DevSecOps까지 고려하면 장점이 큼

---

# 3. CD 배포 전략

## 3.1 Continuous Deployment(CD) 선택

**Continuous Deployment VS Continuous Delivery**

| 비교 항목 | Continuous Deployment (지속적 배포) | Continuous Delivery (지속적 전달) |
| --- | --- | --- |
| **정의** | 코드 변경 사항이 테스트를 거쳐 운영 환경까지 **자동으로 배포**되는 프로세스 | 코드 변경 사항을 테스트해 배포 가능한 상태까지 준비되며, 실제 운영 환경 배포는 **수동 승인 후 진행**되는 프로세스 |
| **배포 자동화 수준** | 코드 변경 사항이 운영 환경까지 배포하는 것이 완전 자동화 | 운영 환경 배포 직전 단계까지 자동화 (수동 승인 필요) |
| **적용 환경** | 주로 개발 속도와 배포 빈도가 매우 높은 스타트업, 소규모 프로젝트 또는 빠른 피드백이 필요한 서비스 | 중대형 기업, 금융권, 공공 기관 등에서 안정성이 중요한 서비스 |
| **배포 빈도** | 빈번한 배포 (하루에도 수차례 배포 가능) | 빈번하나, 운영 배포 시점은 명확한 승인을 거쳐 제어 |
| **위험 관리 방법** | 자동화된 테스트 및 모니터링으로 문제 감지 시 즉각적인 롤백 및 대응 | 배포 직전 수동 리뷰와 승인을 통해 위험을 사전 방지 |
| **장점** | 빠른 배포 및 신속한 사용자 피드백 확보, 신속한 대응으로 복구 가능 | 높은 자동화 수준 유지 및 관리 제어 가능, 품질 보장, 안정성 증가 |
| **단점** | 충분한 자동화와 모니터링 없이는 운영 환경에서 문제 발생 가능성 증가 | 수동 승인 단계에서 병목 현상 발생 가능, 즉각적인 배포 속도 저하 우려 |

### Continuous Deployment를 선택한 이유

- 소규모 팀에서 수동 승인이 병목이 되기 쉬움
  - 본 프로젝트는 인원이 많지 않고 역할이 겹치는 구조이므로 운영 배포 직전의 수동 승인 단계는 **대기, 커뮤니케이션 비용**을 유발하여 전체 리드타임을 늘릴 가능성 큼
  - CD를 적용하면 PR 머지 이후 배포까지의 흐름이 자동으로 이어져 **병목 제거 가능**
- MVP 단계의 핵심은 속도
  - 현재 단계는 MVP로서 기능을 빠르게 검증하고 개선하는 것이 목표
  - CD는 배포 → 사용자 반응/지표 → 개선 사이클을 짧게 만들어 **가설 검증 속도 높임**
- 잦은 변경은 작게, 자주 배포할수록 리스크가 낮아짐
  - 배포를 미루면 변경량이 커져 장애 발생 시 원인 범위가 넓어짐
- CD를 통해 작은 단위 변경을 자주 배포하면 **원인 추적이 쉬워지고**, 문제 발생 시 **롤백과 핫픽스가 빨라** 운영 리스크를 줄일 수 있음

### 자동 품질 확인으로 안정성을 확보

CD를 적용하되, 운영 배포 전 검증은 수동 승인 대신 아래 자동화로 보완

- **Lint, Format → Test → Build** 순서의 Fail-fast 적용
- 필수 테스트 통과 조건화(테스트 실패 시 배포 불가)
- 배포 후 헬스체크 기반 감지 및 빠른 롤백 절차 마련

---

## In-Place VS 무중단 배포(Blue/Green VS Rolling VS Canary)

| 구분 | In-Place 배포 | Blue/Green 배포 | Rolling 배포 | Canary 배포 |
| --- | --- | --- | --- | --- |
| **기본 개념** | 동일 서버에서 기존 프로세스를 중지 후 신규 버전으로 교체 후 재기동 | 기존 버전(Blue)과 새 버전(Green)을 **분리된 환경**에 배포하고 **트래픽 전환을 통해 한 번에 교체** | 기존 인스턴스를 **하나씩 교체**하여 새 버전을 점진적으로 적용 | **일부 트래픽에만 새 버전을 적용해** 실시간 반응을 기반으로 확산 |
| **트래픽 처리 방식** | 교체 및 재기동 시간 동안 **일시적 트래픽 다운타임 발생 가능** *(서비스 점검 페이지 등으로 UI 표시 )* | 전환 시점에 **전체 트래픽을 한번에 Green으로 이동** | 배포 단위마다 **순차적으로 트래픽 전환** | 트래픽을 **비율 단위로 점진적으로 늘려가며 분산** |
| **리소스 요구** | 추가 리소스 거의 없음(단일 프로세스 교체). **가장 비용 효율적** | Blue, Green 모두 동시에 실행되므로 **자원 2배 필요** | 기존 인프라 내에서 진행 가능. 필요 시 일시적 리소스 증가 가능 | 새 버전 인스턴스 + 트래픽 조절 인프라 → **상황에 따라 유동적 자원 필요** |
| **롤백 방식** | **이전 버전 아티팩트로 재배포 및 재기동**. 즉시 전환보다는 느릴 수 있음 | 트래픽을 다시 Blue로 전환하면 즉시 롤백 가능 (매우 빠름) | 새 버전 교체 중단 후, 기존 버전 인스턴스를 다시 배포 | 트래픽 비율을 줄이고, 기존 버전 트래픽을 다시 늘리는 방식으로 롤백 |
| **배포 속도** | 절차는 단순하지만 **재기동 시간만큼 배포 시간과 중단 시간 발생** | 매우 빠름 (환경만 준비되면 전환은 즉시 가능) | 느림 (순차적으로 교체되기 때문에 전체 완료까지 시간 소요) | 중간 (단계적 조절 속도에 따라 유동적) |
| **안정성 확보** | 전환 전 독립 검증이 제한적. **배포 전 테스트, 헬스체크**, 배포 후 스모크 테스트로 보완 | Green을 독립적으로 사전 테스트할 수 있어 안정성 확보가 용이 | 실시간으로 인스턴스를 교체하기 때문에 **변경 중 문제가 생길 위험 존재** | 실제 사용자로부터 직접 피드백을 받아 안정성 검증 가능 |
| **운영 복잡도** | **가장 단순**(업로드→중지→교체→재기동). 자동화 쉬움 | 중간 (환경 2개 운영 + 트래픽 전환 필요) | 단순 (순차 교체, 자동화 쉬움) | 가장 복잡 (트래픽 비율 조절, 모니터링 및 조건 기반 확산 로직 필요) |
| **적합한 환경** | **MVP/초기 서비스**, 단일 인스턴스, 사용자 수가 적거나 **배포 시간대 조절로 짧은 다운타임 허용 가능한 환경** | 리소스 여유가 있고, 빠르고 반복적인 배포가 필요한 서비스 | 정적인 구조, 리소스 제약이 있는 환경 | 대규모 사용자 기반, 민감한 기능 배포, A/B 테스트 등 |

## 3.2 배포 전략 선택: In-place Deployment (MVP 단계)

### In-place Deployment를 선택한 이유

**MVP 초기 단계에서는 짧은 다운타임 허용 가능**

- MVP 단계는 사용자 수가 많지 않고, 사용자가 집중되는 시간대가 비교적 예측 가능
- 배포를 비사용 시간대에 수행하면 **약 5분 내외의 다운타임은 사용자 경험에 치명적 영향을 주지 않음**
- 이 단계에서 최우선은 완전 무중단보다 **개발-배포-피드백 사이클을 빠르고 단순하게 유지**

---

**단일 인스턴스 환경에서 Blue/Green의 비용·리소스 부담이 큼**

- Blue/Green은 단일 인스턴스에서 애플리케이션을 2개 버전으로 동시에 띄우고 **포트 분리 + Nginx 스위칭** 방식으로 전환 가능
  - 트래픽 전환 자체가 빠름
  - 전환 직전까지 새 버전 헬스체크 가능
- 하지만 단일 서버에서 두 버전을 동시에 돌리는 순간 **CPU/Memory 여유가 필요**
- 완전한 환경 분리가 아니고 운영 복잡도가 증가하므로 **in-place deployment 선택**

---

**낮은 운영 복잡도**

MVP 단계에서는 운영 안정화보다 **구현 속도와 운영 단순성**이 중요

- 배포 절차가 단순하여 자동화가 쉬움
- Nginx 트래픽 스위칭, 포트 2개 운영, 헬스체크 기반 전환 등 Blue/Green 특유의 운영 복잡도를 줄일 수 있음
- 장애 발생 시 원인 범위가 명확하며, 재배포로 복구 빠름

---

**빠른 롤백 체계**

무중단 배포를 완벽히 구현하려면 추가 인프라, 관측, 전환 로직 필요

- 이전 버전 아티팩트 보관 및 즉시 재배포 가능한 구조
- 헬스체크 기반 배포 검증
- 배포 실패 시 즉시 이전 버전으로 되돌리는 롤백 스크립트, 절차

짧은 다운타임 + 빠른 롤백이 비용 대비 효율이 높음

---

### 배포 타이밍

- 배포는 사용자가 적은 시간대에 수행
- 배포 공지로 사용자 혼선 최소화
- 목표 다운타임은 **5분 내외**로 관리

## MVP 이후 단계에서의 전환: Continuous Deployment → Continuous Delivery

- 서비스가 성장하고 개발 인력이 늘어나면 **배포 속도**보다 **release 통제, 변경 관리, 리스크 관리**의 비중이 커짐

### 전환 기준
- 팀 규모 확대로 **배포 승인자와 책임 분리**가 필요해지는 시점
- **release 일정**이 생기는 시점
- 장애 발생 시 **영향이 커져 운영 배포에 대한 변경 관리**가 필요한 시점
- 배포 파이프라인에 **보안 스캔 등 검증 단계가 늘어나는** 시점

### 전환 방식
- **MVP 단계**: PR Merge → CI/CD(Continuous Deployment)로 **리드 타임 최소화**
- **이후 단계**: 운영 배포만 Continuous Delivery로 전환
  - dev는 자동 배포 유지
  - prod는 수동 승인 운영으로 안정성 확보


---

## 우리 서비스에서 Kubernetes 자동 배포(GitOps CD)에 필요한 것

### 멀티 레포 운영
- FE, BE, AI가 독립적으로 빌드 및 배포
- 배포 파이프라인이 레포별로 존재해 **배포 상태, 버전, 동기화를 한 눈에 관리**해야 함

### Kubernetes CronJob 배포/운영 가능성
- AI 추천에 사용할 데이터를 클라우드 쪽에서 주기적으로 정리(집계 및 전처리)하는 **CronJob 리소스**가 추가 논의 중
- GitOps CD는 Deployment 뿐 아니라 **CronJob 같은 K8S 리소스도 Git에 선언한 그대로 배포 및 동기화 대상으로 관리 가능**

### 환경 분리
- dev (빠른 배포 및 검증)
- prod (안정성 중심)
- 환경은 **2개만 사용** (dev/prod)

### 개발 시간 부족
- 쿠버네티스 도입도 처음이기에 시간이 충분하지 않다고 판단
- 온보딩 난이도 낮고 운영 가시성이 좋은 도구 선호

---

## Argo CD vs Flux CD 차이

| 항목 | Argo CD | Flux CD |
| --- | --- | --- |
| 기본 개념 | Git에 있는 desired state와 클러스터 live state를 비교해서 **불일치한 state를 보여주고 자동 또는 수동 Sync** 지원 | GitOps를 여러 컴포넌트로 구성해 **K8s 리소스 중심으로 동기화**하는 스타일 |
| 운영 가시성 | **Web UI가 강점**: 변경 차이, 동기화 상태를 보기 쉬움(초기 온보딩에 유리) | UI는 필수 요소가 아님(운영은 CRD, CLI 중심) |
| 멀티테넌시, 격리 | 가능하지만 보통 앱 단위 관리이며 프로젝트/RBAC(Role-Based Access Control)로 접근 | **멀티테넌시 락다운 가이드(운영 설정)가 구체적**(강하게 통제할 때 장점) |
| 우리 케이스(멀티레포 + dev/prod) | 레포가 늘어날 때도 UI로 상태 파악이 쉬워 운영 체감 빠름 | dev/prod 정도는 충분히 가능. 다만 초기에는 컴포넌트가 더 낯설 수 있음 |
| 무중단/점진 배포 고민 시 | Argo 생태계의 **Argo Rollouts**로 canary/blue-green 등 점진 배포 확장 가능 | Flux 생태계의 **Flagger**로 canary/blue-green 등 점진 배포 확장 가능 |

### 결론: Argo CD 선택
- 멀티레포 구조이며 CronJob 등 배포 리소스가 늘어날 가능성 존재
- 환경은 dev, prod 두 단계로 단순 운영할 계획
- 개발/운영 여력이 제한적이므로 초기 도입 시점에는 **운영 가시성이 좋고 자동/수동 동기화가 쉬운 Argo CD를 우선 도입**
  - Kubernetes 자동 배포 체계를 빠르게 확보

---

## 향후 확장 계획

V2에서는 멀티 인스턴스 구성 + 로드밸런서 적용 이후 Rolling 또는 Blue/Green 또는 Canary 전략으로 단계적 전환 선택 예정

---

# 4. CD 파이프라인
<img width="1222" height="300" alt="image" src="https://github.com/user-attachments/assets/c0a21149-7064-49a6-a15e-2d415084ee07" />


## 4.1 배포 전 단계

배포 전 단계에서는 **신규 버전 산출물 생성 및 기존 버전 보존**을 완료

1. **CI 검증**
   - **Lint, Format → Test → Build** 순서로 Fail-fast 검증
   - 실패 시 다음 단계로 진행

2. **배포용 아티팩트 생성**
   - Spring: 실행 JAR(`.jar`)
   - Next.js(SSR): standalone 기반 패키지(`.next/standalone`, `.next/static`, `public`, `package.json`)
   - FastAPI: 소스 기반 패키지(zip) (`app/`, `requirements.txt`, `scripts/`, `.env.example`)

3. **기존 버전 백업**
   - In-place는 덮어쓰기가 발생할 수 있으므로 배포 직전에 최소 1개 이전 버전 보존
   - 예: `/srv/backups/<timestamp>/`에 현재 운영 파일 복사

---

## 4.2 배포 단계

1. **업로드**
   - 산출물을 dev 서버에 업로드

2. **원격 배포 스크립트 실행**
   - SFTP 업로드 이후, SSH로 배포 스크립트 실행
   - 배포 스크립트(개념)가 수행해야 할 작업
     1. **서비스 점검 페이지 노출**
        - 배포 중 사용자 요청이 실패/타임아웃으로 번지는 것을 막기 위해 Nginx를 **서비스 점검 페이지**로 잠시 전환(또는 503/정적 안내 페이지 응답)
     2. **서비스 중지**
        - Spring / Next SSR / FastAPI 순서로 중지
     3. **파일 교체**
        - dev 서버에 올라온 신규 산출물을 운영 경로로 이동/교체
     4. **서비스 기동**
        - 추후 선정한 순서 또는 병렬로 기동
     5. **기동 로그 및 결과 기록**
        - 배포 성공/실패 판단을 위한 로그 저장

---

## 4.3 검증 단계

### 헬스 체크

- Spring: `GET /health` → **HTTP 200**
- Next SSR: `GET /health`(없으면 간단한 페이지) → **HTTP 200**
- FastAPI: `GET /health` → **HTTP 200**

### 테스트 트래픽 검증

배포 후 짧게 실제 트래픽과 유사한 요청을 넣어 기능을 확인

- 기능: 회원가입/로그인 등 핵심 API가 **정상(200/201)** 응답
- 성능: k6 threshold 기준을 통과하는지
  - 예: `p(95) < 1000ms` (실험한 부하테스트 시나리오)

### 트래픽 전환 단계

검증이 통과하면 Nginx를 정상 라우팅으로 복귀시킨다.

- 서비스 점검 페이지 → 기존 페이지로 전환
  - Nginx가 다시 정상 upstream(Spring/Next/FastAPI)으로 전달
- 배포 완료 공지/로그 기록

---

## 4.4 배포 실패 시 롤백 전략

### 롤백 트리거

아래 중 하나라도 발생하면 배포 실패로 간주하고 롤백을 수행

- 헬스 체크가 200 아님
- 핵심 기능 테스트 실패 (예: signup 실패)
- k6 테스트에서 설정한 threshold 미통과
- 프로세스가 반복 재시작, 즉시 종료 등 비정상 상태

### 롤백 절차

배포 스크립트가 검증 실패를 감지하면 자동 수행

1. 서비스 점검 페이지 유지
2. 서비스 중지
3. 이전 버전 백업본으로 복원
4. 서비스 시작
5. 헬스 체크 재검증(200 확인)
6. 서비스 점검 페이지 → 기존 페이지 노출

---

## 4.5 모니터링 관측

- Nginx: 5xx 증가 여부, upstream 연결 오류 여부
- Spring/Next/FastAPI: 에러 로그 급증 여부
- 응답 지연: k6 테스트 결과(p95 등), 사용자 체감 이슈
- 외부 LLM 호출: FastAPI에서 타임아웃/실패율 변화(로그 기반)

### 알림

- 배포 성공/실패/롤백 결과를 Discord로 공유

# 5. CD workflow YAML
### FE(Next.js)
```yaml
# .github/workflows/frontend-cd-prod.yml

name: Frontend CD 

on:
  workflow_run:
    workflows: ["Frontend CI"]
    types: [completed]
    branches: [main]

env:
  HOST: ${{ secrets.FRONT_PROD_SERVER_HOST }}
  REMOTE_DIR: /opt/frontend
  ARTIFACT_NAME: next-standalone
  ARTIFACT_FILE: next-standalone.tar.gz

jobs:
  deploy:
    runs-on: ubuntu-latest
    if: github.event.workflow_run.conclusion == 'success'

    steps:
      - name: Debug (run ids)
        run: |
          echo "CD run_id=${{ github.run_id }}"
          echo "Triggered CI run_id=${{ github.event.workflow_run.id }}"
          echo "Triggered CI head_sha=${{ github.event.workflow_run.head_sha }}"

      - name: Download Frontend Artifact from CI run
        uses: actions/download-artifact@v4
        with:
          name: ${{ env.ARTIFACT_NAME }}
          path: dist
          run-id: ${{ github.event.workflow_run.id }}
          github-token: ${{ github.token }}

      - name: Upload Artifact to Server (SCP)
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ env.HOST }}
          username: ${{ secrets.SSH_USERNAME }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          source: dist/${{ env.ARTIFACT_FILE }}
          target: ${{ env.REMOTE_DIR }}/incoming/

      - name: Deploy via SSH (run deploy.sh)
        uses: appleboy/ssh-action@master
        with:
          host: ${{ env.HOST }}
          username: ${{ secrets.SSH_USERNAME }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script_stop: true
          script: |
            set -e
            cd ${{ env.REMOTE_DIR }}

            echo "Artifact: ${{ env.REMOTE_DIR }}/incoming/${{ env.ARTIFACT_FILE }}"

            chmod +x deploy.sh
            ./deploy.sh "${{ env.REMOTE_DIR }}/incoming/${{ env.ARTIFACT_FILE }}"

      - name: Send notification
        if: always()
        run: |
          STATUS="${{ job.status }}"
          curl -H "Content-Type: application/json" \
               -X POST \
               -d "{\"username\":\"CD Bot\",\"content\":\"🖥️ Frontend PROD CD: **${STATUS}**\"}" \
               ${{ secrets.DISCORD_WEBHOOK_URL }}
```
### BE(Spring)
```yaml
# .github/workflows/backend-cd-prod.yml

name: Backend CD

on:
  workflow_run:
    workflows: ["Backend CI"]
    types: [completed]
    branches: [main]

env:
  HOST: ${{ secrets.BACK_PROD_SERVER_HOST }}
  REMOTE_DIR: /opt/springboot/production
  INCOMING_DIR: /opt/springboot/production/incoming
  ARTIFACT_NAME: springboot-jar

jobs:
  deploy:
    runs-on: ubuntu-latest
    if: github.event.workflow_run.conclusion == 'success'

    steps:
      - name: Debug (run ids)
        run: |
          echo "CD run_id=${{ github.run_id }}"
          echo "Triggered CI run_id=${{ github.event.workflow_run.id }}"
          echo "Triggered CI head_sha=${{ github.event.workflow_run.head_sha }}"

      - name: Download JAR artifact from triggering CI run
        uses: actions/download-artifact@v4
        with:
          name: ${{ env.ARTIFACT_NAME }}
          path: dist
          run-id: ${{ github.event.workflow_run.id }}
          github-token: ${{ github.token }}
          
      - name: Upload app.jar to Server (SCP)
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ env.HOST }}
          username: ${{ secrets.SSH_USERNAME }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          source: dist/app.jar
          target: ${{ env.INCOMING_DIR }}/

      - name: Deploy via SSH (run deploy.sh)
        uses: appleboy/ssh-action@master
        with:
          host: ${{ env.HOST }}
          username: ${{ secrets.SSH_USERNAME }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script_stop: true
          script: |
            set -e
            cd ${{ env.REMOTE_DIR }}

            echo "JAR path: ${{ env.INCOMING_DIR }}/app.jar"

            chmod +x deploy.sh
            ./deploy.sh "${{ env.INCOMING_DIR }}/app.jar"

      - name: Send notification
        if: always()
        run: |
          STATUS="${{ job.status }}"
          curl -H "Content-Type: application/json" \
               -X POST \
               -d "{\"username\":\"CD Bot\",\"content\":\"🛠️ Backend PROD CD: **${STATUS}**\"}" \
               ${{ secrets.DISCORD_WEBHOOK_URL }}
```
### AI(FastAPI)
```yaml
# .github/workflows/fastapi-cd-prod.yml

name: FastAPI CD

on:
  workflow_run:
    workflows: ["FastAPI"]
    types: [completed]
    branches: [main]

env:
  HOST: ${{ secrets.AI_PROD_SERVER_HOST }}
  REMOTE_DIR: /opt/fastapi/production
  INCOMING_DIR: /opt/fastapi/production/incoming
  ARTIFACT_NAME: fastapi-app
  ARTIFACT_FILE: fastapi-app.tar.gz

jobs:
  deploy:
    runs-on: ubuntu-latest
    if: github.event.workflow_run.conclusion == 'success'

    steps:
      - name: Debug (run ids)
        run: |
          echo "CD run_id=${{ github.run_id }}"
          echo "Triggered CI run_id=${{ github.event.workflow_run.id }}"
          echo "Triggered CI head_sha=${{ github.event.workflow_run.head_sha }}"

      - name: Download FastAPI artifact from triggering CI run
        uses: actions/download-artifact@v4
        with:
          name: ${{ env.ARTIFACT_NAME }}
          path: dist
          run-id: ${{ github.event.workflow_run.id }}
          github-token: ${{ github.token }}

      - name: Upload fastapi-app.tar.gz to Server (SCP)
        uses: appleboy/scp-action@v0.1.7
        with:
          host: ${{ env.HOST }}
          username: ${{ secrets.SSH_USERNAME }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          source: dist/${{ env.ARTIFACT_FILE }}
          target: ${{ env.INCOMING_DIR }}/

      - name: Deploy via SSH (run deploy.sh)
        uses: appleboy/ssh-action@master
        with:
          host: ${{ env.HOST }}
          username: ${{ secrets.SSH_USERNAME }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script_stop: true
          script: |
            set -e
            cd ${{ env.REMOTE_DIR }}

            echo "TAR path: ${{ env.INCOMING_DIR }}/${{ env.ARTIFACT_FILE }}"

            chmod +x deploy.sh
            ./deploy.sh "${{ env.INCOMING_DIR }}/${{ env.ARTIFACT_FILE }}"

      - name: Send notification
        if: always()
        run: |
          STATUS="${{ job.status }}"
          curl -H "Content-Type: application/json" \
               -X POST \
               -d "{\"username\":\"CD Bot\",\"content\":\"🤖 FastAPI PROD CD: **${STATUS}**\"}" \
               ${{ secrets.DISCORD_WEBHOOK_URL }}
```