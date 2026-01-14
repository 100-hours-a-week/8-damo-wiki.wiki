작성일 : 2026년 1월 13일<br>
작성자 : [jerry.kim](https://github.com/KT20201224), [hayden.jeong](https://github.com/james0103)

---

# 회식 장소 추천 시스템 파이프라인

```mermaid

flowchart TD

	Start([Start])
	DF([distance_filter<br/>위치 기반 1차 필터링])
	AF([allergy_filter<br/>알러지 기반 2차 필터링])
	MR([menu_recommend<br/>메뉴 구성 제안])
	PR([persona_rating<br/>페르소나 레이팅])
	R([recommend<br/>추천 데이터 생성])
	End([End])
	DB[(personaDB)]
	MP([make_persona<br/>페르소나 데이터가 없을 시])
	UP([update_persona<br/>페르소나 업데이트])

	Start --> DF
	DF --> AF
	AF --> PR
	DB -- latest --> PR
	DB -- outdated --> UP
	DB -- none --> MP
	UP --> PR
	MP --> PR
	AF --> MR
	PR --> R
	MR --> R
	R --> End
	
	style MP fill:#0000FF
        style UP fill:#0000FF
        style MR fill:#0000FF
        style PR fill:#0000FF

	
```

# 회식장소 방문 인증 OCR 파이프라인

```mermaid
flowchart TD

	Start([Start])
	End([End])
	IR([is_receipt<br/>영수증 검증])
	OCR([ocr_module<br/>OCR 모듈])
	DP([data_preprocessing<br/>OCR 데이터 정형화])
	TF([tf_comparsion])
	DB[(방문DB)]
	
	Start --> IR
	IR -- true --> OCR
	IR -- false --> End
	OCR --> DP
	DP --> TF
	TF -- true --> DB
	TF --> End
	
	style IR fill:#0000FF
	style OCR fill:#0000FF
	style DP fill:#0000FF

   
```

# 개인 특성 텍스트 분석 파이프라인
```mermaid
flowchart TD
	Start([start])
	End([end])
	DS([data_structing<br/>텍스트 데이터 정형화])
	VB([validate<br/>데이터 검증])
	DB[(UserDB)]
	
	Start --> DS
	DS --> VB
	VB -- true --> DB
	VB -- false --> Start
	VB -- true --> End

	style DS fill:#0000FF
	style VB fill:#0000FF
	
```

# 사용할 모델, 도구, 프레임워크 선택 이유와 기대효과

### 1. 파이프라인 프레임워크: LangGraph

회식 장소 추천은 복잡한 의사결정 프로세스입니다.
- 각 참석자의 선호도 분석
- 위치 기반 후보 검색
- 알러지 안전성 검증
- 개별 투표 및 집계
- 예산 최적화

이는 단일 호출이 아닌 여러 단계의 파이프라인이 필요하며, 각 단계는 서로 다른 도구와 LLM 호출을 요구합니다. LangGraph는 이러한 복잡한 워크플로우를 그래프 구조로 명시적으로 표현하고 관리할 수 있도록 설계되었습니다.

순수 Python이나 LangChain으로 이를 구현하면 순차 실행이 강제되거나, 병렬 처리를 위한 복잡한 코드를 직접 작성해야 합니다. LangGraph는 Node(각 단계)와 Edge(의존성 관계)를 정의하는 것만으로 자동으로 실행 순서를 최적화하고 병렬 가능한 부분을 식별합니다.

#### 병렬 실행의 자동화
시스템의 가장 큰 병목은 멀티 에이전트 투표 단계입니다. 10명의 페르소나가 각각 독립적으로 판단하므로, 이론적으로는 완전히 병렬 실행 가능합니다. 하지만 순수 Python에서 asyncio와 concurrent.futures를 사용한 병렬 처리는 복잡도가 높고 에러 처리가 어렵습니다.

LangGraph는 노드 간 의존성을 분석하여 자동으로 병렬 실행 가능한 부분을 식별합니다. "페르소나 생성"과 "위치 필터링"은 서로 독립적이므로 동시 실행되고, "알러지 필터링" 이후의 "투표"와 "메뉴 구성"도 자동으로 병렬 처리됩니다. 개발자는 단지 의존성만 명시하면 되고, 실행 최적화는 프레임워크가 담당합니다.

#### 타입 안전 상태 관리

복잡한 파이프라인에서 각 단계의 출력이 다음 단계의 입력으로 전달되는 과정에서 상태 관리는 매우 중요합니다. LangGraph의 TypedDict 기반 상태 정의는 컴파일 타임에 타입 오류를 잡아내고, IDE의 자동완성을 지원하며, 각 노드가 어떤 데이터를 읽고 쓰는지 명확히 문서화합니다.
특히 병렬 노드들의 결과를 병합할 때 Annotated[Dict, operator.add] 같은 타입 힌트를 통해 자동 병합 전략을 지정할 수 있어, 10개의 페르소나 투표 결과를 하나의 딕셔너리로 자동 통합하는 로직을 별도로 작성할 필요가 없습니다.

#### 동적 파이프라인 구성

참석자 수는 회식마다 다릅니다. 5명일 수도 있고 50명일 수도 있습니다. LangGraph는 런타임에 동적으로 노드를 추가할 수 있어, 참석자 수에 맞춰 투표 노드를 자동 생성할 수 있습니다. 정적 파이프라인 정의만 지원하는 LangChain과 달리, LangGraph는 이러한 유연성을 제공합니다.

#### 기대효과

개발 생산성 향상
순수 Python으로 동일한 파이프라인을 구현하면 약 500줄의 코드가 필요하지만, LangGraph를 사용하면 순수 Python 파이프라인으로 구현했을때보다, 70%가량 코드가 줄어듭니다. 노드 함수는 각각 독립적이므로 단위 테스트가 용이하고, 새로운 필터링 단계를 추가하는 것도 기존 코드 수정 없이 3줄(노드 추가, 엣지 2개)만으로 가능합니다. 내부 추정으로는 개발 기간을 3주에서 1주로 단축할 수 있습니다.

#### 성능 최적화

병렬 실행을 통해 전체 추천 프로세스를 20초에서 5초로 단축할 수 있습니다. 이는 사용자 경험에 결정적인 차이를 만듭니다. 
5초 이내 응답은 "빠르다"고 느껴지지만, 15초 이상은 "느리다"고 인식되며 이탈률이 급격히 증가합니다. 특히 참석자가 많은 대규모 회식(30-50명)에서도 10초 이내 응답을 유지할 수 있어 실용성이 확보됩니다.
유지보수 용이성

그래프 구조로 정의된 파이프라인은 변경 영향도 파악이 쉽습니다. 예를 들어 알러지 필터링 로직을 개선해도 다른 노드에는 영향을 주지 않으며, 해당 노드의 입출력 인터페이스만 유지하면 됩니다. 6개월 후 "교통 편의성 평가" 단계를 추가하려 할 때, 기존 파이프라인을 이해하고 적절한 위치에 노드를 삽입하는 것이 직관적입니다.
