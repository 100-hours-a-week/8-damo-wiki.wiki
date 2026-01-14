## 1. **CI 설계 배경**

### 1.1 CI 도입 배경

- 현재 프로젝트는 프론트엔드(Next.js) / 백엔드(Spring Boot) / AI 서버(FastAPI) 로 구성됨
- 각 파트가 분리된 흐름으로 개발, 운영되고 역할에 따라 동시에 병렬적으로 개발 진행

이런 구조에서는 변경 사항이 여러 저장소에 빠르게 쌓이기 때문에 병합 과정에서 문제

- 기능 병합 시 의존성/버전 충돌
- 변경 영향 범위 파악 부족으로 인한 테스트 누락 또는 빌드 실패
- 로컬 환경(런타임/패키지/설정) 차이로 인해 실행 단계에서 오류 발생

CI 없이 사람이 직접 빌드 및 테스트를 수행하고 확인하는 방식에서 한계

- 매 PR마다 반복 검증이 필요해 작업 시간이 소모되고 전체 생산성이 떨어짐
- 병합 이후 문제를 발견했을 때 되돌리기 및 수정 비용이 증가하고 피드백이 늦어짐
- 누락된 테스트나 환경 차이 이슈를 늦게 인지해 품질 관리가 어려워짐

---

### 1.2 CI 도입의 목적

- 병합 전에 최소한의 기준을 통과하도록 빌드 및 테스트를 자동으로 검증
- FE/BE/AI 각각의 특성에 맞게 워크플로우를 분리해 스택별 검증을 안정적으로 수행
- GitHub Actions 기반으로 별도 CI 서버 운영 없이도 가능한 경량, 표준화된 CI 환경 구축
- 반복 검증을 자동화하여 PR 단계에서 오류를 조기에 탐지하고, 협업 속도와 코드 품질을 동시에 확보

---

## 2. **CI 도구 선택**

### 2.1 GitHub Actions를 선택한 이유

1. **빠른 구축**  
   지금은 고도화보다 **빠르게 CI/CD를 붙여서 돌아가게 하는 것**이 목표

2. **GitHub 기반 개발 흐름과 자연스럽게 연결**  
   코드, PR, 리뷰, 이슈 관리가 GitHub 중심이라 **GitHub Actions CI/CD가 가장 직관적**

3. **운영 부담이 낮음**  
   Jenkins처럼 CI 서버, 플러그인, 에이전트를 직접 운영할 정도로 프로젝트 규모가 크지 않고 팀의 인력과 시간이 제한적

4. **버전 관리가 쉬움**  
   워크플로우를 YAML로 관리해서 변경 이력 추적 및 리뷰가 가능

---

### 비교표

| Feature | Jenkins | GitHub Actions | GitLab CI/CD |
| --- | --- | --- | --- |
| Ease of Setup | Moderate to Hard (self-hosted) | Easy (cloud-based) | Easy (cloud-based) |
| Customization | Extensive | Moderate | High |
| Integration | Plugin-based | GitHub-native | GitLab-native |
| Security Features | Plugin-dependent | Basic | Built-in DevSecOps |
| Best Hosting | Self-hosted | Cloud-hosted | Hybrid (cloud or self-hosted) |
| Learning Curve | Steep | Minimal | Moderate |
| Community Support | Large, open-source | Growing | Large, integrated |
| Cost | server cost | public: free / private: 2000min/month | public: free / private: 400min/month |

출처: https://dev.to/574n13y/jenkins-vs-github-actions-vs-gitlab-ci-2k35

- Jenkins: 운영, 관리 비용 비쌈  
- GitHub Actions: GitHub 중심 프로젝트에 빠르게 붙이기 좋음  
- GitLab CI/CD: 파이프라인 기능이 강하고, 자체호스팅/통합 DevSecOps까지 고려하면 장점이 큼  

---

### 2.2 팀 상황

- Jenkins를 운영할 만큼 **프로젝트 규모가 크지 않음**
- 현재 코드를 **GitHub** 에서 관리
- 목표는 최고급 파이프라인이 아니라 **빠르게 안정적인 자동화 파이프라인 확보**
- DevOps 인력과 서버 자원이 제한적이기 때문에 **운영 부담 최소화**가 중요

---

### 2.3 GitHub Actions로 얻는 기대효과

#### 개발/협업 효율

- PR 생성 및 업데이트 시 **빌드와 테스트 자동 실행하여 파이프라인 결과가 기준**이 됨

#### 배포 속도 및 일관성

- main 병합, 태그 등 이벤트 기반으로 **배포 자동화**
- 모든 배포 절차를 YAML 기반의 코드로 관리해 배포 재현성을 확보하고, 수동 작업 의존도 낮춤

#### 운영 관점

- Jenkins 대비 CI 서버 운영 부담이 적고, 파이프라인을 코드로 관리 가능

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
| main 브랜치 PR Merge | 전체(CI/CD) 파이프라인 진행 |
| dev 브랜치 PR Merge | CI 파이프라인 진행 |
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
    - dev에서는 빠른 피드백 때문에 unit 위주, main에서 통합 안정성까지 확인
    
    ### 2) 보안/품질 게이트 강화
    
    - **SAST**(정적 분석), **Dependency 취약점 스캔**
    - **컨테이너 이미지 스캔**(Trivy 등)
    - **라이선스 체크**, **시크릿 스캔**
    - (조직에 따라) **테스트 커버리지 임계치** 강제
    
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

## CI workflow YAML

- FE (Next.js)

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

      # 4. (선택) 포맷 검증 - Prettier 쓰는 경우
      - name: Check formatting (Prettier)
        run: npm run format:check

      # 5. Lint는 빌드 전에
      - name: Run Lint (ESLint)
        run: npm run lint

      # 6. 유닛 테스트 실행 (Jest 기반)
      - name: Run Unit Tests (Jest)
        run: npm run test

      # 7. 앱 빌드 (.next 디렉토리 생성)
      - name: Build Next.js App
        run: npm run build

      # 8. SSR 배포용 패키징 (Next standalone 기준)
      - name: Package Next.js standalone bundle
        run: |
          rm -rf deploy_fe
          mkdir -p deploy_fe

          # standalone 서버 실행 파일 + 필요한 node_modules 포함
          cp -r .next/standalone/* deploy_fe/

          # 정적 파일(필수)
          mkdir -p deploy_fe/.next
          cp -r .next/static deploy_fe/.next/static

          # public (사용하면 필수)
          if [ -d "public" ]; then
            cp -r public deploy_fe/public
          fi

          # 런타임에서 필요하면 포함
          cp package.json deploy_fe/package.json

          tar -czf next-standalone.tar.gz -C deploy_fe .

      # 9. Retention
      - name: Decide artifact retention days
        id: retention
        run: |
          if [[ "${{ github.base_ref }}" == "main" ]]; then
            echo "days=30" >> "$GITHUB_OUTPUT"
          elif [[ "${{ github.base_ref }}" == "develop" ]]; then
            echo "days=14" >> "$GITHUB_OUTPUT"
          fi

      # 10. 빌드 결과 아티팩트 업로드 (tar.gz)
      - name: Upload Next.js Deploy Artifact (tar.gz)
        uses: actions/upload-artifact@v4
        with:
          name: next-standalone
          path: next-standalone.tar.gz
          retention-days: ${{ steps.retention.outputs.days }}

      # 11. Discord 알림 전송 (성공/실패 관계없이 항상 실행됨)
      - name: Notify Discord
        if: always()
        run: |
          STATUS="${{ job.status }}"  # success / failure
          curl -H "Content-Type: application/json" \
               -X POST \
               -d "{\"username\": \"Frontend CI\", \"content\": \"🖥️ Frontend CI 결과: **${STATUS}**\n🔗 [${{ github.repository }}@${{ github.ref_name }}](${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }})\"}" \
               ${{ secrets.DISCORD_WEBHOOK_URL }}
```

- BE (Spring)

```yaml
# .github/workflows/backend-ci.yml

name: Backend CI

on:
  pull_request:
    branches: [ main, develop ]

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

      - name: Run Unit Tests
        run: ./gradlew test

      - name: Run Integration Tests (if exists)
        run: |
          if ./gradlew -q tasks --all | grep -q "^integrationTest"; then
            ./gradlew integrationTest
          else
            echo "integrationTest task not found. Skipping."
          fi

      - name: Build bootJar
        run: ./gradlew bootJar

      - name: Normalize bootJar to app.jar
        run: |
          set -e
          JAR_PATH="$(ls -1 build/libs/*.jar | grep -v -- '-plain\.jar$' | head -n 1)"
          if [ -z "$JAR_PATH" ]; then
            echo "No bootJar found"
            exit 1
          fi
          echo "Selected JAR: $JAR_PATH"
          cp "$JAR_PATH" build/libs/app.jar

      - name: Decide artifact retention days
        id: retention
        run: |
          if [[ "${{ github.base_ref }}" == "main" ]]; then
            echo "days=30" >> "$GITHUB_OUTPUT"
          elif [[ "${{ github.base_ref }}" == "develop" ]]; then
            echo "days=14" >> "$GITHUB_OUTPUT"
          fi

      - name: Upload JAR Artifact
        uses: actions/upload-artifact@v4
        with:
          name: springboot-jar
          path: build/libs/app.jar
          retention-days: ${{ steps.retention.outputs.days }}

      - name: Notify Discord
        if: always()
        run: |
          STATUS="${{ job.status }}"
          curl -H "Content-Type: application/json" \
               -X POST \
               -d "{\"username\": \"Backend CI\", \"content\": \"📦 Backend CI 결과: **${STATUS}**\n🔗 [${{ github.repository }}@${{ github.ref_name }}](${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }})\"}" \
               ${{ secrets.DISCORD_WEBHOOK_URL }}
```
- AI (FastAPI)

```yaml
# .github/workflows/fastapi-ai-ci.yml

name: FastAPI CI

on:
  pull_request:
    branches: [ main, develop ]  # main, develop 브랜치로 PR 발생 시 CI 실행

jobs:
  fastapi-ai-ci:
    name: FastAPI Server Test and Model Validation
    runs-on: ubuntu-latest  # GitHub Actions에서 사용하는 가상 환경 (우분투)
    	
    env:
    # fake model을 활용해서 추론 경로 테스트.
    MODEL_BACKEND: fake
    	  
    steps:
    # 1. GitHub 리포지토리 코드 체크아웃
    - name: Checkout Repository
      uses: actions/checkout@v4

    # 2. Python 3.10 설치
    - name: Set up Python
      uses: actions/setup-python@v5
      with:
        python-version: '3.10'
        cache: "pip"
        cache-dependency-path: |
          requirements.txt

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
        
    # 5. 배포용 패키징 (코드 + requirements만, 모델 제외)
    - name: Package FastAPI app (tar.gz)
      run: |
        set -e
        rm -rf dist
        mkdir -p dist/fastapi_app

        # 프로젝트 구조에 맞춰 포함할 것들 복사
        # (예: app/ 폴더 기반)
        if [ -d "app" ]; then
          cp -r app dist/fastapi_app/app
        fi

        # (예: main.py 기반이면 포함)
        if [ -f "main.py" ]; then
          cp main.py dist/fastapi_app/main.py
        fi

        # requirements는 필수
        cp requirements.txt dist/fastapi_app/requirements.txt

        # 불필요 파일 제거(안전장치)
        find dist/fastapi_app -type d -name "__pycache__" -prune -exec rm -rf {} +
        find dist/fastapi_app -type f -name "*.pyc" -delete

        # tar.gz 생성 
        tar -czf dist/fastapi-app.tar.gz -C dist/fastapi_app .

    # 6. Retention
    - name: Decide artifact retention days
       id: retention
       run: |
         if [[ "${{ github.base_ref }}" == "main" ]]; then
           echo "days=30" >> "$GITHUB_OUTPUT"
         elif [[ "${{ github.base_ref }}" == "develop" ]]; then
           echo "days=14" >> "$GITHUB_OUTPUT"
         fi

    # 7. 빌드 결과 아티팩트 업로드 (tar.gz)
    - name: Upload FastAPI Deploy Artifact (tar.gz)
      uses: actions/upload-artifact@v4
      with:
        name: fastapi-app
        path: dist/fastapi-app.tar.gz

    # 8. Discord Webhook으로 CI 결과 알림 전송 (성공/실패 여부 상관없이 항상 실행됨)
    - name: Notify Discord (always)
      if: always()
      run: |
        STATUS="${{ job.status }}"  # CI 성공/실패 상태
        curl -H "Content-Type: application/json" \\
             -X POST \\
             -d "{\\"username\\": \\"CI Bot\\", \\"content\\": \\"📢 FastAPI + AI Model CI 실행 결과: **${STATUS}**\\n🔗 [${{ github.repository }}@${{ github.ref_name }}](${{
             github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }})\\"}" \\
             ${{ secrets.DISCORD_WEBHOOK_URL }}
```
### 포맷 검증이 선택인 이유

- 현재 프론트 개발 인원이 1명 뿐이라 포맷 충돌 비용이 상대적으로 낮아 초기에는 formatter를 필수가 아닌 선택으로 확정
- 이후 개발 인원이 많아지면 필수로 전환

### 이후 계획

- 이후 멀티 레포 사용으로 인한 파이프라인이 많아지고, EKS 배포까지 들어오면 **환경별 권한 분리와 공통 로직 표준화**가 중요해져서 Jenkins 사용 검토

## CI 캐시 전략
### FE
### npm 캐시 기반 의존성 설치 최적화
- GitHub Actions 러너는 매 실행마다 새 환경이라, 기본적으로 `npm ci`가 의존성 패키지를 매번 다시 다운로드
- `cache: 'npm'`을 사용하면 npm의 다운로드 캐시(`~/.npm`)를 재사용할 수 있어, 의존성 설치 시간을 단축하고 CI 실행 시간을 안정화
- lockfile(예: `package-lock.json`)이 변경되면 캐시 키가 달라져 의존성 변화에 맞춰 캐시가 자연스럽게 갱신
### BE
### Gradle 의존성/래퍼 다운로드 결과 캐시
- CI 러너는 매 실행마다 새 환경이기 때문에, 기본적으로 Gradle 의존성을 매번 다시 다운로드
- 때문에 `build.gradle` / `gradle-wrapper.properties`가 자주 바뀌지 않는 구간에서는, 의존성 그래프가 거의 동일하므로 다운로드 작업이 반복
- 따라서  `~/.gradle/caches`, `~/.gradle/wrapper`를 캐싱해 의존성 해석/다운로드 시간을 단축
- `hashFiles('**/*.gradle*', '**/gradle-wrapper.properties')`로 키를 구성해, 의존성 선언이나 Gradle 버전이 바뀌면 캐시를 자동으로 갱신.

## 추가: GitHub Actions Artifacts upload 및 retention 전략

### 목적

아티팩트는 크게 2종류로 나눈다.

1. **디버깅용 아티팩트**
   - 빌드 및 테스트 실패 원인 분석을 빠르게 하기 위한 자료
   - ex) 테스트 리포트, 커버리지, 린트 결과, 로그
   - **리텐션 짧게(3~7일)**

2. **배포용 아티팩트(Release Candidate / Deploy Package)**
   - 서버로 전달할 실행 가능한 결과물
   - ex) Spring jar, Next 빌드 결과물(standalone/out), FastAPI 패키지(zip)
   - **리텐션 길게(14~30일, 브랜치에 따라 차등)**

---

### 브랜치별 리텐션 정책

- **feature, refactor… 브랜치:** 3~7일
  - 디버깅 목적 위주, 배포용 산출물은 원칙적으로 최소화
- **develop:** 7~14일
  - 통합 테스트와 QA 확인을 위한 산출물 보관
- **main:** 30일
  - 배포 추적/롤백/검증 근거로 보관 가치가 큼

---

### 운영 규칙

1. **feature 브랜치에서는 디버깅용 아티팩트(리포트, 로그)만 업로드**하며, 리텐션은 **3~7일**로 제한
2. **develop, main에서만 배포용 아티팩트를 업로드**
   - develop: **7~14일** 보관
   - main: **30일** 보관
3. **빌드, 테스트 실패 시에는 배포용 아티팩트를 업로드하지 않음**  
   대신 **테스트 리포트, 린트 결과, 로그 등 원인 분석용 자료만** 업로드하고 리텐션은 짧게(3~7일) 유지
4. **린트, 포맷 검사는 빌드 전에 수행(Fail-fast)**  
   포맷, 규칙 위반을 초기에 차단하여 빌드 시간을 낭비하지 않고, 실패한 빌드에서 불필요한 대용량 아티팩트가 쌓이지 않도록 함

---

## Spring Boot (Gradle)

### 업로드 대상

#### 디버깅용 (실패 시 우선 업로드)

- `build/reports/tests/**` : 테스트 HTML 리포트
- `build/test-results/**` : JUnit XML(실패 케이스 추적)
- `build/reports/jacoco/**` : 커버리지 리포트

#### 배포용 (성공 시 업로드)

- `build/libs/*.jar` : 실행 JAR(배포 산출물)

### 업로드 조건

- **Lint, Format → Test → Build** 순으로 “fail-fast 적용”
- 배포용 JAR는 **성공했을 때만** 업로드
- 실패했을 때는 **리포트/결과만** 업로드

### 리텐션

- feature:
  - 실패 리포트: 3일
- develop:
  - JAR: 7~14일
  - 실패 리포트: 3일
- main:
  - JAR: 30일
  - 리포트: 14~30일

---

## Next.js

### SSR / Node 실행(서버에서 next start)

#### 배포용 산출물

- `.next/standalone/**`
- `.next/static/**`
- `public/**`
- `package.json` (런타임 의존성 확인용)

#### 디버깅용 산출물

- ESLint 결과(로그)
- 테스트 리포트(Jest 등 도입 시)

#### 리텐션

- feature:
  - 실패 로그/리포트: 3일
- develop:
  - 배포 패키지 7~14일
- main/release:
  - 배포 패키지 30일

---

## FastAPI (Python)

### 배포용 산출물

- `app/**` (소스)
- `requirements.txt`
- `scripts/**`
- `.env.example`

→ 위 파일들을 묶어 **deploy-ai.zip** 으로 업로드

### 디버깅용 산출물

- pytest 결과: `pytest.xml`(JUnit 포맷) 또는 테스트 리포트 디렉토리
- 커버리지 리포트가 있다면 포함

### 리텐션

- feature:
  - 실패 리포트 3일
- develop:
  - 배포 패키지 7~14일
- main:
  - 배포 패키지 30일
