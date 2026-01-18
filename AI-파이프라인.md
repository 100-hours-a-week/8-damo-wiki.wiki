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


# LangGraph를 사용하는 이유

랭체인(LangChain)은 체인(Chain) 기반의 순차적 워크 플로우를 하나의 파이프라인처럼 연결할 수 있게 하는 프레임워크이다. 하지만, 회식 장소 추천 시스템은 단순히 Input -> Output의 단방향 흐름이 아니라 , 내부적으로 복잡한 과정이 포함된 multi-agent 시스템입니다. 따라서 랭체인으로는 복잡한 상태나 흐름을 구현하는데 한계가 명확히 존재합니다. 다모(Damo) 프로젝트에서LangGraph를 선택한 이유는 다음과 같습니다.

#### 1. 복잡한 흐름 관리
랭체인은 A -> B -> C 형태의 순차적인 체인 구조에 적합하지만, 현재 프로젝트는 조건부 분기, 루프, 병렬 처리를 필요로합니다. 이러한 비선형적 흐름에는 랭그래프를 활용해야 상태 전이 표현이 쉬워집니다.

#### 2. 상태 관리
랭그래프는 상태를 명시적으로 관리합니다. 다양한 상태들을 추적하면서 다음 행동을 결정할 수 있습니다.

#### 3. 동적인 에이전트
중앙 중재자를 두고 예산, 페르소나들의 조건을 합의하는 과정은 단순 랭체인만으로는 구현하기가 어렵습니다.

# LangSmith & Langfuse

LangSmith는 LangChain 생태계에서 제공하는 공식적인 시각화 플랫폼입니다. 클라우드 기반 SaaS로 다음과 같은 특징을 지닙니다.
LangSmith 특징:
- Tracing : 토큰 사용량, latency, error를 추적하여 시각적으로 보여줍니다.
- Testing : 테스트 케이스를 관리하고, 버전별 성능 비교가 가능합니다.
- Evaluation : Correctness, Relevance 등 내장된 평가 시스템이 존재합니다.

가장 큰 장점은 설정이 간편하고, 강력한 시각화를 지원한다는 것입니다. 하지만 무료 티어에서는 다음과 같은 제약이 존재합니다.
- 5,000 traces/month 
- 1 user 
- 7일 데이터 보관

반면 Langfuse는 오픈 소스 프레임워크로 셀프 호스팅 LLM observability입니다. LangChain과 LangGraph 모두 지원합니다. 오픈 소스이기 때문에 커스터마이징이 자유롭고, 데이터 관리를 프로젝트 내부적으로 진행하기에 개인 알러지 정보 같은 민감한 정보들을 직접 컨트롤한다는 장점이 존재합니다.
