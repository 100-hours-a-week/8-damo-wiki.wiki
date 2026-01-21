작성일 : 2026년 1월 8일<br>
작성자 : [jerry.kim](https://github.com/KT20201224), [hayden.jeong](https://github.com/james0103)

---

## 목차
1. [서버 아키텍쳐 플로우차트](#1-서버-아키텍쳐-플로우차트)
2. [서버별 책임 및 기능](#2-서버별-책임-및-기능)
3. [서버별 구성 상세](#3-서버별-구성-상세)

---

## 1. 서버 아키텍쳐 플로우차트

```mermaid
flowchart LR
	A("회식 장소 추천 서버")
	B("개인 특성 분석 서버")
	C("영수증 검증 서버")
	
	BE("백엔드 서버")
	DB["mongoDB<br>(READ ONLY)"]@{ shape: cyl, label: "mongoDB" }
	
	subgraph AI[AI 서버]
		A
		B
		C
	end
	
	A <--> BE
	B <--> BE
	C <--> BE
	
	DB <--> A
	DB <--> B

```

---

## 2. 서버별 책임 및 기능

모듈 경로 | 역할 | 상세 기능 | 분리 근거
-- | -- | -- | --
api/{version}/recommendations | 회식 장소 추천 | • 회식 확정시 장소 추천(최대 50개)<br>• 참석자 데이터 기반 | • 비즈니스 로직 분리<br>• API 버전 관리 용이
api/{version}/classify | 개인 특성 분석 | • 서비스 사용자 데이터를 가입시 분석<br>• 추천 서비스의 고도화를 위한 사용자 DB 갱신(Update) | • 비즈니스 로직 분리<br>• 스케쥴링 관리 가능
api/{version}/validation-receipt | 영수증 검증 | • 영수증 사진과 실제 방문한 장소의 유효 매칭 검증<br>• 이미지 분류 | • 비즈니스 로직 분리<br>• 테스트 용이성 증대

---

## 3. 서버별 구성 상세

미정

---

# Restaurant Service - AI Backend

LangGraph 기반의 멀티 기능 AI 백엔드 서비스입니다.

## 프로젝트 구조

```
project-root/
├── src/               # 소스 코드
├── tests/            # 테스트 코드
├── docs/             # 문서
├── scripts/          # 유틸리티 스크립트
└── ...
```

## 아키텍처 설계

### Source Code Structure (`src/`)

```
src/
├── features/                           # 기능별 독립 모듈
│   ├── recommendation/                 # 추천 시스템
│   │   ├── api/                       # REST API 엔드포인트
│   │   │   ├── routes.py
│   │   │   └── dependencies.py
│   │   │
│   │   ├── filtering/                 # 식당 필터링 모듈
│   │   │   ├── agents/
│   │   │   │   └── restaurant_filter_agent.py
│   │   │   ├── services/
│   │   │   │   ├── filtering_service.py
│   │   │   │   └── history_service.py
│   │   │   ├── repositories/
│   │   │   │   ├── restaurant_repository.py
│   │   │   └── models/
│   │   │       ├── domain.py
│   │   │       └── schemas.py
│   │   │
│   │   ├── persona/                   # 페르소나 생성 및 관리
│   │   │   ├── agents/
│   │   │   │   └── persona_generate_agent.py
│   │   │   ├── services/
│   │   │   │   ├── persona_service.py
│   │   │   │   └── review_analysis_service.py
│   │   │   ├── repositories/
│   │   │   │   ├── persona_repository.py
│   │   │   ├── events/                # 이벤트 핸들러
│   │   │   │   ├── handlers.py
│   │   │   │   └── listeners.py
│   │   │   └── models/
│   │   │       ├── domain.py
│   │   │       └── schemas.py
│   │   │
│   │   ├── discussion/                # 토론 시스템
│   │   │   ├── agents/
│   │   │   │   ├── persona_agent.py
│   │   │   │   └── mediator_agent.py
│   │   │   ├── graphs/
│   │   │   │   ├── discussion_graph.py
│   │   │   │   ├── nodes/
│   │   │   │   │   ├── opinion_collector.py
│   │   │   │   │   ├── mediator_evaluator.py
│   │   │   │   │   └── consensus_checker.py
│   │   │   │   └── states/
│   │   │   │       └── discussion_state.py
│   │   │   ├── services/
│   │   │   │   ├── discussion_service.py
│   │   │   │   └── consensus_service.py
│   │   │   └── models/
│   │   │       ├── domain.py
│   │   │       └── schemas.py
│   │   │
│   │   ├── analysis/                  # 새로고침 사유 분석
│   │   │   ├── agents/
│   │   │   │   └── analyze_agent.py
│   │   │   ├── services/
│   │   │   │   ├── group_analysis_service.py
│   │   │   │   ├── individual_analysis_service.py
│   │   │   │   └── filter_analysis_service.py
│   │   │   └── models/
│   │   │       ├── domain.py
│   │   │       └── schemas.py
│   │   │
│   │   ├── graphs/                    # 전체 추천 워크플로우
│   │   │   ├── recommendation_graph.py
│   │   │   ├── nodes/
│   │   │   │   ├── filtering_node.py
│   │   │   │   ├── discussion_node.py
│   │   │   │   ├── analysis_node.py
│   │   │   │   └── result_generator.py
│   │   │   └── states/
│   │   │       └── recommendation_state.py
│   │   │
│   │   └── models/                    # 공통 모델
│   │       ├── domain.py
│   │       └── schemas.py
│   │
│   └── ocr/                           # OCR 파이프라인
│       ├── api/
│       │   ├── routes.py
│       │   └── dependencies.py
│       │
│       ├── verification/              # 영수증 검증
│       │   ├── agents/
│       │   │   └── receipt_validator_agent.py
│       │   ├── services/
│       │   │   └── verification_service.py
│       │   └── models/
│       │       ├── domain.py
│       │       └── schemas.py
│       │
│       ├── extraction/                # OCR 텍스트 추출
│       │   ├── services/
│       │   │   ├── ocr_service.py
│       │   │   └── image_preprocessing_service.py
│       │   ├── tools/
│       │   │   └── vision_api.py
│       │   └── models/
│       │       ├── domain.py
│       │       └── schemas.py
│       │
│       ├── normalization/             # 데이터 정형화
│       │   ├── agents/
│       │   │   └── normalization_agent.py
│       │   ├── services/
│       │   │   ├── data_normalization_service.py
│       │   │   └── validation_service.py
│       │   ├── repositories/
│       │   │   └── visit_repository.py
│       │   └── models/
│       │       ├── domain.py
│       │       └── schemas.py
│       │
│       ├── graphs/                    # OCR 워크플로우
│       │   ├── ocr_graph.py
│       │   ├── nodes/
│       │   │   ├── verification_node.py
│       │   │   ├── extraction_node.py
│       │   │   └── normalization_node.py
│       │   └── states/
│       │       └── ocr_state.py
│       │
│       └── models/                    # 공통 모델
│           ├── domain.py
│           └── schemas.py
│
├── shared/                            # 공통 모듈
│   ├── llm/                          # LLM 공통
│   │   ├── providers/                # LLM 프로바이더
│   │   │   ├── base_provider.py
│   │   │   ├── openai_provider.py
│   │   │   └── anthropic_provider.py
│   │   ├── chains/                   # 공통 재사용 체인
│   │   │   ├── base_chain.py
│   │   │   └── structured_output_chain.py
│   │   └── prompts/                  # 공통 프롬프트 템플릿
│   │       ├── base_prompts.py
│   │       └── system_prompts.py
│   │
│   ├── agents/                       # Agent 기본 클래스
│   │   ├── base_agent.py
│   │   └── agent_factory.py
│   │
│   ├── database/                     # 데이터베이스
│   │   ├── base.py
│   │   ├── session.py
│   │   └── models/                   # DB 모델
│   │       ├── restaurant.py
│   │       ├── persona.py
│   │       └── visit_verification.py
│   │
│   ├── events/                       # 이벤트 시스템
│   │   ├── event_bus.py
│   │   ├── event_types.py
│   │   └── handlers/
│   │       └── base_handler.py
│   │
│   ├── cache/                        # 캐시
│   │   ├── redis_client.py
│   │   └── cache_decorator.py
│   │
│   ├── utils/                        # 유틸리티
│   │   ├── datetime_utils.py
│   │   ├── string_utils.py
│   │   └── validation_utils.py
│   │
│   └── exceptions.py                 # 공통 예외
│
├── core/                             # 앱 전체 설정
│   ├── config.py                     # 환경 변수 및 설정
│   ├── logging.py                    # 로깅 설정
│   ├── security.py                   # 인증/권한
│   └── dependencies.py               # FastAPI 의존성 주입
│
└── main.py                           # FastAPI 진입점
```

### Test Structure (`tests/`)

```
tests/
├── unit/                                      # 단위 테스트
│   ├── features/
│   │   ├── recommendation/
│   │   │   ├── filtering/
│   │   │   │   ├── agents/
│   │   │   │   │   └── test_restaurant_filter_agent.py
│   │   │   │   ├── services/
│   │   │   │   │   ├── test_filtering_service.py
│   │   │   │   │   └── test_history_service.py
│   │   │   │   └── repositories/
│   │   │   │       ├── test_restaurant_repository.py
│   │   │   │       └── test_visit_history_repository.py
│   │   │   │
│   │   │   ├── persona/
│   │   │   │   ├── agents/
│   │   │   │   │   └── test_persona_generate_agent.py
│   │   │   │   ├── services/
│   │   │   │   │   ├── test_persona_service.py
│   │   │   │   │   └── test_review_analysis_service.py
│   │   │   │   ├── repositories/
│   │   │   │   │   ├── test_persona_repository.py
│   │   │   │   │   ├── test_user_repository.py
│   │   │   │   │   └── test_review_repository.py
│   │   │   │   └── events/
│   │   │   │       ├── test_handlers.py
│   │   │   │       └── test_listeners.py
│   │   │   │
│   │   │   ├── discussion/
│   │   │   │   ├── agents/
│   │   │   │   │   ├── test_persona_agent.py
│   │   │   │   │   └── test_mediator_agent.py
│   │   │   │   ├── graphs/
│   │   │   │   │   └── nodes/
│   │   │   │   │       ├── test_opinion_collector.py
│   │   │   │   │       ├── test_mediator_evaluator.py
│   │   │   │   │       └── test_consensus_checker.py
│   │   │   │   └── services/
│   │   │   │       ├── test_discussion_service.py
│   │   │   │       └── test_consensus_service.py
│   │   │   │
│   │   │   ├── analysis/
│   │   │   │   ├── agents/
│   │   │   │   │   └── test_analyze_agent.py
│   │   │   │   └── services/
│   │   │   │       ├── test_group_analysis_service.py
│   │   │   │       ├── test_individual_analysis_service.py
│   │   │   │       └── test_filter_analysis_service.py
│   │   │   │
│   │   │   └── graphs/
│   │   │       └── nodes/
│   │   │           ├── test_filtering_node.py
│   │   │           ├── test_discussion_node.py
│   │   │           ├── test_analysis_node.py
│   │   │           └── test_result_generator.py
│   │   │
│   │   └── ocr/
│   │       ├── verification/
│   │       │   ├── agents/
│   │       │   │   └── test_receipt_validator_agent.py
│   │       │   └── services/
│   │       │       └── test_verification_service.py
│   │       │
│   │       ├── extraction/
│   │       │   ├── services/
│   │       │   │   ├── test_ocr_service.py
│   │       │   │   └── test_image_preprocessing_service.py
│   │       │   └── tools/
│   │       │       └── test_vision_api.py
│   │       │
│   │       ├── normalization/
│   │       │   ├── agents/
│   │       │   │   └── test_normalization_agent.py
│   │       │   ├── services/
│   │       │   │   ├── test_data_normalization_service.py
│   │       │   │   └── test_validation_service.py
│   │       │   └── repositories/
│   │       │       └── test_visit_repository.py
│   │       │
│   │       └── graphs/
│   │           └── nodes/
│   │               ├── test_verification_node.py
│   │               ├── test_extraction_node.py
│   │               └── test_normalization_node.py
│   │
│   └── shared/
│       ├── llm/
│       │   ├── providers/
│       │   │   ├── test_base_provider.py
│       │   │   ├── test_openai_provider.py
│       │   │   └── test_anthropic_provider.py
│       │   └── chains/
│       │       ├── test_base_chain.py
│       │       └── test_structured_output_chain.py
│       │
│       ├── agents/
│       │   ├── test_base_agent.py
│       │   └── test_agent_factory.py
│       │
│       ├── database/
│       │   ├── test_session.py
│       │   └── models/
│       │       ├── test_restaurant.py
│       │       ├── test_visit_history.py
│       │       ├── test_user.py
│       │       ├── test_review.py
│       │       ├── test_persona.py
│       │       └── test_visit_verification.py
│       │
│       ├── events/
│       │   ├── test_event_bus.py
│       │   └── handlers/
│       │       └── test_base_handler.py
│       │
│       ├── cache/
│       │   ├── test_redis_client.py
│       │   └── test_cache_decorator.py
│       │
│       └── utils/
│           ├── test_datetime_utils.py
│           ├── test_string_utils.py
│           └── test_validation_utils.py
│
├── integration/                               # 통합 테스트
│   ├── features/
│   │   ├── recommendation/
│   │   │   ├── test_filtering_flow.py         # 필터링 전체 흐름
│   │   │   ├── test_persona_flow.py           # 페르소나 생성 흐름
│   │   │   ├── test_discussion_flow.py        # 토론 전체 흐름
│   │   │   ├── test_analysis_flow.py          # 분석 전체 흐름
│   │   │   ├── test_recommendation_graph.py   # 그래프 통합
│   │   │   ├── test_api_endpoints.py          # API 통합
│   │   │   └── test_event_driven_persona.py   # 이벤트 기반 페르소나 생성
│   │   │
│   │   └── ocr/
│   │       ├── test_verification_flow.py
│   │       ├── test_extraction_flow.py
│   │       ├── test_normalization_flow.py
│   │       ├── test_ocr_graph.py
│   │       └── test_api_endpoints.py
│   │
│   ├── shared/
│   │   ├── test_database_integration.py
│   │   ├── test_cache_integration.py
│   │   └── test_event_bus_integration.py
│   │
│   └── cross_feature/
│       └── test_recommendation_ocr_integration.py
│
├── e2e/                                       # E2E 테스트
│   ├── test_recommendation_user_journey.py
│   │   # 시나리오: 회식 장소 추천 → 투표 → 재추천 → 최종 선택
│   │
│   ├── test_ocr_user_journey.py
│   │   # 시나리오: 영수증 촬영 → OCR → 방문 인증
│   │
│   ├── test_full_cycle.py
│   │   # 시나리오: 추천 → 선택 → 방문 → 인증 → 리뷰 → 페르소나 갱신
│   │
│   └── test_refresh_cycle.py
│       # 시나리오: 추천 → 새로고침 → 재추천
│
├── performance/                               # 성능 테스트
│   ├── test_filtering_performance.py
│   ├── test_discussion_performance.py
│   ├── test_ocr_performance.py
│   └── test_load.py
│
├── fixtures/                                  # 공통 Fixture
│   ├── recommendation_fixtures.py
│   │   # filtering, persona, discussion, analysis 관련 fixture
│   │
│   ├── ocr_fixtures.py
│   │   # verification, extraction, normalization 관련 fixture
│   │
│   ├── database_fixtures.py
│   │   # DB 모델별 fixture
│   │
│   ├── agent_fixtures.py
│   │   # 각종 Agent mock fixture
│   │
│   ├── event_fixtures.py
│   │   # 이벤트 관련 fixture
│   │
│   └── llm_fixtures.py
│       # LLM mock fixture
│
├── data/                                      # 테스트 데이터
│   ├── mock_data/
│   │   ├── restaurants.py
│   │   ├── users.py
│   │   ├── reviews.py
│   │   ├── personas.py
│   │   └── visit_history.py
│   │
│   ├── sample_responses/
│   │   ├── filtering_responses.json
│   │   ├── discussion_responses.json
│   │   ├── analysis_responses.json
│   │   └── ocr_responses.json
│   │
│   └── test_images/
│       ├── valid_receipts/
│       │   ├── receipt1.jpg
│       │   ├── receipt2.png
│       │   └── receipt3.jpg
│       │
│       └── invalid_receipts/
│           ├── blurry.jpg
│           ├── not_receipt.jpg
│           └── damaged.png
│
├── conftest.py                                # pytest 전역 설정
└── pytest.ini                                 # pytest 설정 파일
```


### 테스트 피라미드

```
           ┌──────────────┐
           │  E2E Tests   │  ← 전체 시스템 
           └──────────────┘
          ┌────────────────┐
          │  Integration   │   ← 컴포넌트 통합 (중간)
          │  Tests         │      
          └────────────────┘
        ┌──────────────────┐
        │   Unit Tests     │    ← 개별 단위 (다수, 빠름)     
        └──────────────────┘      Agent, Service, Repository
```

##  설계 원칙

### 1. 관심사의 분리 (Separation of Concerns)

각 계층은 명확한 책임을 가지며, 계층 간 의존성은 단방향입니다.

```
API Layer (HTTP 처리)
    ↓
Graph Layer (워크플로우 오케스트레이션)
    ↓
Agent Layer (AI 에이전트)
    ↓
Service Layer (비즈니스 로직)
    ↓
Repository Layer (데이터 액세스)
    ↓
Database/External APIs
```

### 2. 기능별 모듈화 (Feature-based Modularity)

- 각 기능은 독립적으로 개발/배포/테스트 가능
- 기능 내부는 하위 모듈로 세분화
    - `recommendation/` → `filtering/`, `persona/`, `discussion/`, `analysis/`
    - `ocr/` → `verification/`, `extraction/`, `normalization/`
- 기능 간 결합도 최소화, 공통 모듈은 `shared/`에 위치

### 3. Agent 중심 설계

모든 AI 로직은 Agent로 캡슐화:

- **RestaurantFilterAgent**: 식당 필터링
- **PersonaGenerateAgent**: 페르소나 생성
- **PersonaAgent**: 토론 참가자
- **MediatorAgent**: 토론 중재
- **AnalyzeAgent**: 새로고침 사유 분석
- **ReceiptValidatorAgent**: 영수증 검증
- **NormalizationAgent**: 데이터 정형화

각 Agent는 `shared/agents/base_agent.py`를 상속하여 일관된 인터페이스 제공

### 4. 이벤트 기반 아키텍처 (Event-Driven Architecture)

페르소나 생성은 이벤트 기반으로 동작:

```python
# 리뷰 작성 시
event_bus.publish(
    event_type="REVIEW_CREATED",
    data={"user_id": user_id, "review_id": review_id}
)

# 회원 정보 수정 시
event_bus.publish(
    event_type="USER_UPDATED",
    data={"user_id": user_id, "fields": updated_fields}
)

# PersonaEventHandler가 이벤트 수신 후 페르소나 재생성
```

### 5. 의존성 방향 (Dependency Direction)

```
┌─────────────────────────────────────────────────┐
│                                                 │
│  API → Graphs → Agents → Services →            │
│                   ↓                             │
│              Repositories → Database            │
│                                                 │
│           모든 계층 ↓                           │
│         Shared Modules                          │
│    (llm, agents, database, events, utils)       │
│                                                 │
└─────────────────────────────────────────────────┘
```

### 6. 확장성 (Scalability)

#### 새로운 기능 추가

```
features/
└── new_feature/        # 새 기능 폴더 생성
    ├── api/
    ├── graphs/
    ├── agents/
    ├── services/
    ├── repositories/
    └── models/
```

#### 새로운 LLM 프로바이더 추가

```
shared/llm/providers/
├── base_provider.py
├── openai_provider.py
├── anthropic_provider.py
└── new_provider.py     # 새 프로바이더 추가
```

#### 마이크로서비스 전환

각 feature를 독립 서비스로 분리 가능:

- `recommendation-service`
- `ocr-service`
- 공통 모듈은 별도 라이브러리로 배포

### 7. 테스트 주도 개발 (TDD)

```
1. 🔴 Red: 실패하는 테스트 작성
    ↓
2. 🟢 Green: 테스트를 통과하는 최소 코드 작성
    ↓
3. 🔵 Refactor: 코드 개선 및 정리
    ↓
   반복