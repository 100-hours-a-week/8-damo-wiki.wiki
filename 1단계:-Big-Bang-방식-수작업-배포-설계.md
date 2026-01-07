<h1>1단계: Big Bang 방식 수작업 배포 설계</h1>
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
<img width="468" height="455" alt="Screenshot 2026-01-06 at 15 39 40" src="https://github.com/user-attachments/assets/3e56750c-60b7-4529-a3d8-cc91205b1000" />
<br><br/>

### AWS 선택 이유
- AWS는 클라우드 서비스 중 가장 높은 사용률을 보여주기 때문에 많은 레퍼런스가 존재합니다.
    - 문제가 발생했을 때 이에 대한 빠른 대응에 유용합니다.
- AWS 는 이미 익숙하게 많이 사용해왔고 러닝커브가 적습니다.
    - MVP 단계에서 빠른 배포라는 목적이랑 부합합니다.
- AWS는 컴퓨트/네트워크/스토리지/DB/보안/분석/서버리스/컨테이너/IoT 등 서비스 종류와 파생 옵션이 매우 많습니다.
    - 즉 요구사항이 늘어도 “같은 플랫폼 안에서” 해결하기 쉽습니다.
- AWS가 동일 사양의 다른 클라우드 서비스의 인스턴스에 비용적인 면에서 장점이 있습니다.
    - 큰 차이가 있는 것도 아니고 최저비용은 아니지만 저렴한 축에 속하고 위의 장점들까지 고려했을 때, 가장 적합한 서비스라고 판단했습니다.

클라우드 | 스펙이 비슷한 타입 | 시간당 | 월(730h)
-- | -- | -- | --
AWS | t4g.large (2 vCPU, 8GiB) | $0.0672/h (Vantage) | $49.06/mo
GCP | e2-standard-2 (2 vCPU, 8GiB) | $0.075/h (Vantage) | $54.75/mo
Azure | D2ads v5 (2 vCPU, 8GiB) | $0.103/h (Vantage) | $75.19/mo
OCI (Oracle Cloud) | Ampere A1 Flex (2 OCPU + 8GB) | $0.032/h (= 2×$0.01 + 8×$0.0015) (Oracle) | $23.36/mo
Scaleway | POP2-2C-8G (2 vCPU, 8GB) | €0.0735/h (Scaleway) | ~€53.65/mo

### Nginx 선택 이유
#### 현재 기준 필요한 기능
- 정적 파일 서빙
- 리버스 프록시

이러한 기능이 필요한 상황에서 nginx가 다른 웹서버(Apache, caddy)에 비해 가지는 장점:
- 이벤트 루프 기반 아키턱쳐로 하나의 워커로 많은 연결을 처리할 수 있습니다.
- 연결 수 증가가 스레드/프로세스 증가를 발생시키지 않기 때문에 다수의 요청을 적은 메모리로 처리할 수 있습니다.
- `try_files` 기반 SPA 라우팅, immutable같은 확장자 기반 캐시 정책을 통해 높은 정적 파일 성능을 제공합니다.
- location 기반으로 라우팅/정적/캐시를 한 파일에서 통제하기 좋습니다.
- 실제 서비스에 많은 비율로 사용되기 때문에 레퍼런스에 장점이 있습니다.


포인트 | Nginx | Apache httpd | Caddy
-- | -- | -- | --
연결/메모리 효율(대기 연결 많을 때) | 강점(이벤트 기반) | MPM 따라 편차 | 무난
SPA 정적 서빙(try_files, immutable 캐시) | 정석 템플릿 많음 | 가능(설정이 비교적 번거로움) | 가능(간단하지만 사례 적음)
설정 통제(한 파일에서 라우팅/캐시) | location으로 깔끔 | 가능(모듈/구성 복잡해질 수) | 가능(간단)
레퍼런스/운영 사례 | 최다 | 많음 | 증가 중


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
BE+FE+AI+DB 서버 | t4g.large (2 vCPU / 8GiB) ⇒ 하루 24시간 x 30일 (월 720시간) + gp3 100GB ($9.10 / 월) | $77.4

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
1. FE(react | next.js + nginx)
    <details>
    <summary>FE (local)</summary>
    <div markdown="1">
        
        # === [로컬 PC] deploy_local.sh ===
        # !/bin/bash
        
        set -e
        
        # 설정 
        SSH_HOST="yourserver.com"          # 예: 34.xxx.xxx.xxx
        SSH_USER="your_server_user"
        SSH_PORT="22"
        REMOTE_DIR="/home/ubuntu/frontend_temp"
        
        # 1. 로컬 빌드 (선택)
        echo "Next.js 빌드 시작..."
        npm ci
        npm run build
        
        # 2. 전송 폴더 구성
        echo "전송 디렉토리 구성 중..."
        rm -rf deploy_fe
        mkdir deploy_fe
        cp -r .next public package.json package-lock.json deploy_fe/
        
        # 3. 원격 업로드 폴더 준비 + 기존 파일 정리
        echo "원격 디렉토리 준비/정리..."
        ssh -p "$SSH_PORT" "${SSH_USER}@${SSH_HOST}" \
          "mkdir -p '$REMOTE_DIR' && rm -rf '$REMOTE_DIR'/*"
        
        # 4. SFTP 업로드
        echo "SFTP로 업로드 중..."
        sftp -P "$SSH_PORT" "${SSH_USER}@${SSH_HOST}" <<EOF
        put -r deploy_fe/* $REMOTE_DIR/
        bye
        EOF
        
        echo "업로드 완료. 서버에서 배포 스크립트를 실행하세요."
        
    </div>
    </details>
    
    <details>    
    <summary>FE (remote)</summary>
    <div markdown="1">
        
        # === [서버] deploy_remote.sh ===
        #!/bin/bash
        
        set -e
        
        # 설정
        FTP_TARGET_DIR="/home/ubuntu/frontend_temp"
        DEPLOY_DIR="/home/ubuntu/frontend"
        BACKUP_DIR="/home/ubuntu/frontend_backup"
        APP_NAME="next-app"
        
        # 기존 버전 백업
        echo " 기존 버전 백업..."
        rm -rf $BACKUP_DIR
        mv $DEPLOY_DIR $BACKUP_DIR || echo "기존 버전 없음"
        
        # 새 버전 적용
        echo " 새 버전 적용..."
        mv $FTP_TARGET_DIR $DEPLOY_DIR || {
          echo " 디렉토리 이동 실패. 롤백합니다."
          rm -rf $DEPLOY_DIR
          mv $BACKUP_DIR $DEPLOY_DIR
          exit 1
        }
        
        # 의존성 설치 
        echo " 의존성 설치..."
        cd $DEPLOY_DIR
        npm install --production
        
        # 앱 재시작 
        echo " 앱 재시작..."
        pm2 restart $APP_NAME || pm2 start npm --name $APP_NAME -- start
        
        # 헬스 체크
        echo " 헬스 체크..."
        curl -sf http://localhost:3000 || {
          echo " 헬스 체크 실패. 롤백합니다."
          rm -rf $DEPLOY_DIR
          mv $BACKUP_DIR $DEPLOY_DIR
          pm2 delete "$APP_NAME"
          pm2 start /home/ubuntu/ecosystem.config.js --only "$APP_NAME"
        
          exit 1
        }
        
        pm2 save
        
        # 백업 정리
        echo " 배포 성공. 백업 제거"
        rm -rf $BACKUP_DIR
        
        echo " FE 배포 완료"
        
    </div>
    </details>
        
2. BE(spring)
    <details>
    <summary>BE (local)</summary>
    <div markdown="1">
        
        # === [로컬 PC] deploy_be_local.sh ===
        # !/bin/bash
        
        set -e
        
        # 설정
        SSH_HOST="yourserver.com"          # 예: 34.xxx.xxx.xxx
        SSH_USER="your_server_user"        # 예: ubuntu 
        SSH_PORT="22"
        REMOTE_DIR="/home/ubuntu/backend_temp"
        
        JAR_NAME="app.jar"
        
        # 1. 로컬 빌드 
        echo " Spring Boot 프로젝트 빌드 중..."
        ./gradlew clean build -x test
        
        # 2. 전송 폴더 구성 
        echo " 전송 디렉토리 구성 중..."
        rm -rf deploy_be
        mkdir deploy_be
        cp build/libs/*.jar "deploy_be/$JAR_NAME"
        
        # 3. 원격 업로드 폴더 준비 + 기존 파일 정리
        echo "원격 디렉토리 준비/정리..."
        ssh -p "$SSH_PORT" "${SSH_USER}@${SSH_HOST}" \
          "mkdir -p '$REMOTE_DIR' && rm -rf '$REMOTE_DIR'/*"
        
        # 4. SFTP 업로드 
        echo "SFTP로 업로드 중..."
        sftp -P "$SSH_PORT" "${SSH_USER}@${SSH_HOST}" <<EOF
        put -r deploy_be/* $REMOTE_DIR/
        bye
        EOF
        
        echo " 업로드 완료. 서버에서 deploy_be_remote.sh를 실행하세요."

    </div>
    </details>
        
    <details>
    <summary>BE (remote)</summary>
    <div markdown="1">
        
        # === [서버] deploy_be_remote.sh ===
        # !/bin/bash
        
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
        
        # 백업 및 교체 
        echo " 기존 앱 백업 중..."
        rm -rf $BACKUP_DIR
        mv $DEPLOY_DIR $BACKUP_DIR || echo " 백업 대상 없음, 스킵"
        
        echo " 새 앱 이동 중..."
        mv $FTP_TARGET_DIR $DEPLOY_DIR
        
        # 실행 준비 
        cd $DEPLOY_DIR
        chmod +x $JAR_NAME
        
        # pm2 재실행 
        echo " PM2로 Spring Boot 앱 실행..."
        pm2 restart "$APP_NAME" || pm2 start java --name "$APP_NAME" --cwd "$DEPLOY_DIR" -- -jar "$JAR_NAME"
        
        # 헬스체크 
        echo " 백엔드 헬스체크..."
        curl -sf http://localhost:8080/actuator/health || {
          echo " 헬스체크 실패. 롤백합니다."
          rm -rf $DEPLOY_DIR
          mv $BACKUP_DIR $DEPLOY_DIR
          pm2 delete "$APP_NAME"
          pm2 start /home/ubuntu/ecosystem.config.js --only "$APP_NAME"
          exit 1
        }
        
        pm2 save
        
        # 백업 제거 
        echo " 배포 성공. 백업 제거"
        rm -rf $BACKUP_DIR
        
        echo " BE 배포 완료"

    </div>
    </details>
        
3. AI(fastapi)
    <details>
    <summary>AI (local)</summary>
    <div markdown="1">
        
        # === [로컬 PC] deploy_ai_local.sh ===
        # !/bin/bash
        
        set -e
        
        # 설정 
        SSH_HOST="yourserver.com"          # 예: 34.xxx.xxx.xxx
        SSH_USER="your_server_user"
        SSH_PORT="22"
        REMOTE_DIR="/home/ubuntu/ai-temp"
        
        # 1. 로컬 파일 준비 
        echo " 전송 디렉토리 구성 중..."
        rm -rf deploy_ai
        mkdir deploy_ai
        cp -r app.py requirements.txt deploy_ai/
        
        # 2. 원격 업로드 폴더 준비 + 기존 파일 정리
        echo "원격 디렉토리 준비/정리..."
        ssh -p "$SSH_PORT" "${SSH_USER}@${SSH_HOST}" \
          "mkdir -p '$REMOTE_DIR' && rm -rf '$REMOTE_DIR'/*"
        
        # 3. SFTP 업로드 
        echo "SFTP로 업로드 중..."
        sftp -P "$SSH_PORT" "${SSH_USER}@${SSH_HOST}" <<EOF
        put -r deploy_ai/* $REMOTE_DIR/
        bye
        EOF
        
        echo " 업로드 완료. 서버에서 배포 스크립트를 실행하세요."
        
    </div>
    </details>
        
    <details>
    <summary>AI (remote)</summary>
    <div markdown="1">
        
        # === [서버] deploy_ai_remote.sh ===
        # !/bin/bash
        set -e
        
        # 설정
        DEPLOY_DIR="/home/ubuntu/ai-server"
        BACKUP_DIR="/home/ubuntu/ai-backup"
        FTP_TARGET_DIR="/home/ubuntu/ai-temp"
        APP_NAME="fastapi-app"
        
        # 기존 버전 백업 
        echo " 이전 버전 백업 중..."
        rm -rf "$BACKUP_DIR"
        mv "$DEPLOY_DIR" "$BACKUP_DIR" || echo "⚠️ 이전 버전 없음"
        
        # 새 파일 반영 
        echo " 새 파일 적용 중..."
        mv "$FTP_TARGET_DIR" "$DEPLOY_DIR"
        cd "$DEPLOY_DIR"
        
        # 의존성 설치 
        echo " requirements.txt 설치..."
        pip install -r requirements.txt
        
        # PM2 재실행 (restart 우선, 없으면 start) 
        echo " PM2 프로세스 재시작..."
        pm2 restart "$APP_NAME" || pm2 start /home/ubuntu/ecosystem.ai.config.js --only "$APP_NAME"
        
        # 헬스체크 
        echo " AI 서버 헬스체크 중..."
        curl -sf http://localhost:8000/health || {
          echo " 헬스체크 실패 → 롤백 중..."
          rm -rf "$DEPLOY_DIR"
          mv "$BACKUP_DIR" "$DEPLOY_DIR"
          pm2 delete "$APP_NAME"
          pm2 start /home/ubuntuecosystem.config.js --only "$APP_NAME"
          exit 1
        }
        
        pm2 save
        
        # 백업 제거
        echo " 성공 → 백업 제거"
        rm -rf "$BACKUP_DIR"
        
        echo " AI 서버 배포 완료"
        
    </div>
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