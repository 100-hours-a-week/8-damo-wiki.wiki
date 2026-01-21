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
├── features/                    # 기능별 독립 모듈
│   ├── recommendation/          # 추천 시스템
│   │   ├── api/                # REST API 엔드포인트
│   │   ├── chains/             # 재사용 가능한 체인
│   │   ├── graphs/             # LangGraph 워크플로우
│   │   │   ├── nodes/          # 그래프 노드 (처리 단위)
│   │   │   └── states/         # 상태 정의 (TypedDict)
│   │   ├── services/           # 비즈니스 로직
│   │   ├── repositories/       # 데이터 액세스 계층
│   │   ├── tools/              # LLM이 사용할 도구들
│   │   └── models/             # 데이터 모델
│   │       ├── domain.py       # 도메인 모델
│   │       └── schemas.py      # API 스키마 (Pydantic)
│   │
│   └── ocr/                    # OCR 파이프라인
│       ├── api/
│       ├── chains/
│       ├── graphs/
│       ├── services/
│       ├── repositories/
│       ├── tools/
│       └── models/
│
├── shared/                     # 공통 모듈
│   ├── llm/                    # LLM 공통
│   │   ├── providers/          # LLM 프로바이더 (OpenAI, Anthropic 등)
│   │   ├── chains/            # 공통 재사용 체인
│   │   └── prompts/            # 공통 프롬프트 템플릿
│   ├── database/               # 데이터베이스 연결 및 세션 관리
│   ├── cache/                  # Redis 등 캐시 클라이언트
│   ├── utils/                  # 유틸리티 함수들
│   └── exceptions.py           # 공통 예외 정의
│
├── core/                       # 앱 전체 설정
│   ├── config.py               # 환경 변수 및 설정 관리
│   ├── logging.py              # 로깅 설정
│   ├── security.py             # 인증/권한 관리
│   └── dependencies.py         # FastAPI 의존성 주입
│
└── main.py                     # FastAPI 진입점
```

#### Features (기능 모듈)

각 기능은 완전히 독립된 모듈로 구성되어 있으며, 필요시 마이크로서비스로 쉽게 분리할 수 있습니다.

** recommendation/ - 회식 추천 시스템**

주요 컴포넌트:
- `graphs/recommendation_graph.py`: 추천 워크플로우 정의
- `nodes/intent_analyzer.py`: 사용자 의도 분석 노드
- `nodes/restaurant_searcher.py`: 식당 검색 노드
- `nodes/recommendation_generator.py`: 추천 생성 노드
- `tools/restaurant_search.py`: 식당 검색 도구
- `tools/map_integration.py`: 지도 API 연동

** ocr/ - OCR 파이프라인**

주요 컴포넌트:
- `graphs/ocr_graph.py`: OCR 워크플로우 정의
- `nodes/image_preprocessor.py`: 이미지 전처리 노드
- `nodes/text_extractor.py`: 텍스트 추출 노드
- `nodes/result_validator.py`: 결과 검증 노드
- `tools/vision_api.py`: Vision API 연동

#### Shared (공통 모듈)

여러 기능에서 공통으로 사용하는 코드를 모아둔 레이어입니다.

주요 컴포넌트:
- `llm/providers/base_provider.py`: LLM 프로바이더 인터페이스
- `llm/providers/openai_provider.py`: OpenAI 연동
- `database/base.py`: SQLAlchemy Base 모델
- `database/session.py`: DB 세션 관리

#### Core (전역 설정)

애플리케이션 전체에 영향을 미치는 설정 및 초기화 코드입니다.

### Test Structure (`tests/`)

```
tests/
├── unit/                           # 단위 테스트 
│   ├── features/
│   │   ├── recommendation/
│   │   │   ├── graphs/
│   │   │   │   ├── nodes/
│   │   │   │   │   ├── test_intent_analyzer.py
│   │   │   │   │   ├── test_restaurant_searcher.py
│   │   │   │   │   └── test_recommendation_generator.py
│   │   │   │   └── states/
│   │   │   │       └── test_recommendation_state.py
│   │   │   ├── services/
│   │   │   │   ├── test_restaurant_service.py
│   │   │   │   └── test_scoring_service.py
│   │   │   ├── repositories/
│   │   │   │   └── test_restaurant_repository.py
│   │   │   ├── tools/
│   │   │   │   ├── test_restaurant_search.py
│   │   │   │   └── test_map_integration.py
│   │   │   └── models/
│   │   │       ├── test_domain.py
│   │   │       └── test_schemas.py
│   │   │
│   │   └── ocr/
│   │       ├── graphs/
│   │       │   └── nodes/
│   │       │       ├── test_image_preprocessor.py
│   │       │       ├── test_text_extractor.py
│   │       │       └── test_result_validator.py
│   │       ├── services/
│   │       ├── repositories/
│   │       └── tools/
│   │
│   └── shared/
│       ├── llm/
│       │   ├── providers/
│       │   │   ├── test_base_provider.py
│       │   │   ├── test_openai_provider.py
│       │   │   └── test_anthropic_provider.py
│       │   └── prompts/
│       ├── database/
│       ├── cache/
│       └── utils/
│
├── integration/                    # 통합 테스트 
│   ├── features/
│   │   ├── recommendation/
│   │   │   ├── test_recommendation_graph.py      # 그래프 전체 흐름
│   │   │   ├── test_api_endpoints.py             # API 통합
│   │   │   └── test_end_to_end_flow.py           # Feature 전체 흐름
│   │   │
│   │   └── ocr/
│   │       ├── test_ocr_graph.py
│   │       ├── test_api_endpoints.py
│   │       └── test_end_to_end_flow.py
│   │
│   ├── shared/
│   │   ├── test_database_integration.py
│   │   └── test_cache_integration.py
│   │
│   └── cross_feature/                            # 기능 간 통합
│       └── test_feature_interactions.py
│
├── e2e/                            # E2E 테스트 
│   ├── test_recommendation_user_journey.py       # 사용자 여정 테스트
│   ├── test_ocr_user_journey.py
│   └── test_full_system.py                       # 전체 시스템
│
├── performance/                    # 성능 테스트
│   ├── test_recommendation_performance.py
│   ├── test_ocr_performance.py
│   └── test_load.py
│
├── fixtures/                       # 공통 Fixture
│   ├── recommendation_fixtures.py
│   ├── ocr_fixtures.py
│   ├── database_fixtures.py
│   └── llm_fixtures.py
│
├── data/                           # 테스트 데이터
│   ├── mock_restaurants.py
│   ├── mock_images.py
│   ├── sample_responses.json
│   └── test_images/
│       ├── sample1.png
│       └── sample2.jpg
│
├── conftest.py                     # pytest 전역 설정
└── pytest.ini                      # pytest 설정 파일
```

#### 테스트 레이어 설명

** Unit Tests (단위 테스트)**
- **목적**: 개별 함수, 클래스, 메서드의 동작 검증
- **특징**: 
  - 외부 의존성은 Mock 처리
  - 실행 속도 빠름
  - 가장 많은 수의 테스트
- **테스트 대상**:
  - 각 노드 함수의 로직
  - 서비스 레이어의 비즈니스 로직
  - 리포지토리의 데이터 액세스
  - 유틸리티 함수
  - LLM 호출은 Mock 처리

** Integration Tests (통합 테스트)**
- **목적**: 여러 컴포넌트 간의 상호작용 검증
- **특징**:
  - 실제 DB 연결 (테스트 DB)
  - 일부 외부 서비스는 Mock
  - 중간 정도의 실행 속도
- **테스트 대상**:
  - LangGraph 노드 간 상태 전이
  - API → Graph → Service 흐름
  - 데이터베이스 연동
  - 캐시 동작

** E2E Tests (End-to-End 테스트)**
- **목적**: 실제 사용자 시나리오 검증
- **특징**:
  - 전체 시스템 통합
  - 실제 환경과 유사
  - 실행 속도 느림
  - 소수의 중요한 시나리오만
- **테스트 대상**:
  - 사용자 여정 (User Journey)
  - 전체 추천 플로우
  - 전체 OCR 파이프라인

** Performance Tests (성능 테스트)**
- **목적**: 성능 지표 측정 및 병목 지점 파악
- **테스트 대상**:
  - 응답 시간
  - 처리량 (Throughput)
  - 동시 요청 처리

#### 테스트 지원 파일

** fixtures/**
- 재사용 가능한 테스트 데이터 및 Mock 객체
- Feature별로 분리된 fixture 파일
- 공통 fixture (DB, LLM, API 클라이언트 등)

** data/**
- Mock 데이터 (레스토랑, 이미지 등)
- 샘플 응답 JSON
- 테스트용 이미지 파일

** conftest.py**
- pytest 전역 설정
- 모든 테스트에서 사용 가능한 fixture 정의
- 테스트 마커 설정

** pytest.ini**
- pytest 설정 파일
- 테스트 경로, 옵션, 마커 정의