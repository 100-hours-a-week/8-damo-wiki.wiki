<html>
<body>
<!--StartFragment--><h2>0. 목적과 범위</h2>
<h3>목적</h3>
<ul>
<li>운영 중인 기존 DB(EC2 MySQL) 를 Amazon RDS 로 이전</li>
<li>서비스 트래픽이 계속 유입되는 런타임 환경에서 데이터 유실 없이 전환</li>
<li>사용자 체감 중단을 없거나 매우 짧은 다운타임을 목표</li>
</ul>
<h3>범위</h3>
<ul>
<li>데이터 이관/동기화
<ul>
<li>AWS DMS - Full Load + CDC</li>
</ul>
</li>
<li>스키마(DDL) 준비
<ul>
<li>schema-only dump 기반 복제</li>
<li>향후 운영을 위해 Flyway/Liquibase로 이력 관리 도입 가능</li>
</ul>
</li>
<li>배포/전환
<ul>
<li>CodeDeploy Blue/Green과 결합</li>
<li>DB 컷오버는 DMS 동기화 상태 기준으로 판단</li>
</ul>
</li>
</ul>
<hr>
<h2>1. 배경 / 현황</h2>
<h3>이전 구조</h3>
<ul>
<li>단일 EC2 인스턴스 내 Spring + Next + FastAPI + MySQL 공존</li>
</ul>
<h3>현재 구조</h3>
<ul>
<li>
<p>Spring/Next/FastAPI를 개별 EC2로 분리</p>
</li>
<li>
<p>MySQL은 RDS로 이전 예정</p>
<p>→ 이 과정에서 런타임 중 DB 서버 변경 요구 발생</p>
</li>
</ul>
<hr>
<h2>2. 용어 정리</h2>
<h3>DMS (Database Migration Service)</h3>
<ul>
<li>본업
<ul>
<li>데이터 복제 및 이관</li>
</ul>
</li>
<li>기능
<ul>
<li>Full Load: 기존 데이터 전체 적재</li>
<li>CDC(Change Data Capture): 운영 중 발생하는 INSERT/UPDATE/DELETE를 계속 반영</li>
</ul>
</li>
<li>결론
<ul>
<li>런타임에서 계속 변경되는 데이터는 CDC로 갭을 메우는 구조가 핵심</li>
</ul>
</li>
</ul>
<h3>Flyway/Liquibase</h3>
<ul>
<li>본업
<ul>
<li>스키마 변경(DDL) 버전관리 및 배포</li>
</ul>
</li>
<li>동작
<ul>
<li>Git에 있는 마이그레이션 파일을 기준</li>
<li>DB 내부 이력 테이블로 어디까지 적용했는지 추적</li>
</ul>
</li>
<li>결론
<ul>
<li>데이터 대량 이관/실시간 동기화는 목적 범위 밖 → 데이터는 DMS 영역</li>
</ul>
</li>
</ul>
<hr>
<h2>3. 마이그레이션 방식 검토 결과</h2>

방식 | 다운타임 | 복잡도 | 데이터 규모 | 핵심 포인트
-- | -- | -- | -- | --
Dump & Load | 큼 | 낮음 | 소규모 | 단순하지만 덤프/복원 동안 중단
네이티브 백업/복원 | 큼 | 중간 | 중~대 | 엔진 종속, 무중단 어려움
AWS DMS(Full+CDC) | 없음/최소 | 높음 | 중~대 | 무중단 가능, 사전조건 필요
SCT + DMS | 없음/최소 | 높음 | 중~대 | 이기종 전환에 적합
Dual Write | 없음 | 매우 높음 | 중~대 | 앱 수정 필요, 스키마 리팩토링 특화
<html>
<body>
<!--StartFragment--><p><strong>선택 결론</strong></p>
<ul>
<li>이번 목적은 스키마 리팩토링이 아니라 DB 인프라 이전(EC2→RDS) → Dual Write 제외</li>
<li>무중단 요구사항 충족의 핵심은 운영 중 변경분을 따라잡는 것 → DMS 선택</li>
</ul>
<h3>Dual Write vs AWS DMS 선택 기준 요약</h3>

구분 | Dual Write | AWS DMS
-- | -- | --
무중단 책임 주체 | Application | DB
App 수정 | 필요 | 불필요
스키마 변경 대응 | 매우 강함 (리팩토링 특화) | 제한적
데이터 복제 방식 | 앱 레벨 이중 쓰기 | DB 로그 기반 CDC
운영 복잡도 | 높음 | 낮음
적합한 상황 | 스키마 구조 변경, 도메인 모델 변경 | DB 인프라 이전, 리전 이전
현재 프로젝트 적합성 | ❌ | ⭕


<!-- notionvc: 5b103dd3-8b3a-41b2-b6f8-bba889ca2fc3 --><!--EndFragment-->
</body>
</html>

<hr>
<h2>4. 요구사항과 성공 기준</h2>
<h3>무중단(OR 최소 다운타임) 요구사항</h3>
<ul>
<li>서비스 운영 중 DB 쓰기 지속</li>
<li>사용자 요청 중단 없이 전환</li>
<li>데이터 유실, 정합성 문제 최소화</li>
</ul>
<h3>성공 기준</h3>
<ul>
<li>DMS Full Load 완료</li>
<li>낮은 CDC 복제 지연(Lag), 거의 0에 근접</li>
<li>컷오버 이후:
<ul>
<li>앱 주요 API 정상</li>
<li>주요 테이블 row count/샘플 데이터 일치</li>
<li>쓰기/읽기 트랜잭션 이상 없음</li>
</ul>
</li>
<li>일정 기간 관찰 후 기존 DB 종료 가능</li>
</ul>
<hr>
<h2>5. 전체 아키텍처 / 흐름</h2>
<h3>구성 요소</h3>
<ul>
<li>Source DB: EC2 MySQL</li>
<li>Target DB: Amazon RDS MySQL</li>
<li>DMS Replication Instance</li>
<li>CDC 로그(binlog)</li>
</ul>
<h3>흐름도</h3>
<pre><code>[Users]
   |
[CloudFront/ALB]
   |
[App Servers (Blue/Green)]
   |
   +--&gt; (현재) Source DB (EC2 MySQL)
   |
   +--&gt; (전환 후) Target DB (RDS MySQL)

[DMSReplication Instance]
   Source DB  ==&gt; (FullLoad + CDC) ==&gt; Target DB
</code></pre>
<hr>
<h2>6. 핵심 설계 결정</h2>
<h2>6.1 스키마는 먼저, 데이터는 DMS</h2>
<h3>왜 스키마를 먼저 넣나?</h3>
<ul>
<li>DMS가 테이블을 최소 생성 할 수는 있지만 운영 정답 스키마를 완벽히 재현한다고 보장하기 어려움</li>
<li>초기 1회 목적은 정확한 스키마 복제가 최우선 → <strong>schema-only dump</strong>가 가장 직접적</li>
</ul>
<h3>스키마 이관 방식</h3>
<ul>
<li>schema-only dump → RDS 적용
<ul>
<li>장점
<ul>
<li>운영 DB 스키마를 있는 그대로 복제</li>
</ul>
</li>
<li>위험
<ul>
<li>운영 DB가 이미 drift(문서화/이력과 불일치) 되어 있더라도 그대로 따라간다</li>
<li>하지만 이번 목표에선 오히려 안전 → 현 운영 기준이 정답</li>
</ul>
</li>
</ul>
</li>
</ul>
<h3>Flyway/Liquibase 위치 (선택)</h3>
<ul>
<li>이번 이전 자체에는 필수는 아님</li>
<li>다만 컷오버 이후부터는
<ul>
<li>
<p>dev/prod 스키마 이력 관리 필요 (V3에서도 별도의 DB서버로의 마이그레이션이 있을지 미정)</p>
</li>
<li>
<p><code>ddl-auto=create</code>와 충돌 제거 필요</p>
<p>→ 컷오버 이후 안정화 단계에서 도입 예정</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>6.2 컷오버는 배포 완료가 아니라 DMS 동기화 완료 기준</h2>
<h3>문제 시나리오</h3>
<ul>
<li>
<p>green 앱 준비 완료</p>
</li>
<li>
<p>DMS Full Load 아직 진행 중, 데이터가 많음</p>
</li>
<li>
<p>이때 DB endpoint를 바꾸면</p>
<p>→ RDS에 아직 없는 데이터가 존재하여 데이터가 사라진 것처럼 보임</p>
</li>
</ul>
<h3>결론</h3>
<ul>
<li>DB 컷오버는 DMS 상태가 기준</li>
<li>배포 자동화와 DB 컷오버는 분리 혹은  승인 단계로 연결</li>
</ul>
<hr>
<h2>6.3 CodeDeploy Blue/Green 연계 전략</h2>
<ul>
<li>CodeDeploy는 Green 앱의 헬스체크 성공까지는 자동화하기 좋음</li>
<li>하지만 CodeDeploy는 DMS lag를 알기 어려움</li>
<li>따라서 계획 중인 패턴:
<ul>
<li>앱 배포는 자동</li>
<li>트래픽 전환(AllowTraffic)은 수동 승인 / 별도 게이트</li>
<li>그 사이 DMS 상태 확인 후 컷오버 실행</li>
</ul>
</li>
</ul>
<hr>
<h2>7. 사전 조건</h2>
<h3>Source DB - EC2 MySQL</h3>
<ul>
<li>모든 테이블에 <strong>Primary Key</strong> 존재 (DMS CDC 안정성 핵심)</li>
<li><strong>binlog</strong> 활성화</li>
<li>binlog 보존 기간 충분히 확보 (Full Load 동안 CDC가 밀려도 따라잡을 수 있게)</li>
</ul>
<h3>Target DB - RDS</h3>
<ul>
<li>파라미터/문자셋/콜레이션 등 운영과 동일 또는 의도에 맞게 세팅</li>
<li>사용자/권한/네트워크(보안그룹) 구성 완료</li>
</ul>
<h3>DMS</h3>
<ul>
<li>Replication Instance 성능 적정
<ul>
<li>데이터 규모/변경량에 따라 상향 필요</li>
</ul>
</li>
<li>Endpoints/Task 설정 검증</li>
</ul>
<hr>
<h2>8. 단계별 런타임 마이그레이션</h2>
<h2>8.1 준비 단계</h2>
<ol>
<li>RDS 생성
<ul>
<li>엔진/버전, 스토리지, 파라미터 그룹, 서브넷 그룹, SG</li>
</ul>
</li>
<li>스키마 선 이관
<ul>
<li>Source에서 schema-only 덤프 생성</li>
<li>Target(RDS)에 적용</li>
<li>적용 후 기본 검증(테이블 수/인덱스/제약 등)</li>
</ul>
</li>
<li>DMS 설정
<ul>
<li>Source endpoint, Target endpoint</li>
<li>Replication instance</li>
<li>Task: Full Load + CDC</li>
</ul>
</li>
</ol>
<hr>
<h2>8.2 동기화 단계</h2>
<ol>
<li>Full Load 진행
<ul>
<li>대용량이면 오래 걸릴 수 있음 → 진행률 모니터링</li>
</ul>
</li>
<li>CDC 동작 확인
<ul>
<li>Full Load 중에도 변경분이 발생하므로 CDC가 같이 쌓임</li>
<li>Full Load 종료 후 CDC가 지연을 따라잡는지 확인</li>
</ul>
</li>
<li>검증
<ul>
<li>row count 비교(주요 테이블)</li>
<li>샘플 데이터 spot check</li>
<li>핵심 트랜잭션(가입/생성/수정 등) 시나리오 리허설 → 가능하면</li>
</ul>
</li>
</ol>
<hr>
<h2>8.3 컷오버 단계</h2>
<h3>컷오버 원칙</h3>
<ul>
<li>DMS lag 거의 0</li>
<li>가능하면 짧은 쓰기 차단으로 마지막 오차를 0에 가깝게 만들면 가장 안전
<ul>
<li>완전 무중단이 절대 요구가 아니라면 현실적 타협</li>
</ul>
</li>
</ul>
<h3>흐름</h3>
<ol>
<li>DMS lag 0 근접 확인</li>
<li>앱의 DB endpoint를 RDS로 스위칭 → 그린이 RDS를 바라보게</li>
<li>트래픽 전환</li>
</ol>
<hr>
<h2>8.4 안정화/종료 단계</h2>
<ul>
<li>컷오버 후 일정 기간(예: 24~72h) 모니터링</li>
<li>문제 없으면:
<ul>
<li>DMS 종료</li>
<li>Source DB를 read-only로 두고 보관(rollback 대비) → 이후 폐기</li>
</ul>
</li>
</ul>
<hr>
<h2>9. 리스크와 대응</h2>
<h3>9.1 Full Load 장기화</h3>
<ul>
<li>위험
<ul>
<li>데이터 미완료 상태에서 컷오버하면 데이터 누락처럼 보임</li>
</ul>
</li>
<li>대응
<ul>
<li>컷오버 조건을 <strong>DMS 완료 + lag 기준</strong>으로 강제</li>
</ul>
</li>
</ul>
<h3>9.2 PK 미존재/CDC 불안정</h3>
<ul>
<li>위험
<ul>
<li>변경 추적 누락/충돌/테이블별 실패</li>
</ul>
</li>
<li>대응
<ul>
<li>사전 점검에서 PK 보완 → 필수</li>
</ul>
</li>
</ul>
<h3>9.3 스키마 차이(인덱스/제약/문자셋)</h3>
<ul>
<li>위험
<ul>
<li>성능/오류/정합성 문제</li>
</ul>
</li>
<li>대응
<ul>
<li>schema-only dump로 운영 스키마 그대로를 우선 복제</li>
</ul>
</li>
</ul>
<h3>9.4 롤백</h3>
<ul>
<li>원칙: 컷오버 후 문제가 크면
<ul>
<li>
<p>앱 endpoint를 Source로 되돌리는 앱 레벨 롤백은 가능</p>
</li>
<li>
<p>단, 컷오버 이후 RDS에만 쌓인 쓰기 데이터는 어떻게 할지 추가 정책 필요</p>
<p>→ 그래서 실무적으로는 컷오버 직전 짧은 쓰기 차단이 롤백 난이도를 크게 낮춘다고 함</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>10. 체크리스트</h2>
<h3>사전 점검</h3>
<ul>
<li>[ ]  모든 테이블 PK 존재</li>
<li>[ ]  binlog 활성화 및 보존기간 충분</li>
<li>[ ]  RDS 파라미터/문자셋/콜레이션 확인</li>
<li>[ ]  schema-only dump 적용 결과 검증</li>
<li>[ ]  DMS Full Load + CDC 설정/권한/네트워크 OK</li>
</ul>
<h3>컷오버 전</h3>
<ul>
<li>[ ]  Full Load 완료</li>
<li>[ ]  CDC lag 거의 0</li>
<li>[ ]  주요 테이블 count/샘플 검증</li>
</ul>
<h3>컷오버 후</h3>
<ul>
<li>[ ]  핵심 API 시나리오 OK</li>
<li>[ ]  에러율/지연/DB 커넥션/락/슬로우쿼리 모니터링</li>
<li>[ ]  일정 기간 관찰 후 Source 종료 계획 수립</li>
</ul>
<hr>
<h2>11. 결론</h2>
<ul>
<li>
<p>이번 목표는 스키마 리팩토링이 아니라 DB 인프라 이전(EC2→RDS)이므로 Dual Write는 불필요한 복잡도로 제외한다.</p>

</li>
<li>
<p>데이터는 런타임 변경분을 따라잡아야 하므로 DMS가 적합</p>
</li>
<li>
<p>스키마는 정확히 현재 버젼 스키마를 재현하는 것이 최우선이므로 schema-only dump 기반을 채택 </p>
</li>
<li>
<p>Blue/Green 배포는 애플리케이션 준비 자동화에 유리하지만, DB 컷오버는 DMS 동기화 상태가 기준이며 CodeDeploy가 대신 판단해주지 않는다.</p>
</li>
<li>
<p>따라서 배포 자동화 이후에 수동으로 승인하는 별도의 과정을 추가하는게 실용적이라는 판단</p>
</li>
</ul>
<!-- notionvc: 6c45b791-e8ce-4567-b44d-57ca949320f5 --><!--EndFragment-->
</body>
</html>