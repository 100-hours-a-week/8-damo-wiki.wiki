## 1. **CI 설계 배경**

### 1.1 CI 도입 배경

현재 프로젝트는 프론트엔드(Next.js) / 백엔드(Spring Boot) / AI 서버(FastAPI) 로 구성되어 있으며, 각 파트가 분리된 흐름으로 개발, 운영되고 팀원도 역할에 따라 나뉘어 동시에 병렬적으로 개발을 진행하고 있습니다.

이런 구조에서는 변경 사항이 여러 저장소에 빠르게 쌓이기 때문에, 병합 과정에서 다음과 같은 문제가 반복적으로 발생했습니다.

- 기능 병합 시 의존성/버전 충돌
- 변경 영향 범위 파악 부족으로 인한 테스트 누락 또는 빌드 실패
- 로컬 환경(런타임/패키지/설정) 차이로 인해 실행 단계에서 오류 발생

특히 CI 없이 사람이 직접 빌드 및 테스트를 수행하고 확인하는 방식은 다음과 같은 한계가 존재했습니다.

- 매 PR마다 반복 검증이 필요해 작업 시간이 소모되고 전체 생산성이 떨어짐
- 병합 이후 문제를 발견했을 때 되돌리기 및 수정 비용이 증가하고 피드백이 늦어짐
- 누락된 테스트나 환경 차이 이슈를 늦게 인지해 품질 관리가 어려워짐

---

### 1.2 CI 도입의 목적

위 문제를 줄이기 위해 자동화된 CI 파이프라인을 도입하고 다음 목표들을 달성하고자 합니다.

- 병합 전에 최소한의 기준을 통과하도록 빌드 및 테스트를 자동으로 검증
- FE/BE/AI 각각의 특성에 맞게 워크플로우를 분리해 스택별 검증을 안정적으로 수행
- GitHub Actions 기반으로 별도 CI 서버 운영 없이도 가능한 경량, 표준화된 CI 환경 구축
- 반복 검증을 자동화하여 PR 단계에서 오류를 조기에 탐지하고, 협업 속도와 코드 품질을 동시에 확보

---

## 2. **CI 도구 선택**

### 선택 도구: GitHub Actions

### 이유

현재 프로젝트는 FE, BE, AI 모두 GitHub 저장소를 중심으로 관리되고 있습니다.

CI 도입의 목적은 코드 변경 흐름(푸시, PR, 태그)에 맞춰 지속 가능한 품질 관리와 협업 프로세스 자동화 체계를 구축하는 것입니다. 

특히 MVP 단계에서는 기능 개발 과정에서 잦은 Push/Merge가 발생하므로, 이를 빠르게 흡수할 수 있는 신속한 CI/CD 파이프라인 구성이 필요합니다.

Jenkins나 GitLab CI는 파이프라인이 복잡해질수록 더 폭넓은 커스터마이징이 가능하지만, 그만큼 초기 구축과 운영(서버/러너 관리, 설정 유지보수 등)에 드는 비용이 증가합니다. 

따라서 MVP 단계에서는 과도한 운영 부담을 줄이고 저장소 중심으로 빠르게 표준화를 적용할 수 있는 방식이 더 적합하다고 판단했습니다.

이 기준에서 GitHub Actions는 저장소 이벤트와 자연스럽게 연동되고, 별도의 CI 서버 운영 없이도 워크플로우를 저장소에 코드로 관리할 수 있어 선택했습니다.

GitHub Actions의 강점은 다음과 같습니다.

| **항목** | **설명** |
| --- | --- |
| 즉시 활용 가능 | GitHub 저장소에 `.github/workflows/` 디렉토리만 추가하면 별도 설정 없이 바로 CI 파이프라인 구성 가능 |
| 외부 의존성 없음 | Jenkins, GitLab CI처럼 별도 서버나 러너 설치가 필요 없어 초기 진입 비용이 낮음 |
| 표준 이벤트 지원 | `push`, `pull_request`, `release` 등 GitHub 중심의 워크플로와 유기적으로 동작 |
| 보안성 확보 (Secrets 관리) | `GitHub Secrets`를 통해 SSH 키, AWS 인증 정보 등을 안전하게 암호화하여 관리 가능 |
| 확장성 | Docker 빌드, AWS S3/ECS 배포, Slack/Discord 알림 등 다양한 액션으로 확장 가능 |
| 유지보수 용이성 | 워크플로 설정이 코드(YAML)로 관리되므로 Git 기반 협업, 리뷰, 버전 추적이 쉬움 |

## 3.CI 도입 효과

**빅뱅 배포 방식에서는 배포 직전에 사람이 직접 빌드/테스트를 돌려 통과 여부를 확인한 뒤에야 병합 및 반영 가능**

CI를 도입하면 PR을 한 번 올리는 것만으로도 **빌드, 테스트가 자동 실행되어 결과가 즉시 공유**되므로, 매번 수동 검증을 반복하지 않아 **개발 시간 단축**

### 3.1 백엔드(Spring Boot)에서의 효과

- 검증을 직접 하지 않고 PR마다 **Gradle 빌드 및 테스트가 자동 실행**
- JUnit 기반 단위 테스트를 통해 API 호출 흐름이 의도한 대로 동작하는지 검증
- 병합 이후 QA 및 배포 단계에서 터지던 이슈를 줄여 **릴리즈 안정성과 수정 리드타임을 개선**

---

### 3.2 프론트엔드(Next.js)에서의 효과

- PR 단위로 **테스트, 빌드 성공 여부를 자동 확인**해, 렌더링 시 또는 런타임 시 오류를 빠르게 확인 가능
- Jest 등 유닛 테스트를 기반으로 UI, 상태, 비즈니스 로직 오류 시 **즉시 피드백** 받음
- 추후 컴포넌트 단위 검증을 붙이기 쉬워져 **UI 품질 관리 체계 확장** 가능

---

### 3.3 AI 서버(FastAPI)에서의 효과

- pytest 기반으로 주요 API 및 핵심 로직에 대해 테스트
- 모델, 전처리, 추천 로직 변경 시 고정 테스트 케이스와 결과가 다른 문제를 **병합 전에 탐지**
- 테스트가 누락되기 쉬운 AI 파트의 특성상 CI가 **신뢰도 확보** 역할을 함

---

### 3.4 팀 전체 관점에서의 공통 변화

CI 도입의 핵심: **검증이 수행되는 시점과 자동 검증**

배포 직전의 수동 검증 중심 흐름에서, PR 단계의 자동 검증 중심 흐름으로 전환

- **검증 타이밍 이동**: 배포 직전(사후 확인) → PR 단계(사전 차단)
- **검증 방식 표준화**: 사람마다 다른 확인 방식 → 레포별 동일한 규칙으로 반복 수행
- **결과 공유 자동화**: 개인 로컬 결과 공유 → PR에 통과/실패 로그가 남아 팀 전체가 즉시 확인
- **리뷰 집중도 개선**: 빌드 확인 → 설계, 로직 등 본질적인 리뷰에 집중
- **문제 추적 단순화**: 배포 후 원인 추적 → 어느 PR에서 깨졌는지 바로 추적 가능
- **테스트 누락 방지**: 사람이 까먹는 리스크 → PR 이벤트마다 자동 실행으로 누락 가능성 감소

결과적으로, FE, BE, AI가 멀티 레포로 병렬 개발되더라도 **각 파트의 최소 품질 기준이 PR에서 자동으로 보장**

## 4. CI 파이프라인 설계

### 4.1 실행 환경: ubuntu-latest

리눅스 생태계에 유리

- SSH 배포, 쉘 스크립트, rsync 같은 작업이 자연스러움
- Spring/Node 프로젝트 CI/CD에서 유용
- 의존성 설치가 단순
- 추후 Docker로 확장할 떄, Docker 환경에서도 유리

### 4.2 트리거 조건

| 조건 | 설명 |
| --- | --- |
| main 브랜치 Push or PR Merge | 전체(CI/CD) 파이프라인 진행 |
| dev 브랜치 Push or PR Merge | CI 파이프라인 진행 |
| PR 생성 | CI 파이프라인 진행 |

### 4.3 브랜치 특성

| 브랜치 | 특성 | 목적 |
| --- | --- | --- |
| main | 가장 강도 높은 검증, 최종 산출물 생성 | 최종 품질 인증 및 배포 전 빌드/아티팩트 확보 |
| dev | 통합 테스트 포함, 전체 서비스 흐름 검증 | 기능 통합 및 시나리오 검증 |
- 강도 높은 검증 예시
    
    ### 1) 더 무거운 테스트
    
    - **통합 테스트**(Testcontainers로 DB/Redis 띄워서 실제 연동)
    - **E2E 테스트**(Playwright/Cypress 등)
    - **계약 테스트**(프론트/백엔드 API 스키마 깨짐 방지)
    - **마이그레이션 검증**(Flyway/Liquibase dry-run, staging에 먼저 적용)
    
    > dev에서는 “빠른 피드백” 때문에 unit 위주, main에서는 “통합 안정성”까지 보는 식.
    > 
    
    ### 2) 보안/품질 게이트 강화
    
    - **SAST**(정적 분석), **Dependency 취약점 스캔**
    - **컨테이너 이미지 스캔**(Trivy 등)
    - **라이선스 체크**, **시크릿 스캔**
    - (조직에 따라) **테스트 커버리지 임계치** 강제
    
    dev에서는 경고 수준으로 두고, main에서는 fail로 만드는 경우가 많아.
    
    ### 3) 운영 배포 전후 검증
    
    - **스모크 테스트**(헬스체크/핵심 API 1~2개 호출)
    - **카나리/블루그린**이면 “신규 타겟그룹 헬스 통과” 같은 조건
    - 배포 후 **롤백 조건**(헬스 실패 시 자동 롤백)

### 4.4 파이프라인 구성

1. FE(Next.js)

| 단계 | dev | main | 사용 기술 |
| --- | --- | --- | --- |
| 1. 체크아웃 | O | O | actions/checkout |
| 2. 의존성 설치 | O | O | npm, yarn |
| 3. 유닛 테스트 | O | O | Jest |
| 4. 빌드 | O | O | npm |
| 5. 아티팩트 저장 | X | O | GitHub artifact |
| 6. CD | X | O | . |
1. BE(Spring)

| 단계 | dev | main | 사용 기술 |
| --- | --- | --- | --- |
| 1. 체크아웃 | O | O | actions/checkout |
| 2. 의존성 설치 | O | O | Gradle, Java 21 |
| 3. 유닛 테스트 | O | O | JUnit |
| 4. 통합 테스트 | O | O | SpringBootTest |
| 5. 빌드 | O | O | Gradle |
| 6. 아티팩트 저장 | X | O | GitHub artifact |
| 7. CD | X | O | . |
1. AI(FastAPI)

| 단계 | dev | main | 사용 기술 |
| --- | --- | --- | --- |
| 1. 체크아웃 | O | O | actions/checkout |
| 2. 의존성 설치 | O | O | pip, requirements.txt |
| 3. 유닛 테스트 | O | O | pytest |
| 5. 빌드 | O | O | (optional: Python 패키징) |
| 6. 아티팩트 저장 | X | O | GitHub artifact |
| 7. CD | X | O | . |

## 5. CI 파이프라인

### 5.1 **CI 파이프라인 다이어그램**

<img width="1100" height="200" alt="image" src="https://github.com/user-attachments/assets/367e835e-e913-406a-b228-decd590fe94e" />


### 5.2 브랜치전략

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/95532f4d-d8a0-4330-b569-4b514275b145" />

## GitHub Actions workflow YAML

- fe(next.js)
    
    ```yaml
    # .github/workflows/frontend-ci.yml
    
    name: Frontend CI
    
    on:
      pull_request:
        branches: [ main, develop ]  # PR 발생 시 CI 트리거
    
    jobs:
      frontend-ci:
        runs-on: ubuntu-latest  # Node.js 환경 제공
    
        steps:
        # 1. 코드 체크아웃
        - name: Checkout repository
          uses: actions/checkout@v4
    
        # 2. Node.js 설치 
        - name: Setup Node.js
          uses: actions/setup-node@v4
          with:
            node-version: '20'
            cache: 'npm'
    
        # 3. 의존성 설치 (CI 캐시 최적화된 npm ci 사용)
        - name: Install dependencies
          run: npm ci
    
        # 4. 유닛 테스트 실행 (Jest 기반)
        - name: Run Unit Tests (Jest)
          run: npm run test
    
        # 5. 앱 빌드 (.next 디렉토리 생성)
        - name: Build Next.js App
          run: npm run build
    
        # 6. 빌드 결과 아티팩트 업로드 (.next 폴더)
        - name: Upload .next Build Artifact
          uses: actions/upload-artifact@v4
          with:
            name: nextjs-app
            path: .next
    
        # 7. Discord 알림 전송 (성공/실패 관계없이 항상 실행됨)
        - name: Notify Discord
          if: always()
          run: |
            STATUS="${{ job.status }}"  # success / failure
            curl -H "Content-Type: application/json" \
                 -X POST \
                 -d "{\"username\": \"Frontend CI\", \"content\": \"🖥️ Frontend CI 결과: **${STATUS}**\n🔗 [${{ github.repository }}@${{ github.ref_name }}](${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }})\"}" \
                 ${{ secrets.DISCORD_WEBHOOK_URL }}
    
    ```
    
- backend(spring)
    
    ```yaml
    # .github/workflows/backend-ci.yml
    
    name: Backend CI
    
    on:
      pull_request:
        branches: [main, develop]
    
    jobs:
      backend-ci:
        runs-on: ubuntu-latest
    
        steps:
          - name: Checkout repository
            uses: actions/checkout@v4
    
          - name: Make gradlew executable
            run: chmod +x ./gradlew
    
          - name: Set up JDK
            uses: actions/setup-java@v4
            with:
              distribution: temurin
              java-version: "21"
    
          - name: Cache Gradle
            uses: actions/cache@v4
            with:
              path: |
                ~/.gradle/caches
                ~/.gradle/wrapper
              key: gradle-${{ runner.os }}-${{ hashFiles('**/*.gradle*', '**/gradle-wrapper.properties') }}
              restore-keys: |
                gradle-${{ runner.os }}-
    
          - name: Build Spring Boot Application
            run: ./gradlew build
    
          - name: Run Integration Tests
            run: ./gradlew integrationTest
            continue-on-error: true
    
          - name: Upload JAR Artifact
            uses: actions/upload-artifact@v4
            with:
              name: springboot-jar
              path: |
                build/libs/*.jar
                !build/libs/*-plain.jar
    
          - name: Notify Discord
            if: always()
            run: |
              STATUS="${{ job.status }}"
              curl -H "Content-Type: application/json" \
                   -X POST \
                   -d "{\"username\": \"Backend CI\", \"content\": \"📦 Backend CI 결과: **${STATUS}**\n🔗 [${{ github.repository }}@${{ github.ref_name }}](${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }})\"}" \
                   ${{ secrets.DISCORD_WEBHOOK_URL }}
    
        # 4. 단위 테스트 실행 (JUnit 기반)
        # - name: Run Unit Tests
        # run: ./gradlew test
    
        
    ```
    
- ai(fastapi)
    
    ```yaml
    # .github/workflows/fastapi-ai-ci.yml
    
    name: FastAPI + AI Model CI
    
    on:
      pull_request:
        branches: [ main, develop ]  # main, develop 브랜치로 PR 발생 시 CI 실행
    
    jobs:
      fastapi-ai-ci:
        name: FastAPI Server Test and Model Validation
        runs-on: ubuntu-latest  # GitHub Actions에서 사용하는 가상 환경 (우분투)
    
        steps:
        # 1. GitHub 리포지토리 코드 체크아웃
        - name: Checkout Repository
          uses: actions/checkout@v4
    
        # 2. Python 3.10 설치
        - name: Set up Python
          uses: actions/setup-python@v4
          with:
            python-version: '3.10'
    
        # 3. 의존성 설치
        - name: Install Dependencies
          run: |
            python -m pip install --upgrade pip               # pip 최신화
            pip install -r requirements.txt                   # 프로젝트 기본 의존성 설치
            pip install pytest                                # 테스트 프레임워크 설치
    
        # 4. 유닛 테스트 실행
        - name: Run Unit Tests (pytest)
          run: |
            pytest tests/                                     # tests 디렉토리 내 테스트 실행
    
        # 5. AI 모델 파일 존재 여부 확인
        - name: Validate AI Model File (optional)
          run: |
            if [ -f "./models/my_model.pt" ]; then
              echo "✅ 모델 파일 존재 확인 완료"
            else
              echo "❌ 모델 파일 누락" && exit 1              # 없으면 CI 실패 처리
            fi
    
        # 6. 모델 파일을 GitHub Actions 아티팩트로 저장 (다음 워크플로에서 활용 가능)
        - name: Save Artifacts (AI Model)
          if: success()
          uses: actions/upload-artifact@v4
          with:
            name: ai-model
            path: ./models/my_model.pt
    
        # 7. Discord Webhook으로 CI 결과 알림 전송 (성공/실패 여부 상관없이 항상 실행됨)
        - name: Notify Discord (always)
          if: always()
          run: |
            STATUS="${{ job.status }}"  # CI 성공/실패 상태
            curl -H "Content-Type: application/json" \
                 -X POST \
                 -d "{\"username\": \"CI Bot\", \"content\": \"📢 FastAPI + AI Model CI 실행 결과: **${STATUS}**\n🔗 [${{ github.repository }}@${{ github.ref_name }}](${{
                 github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }})\"}" \
                 ${{ secrets.DISCORD_WEBHOOK_URL }}
    
    ```