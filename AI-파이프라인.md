최초 작성일 : 2026년 1월 13일<br>
수정일 : 2026년 1월 18일<br>
작성자 : [jerry.kim](https://github.com/KT20201224), [hayden.jeong](https://github.com/james0103)

---
# 회식 장소 추천 파이프라인 

## 전체 프로세스 요약


```mermaid
flowchart TB
  Start([start])
  RF[restaurant_filtering]
  MP[persona_manager]
  ID[iterative_discussion]
  AR[analyze_refresh]
  Recommend[recommend result]
  PDB[(PersonaDB)]
  DDB[(회식추천과정DB)]
  OK{추천 만족?}
  MaxCheck{반복 5회 초과?}
  FinalResult[최종 결과 제시]
  End([end])
  
  Start --> RF
  RF --> ID
  ID --> Recommend
  Recommend --> OK
  OK -- yes --> End
  OK -- no --> MaxCheck
  MaxCheck -- yes --> FinalResult --> End
  MaxCheck -- no --> AR
  AR --> MP & RF
  AR --> ID
  MP o--o PDB
  MP o--o DDB
  DDB o--o ID
  DDB o--o AR
  DDB o--o RF
```

---

## 주요 단계

### 1. `restaurant_filtering`: 토론을 진행할 식당 리스트를 1차적으로 선별하는 단계

```mermaid
graph LR
  Input["Input : <br/>1.회식 인원<br/>2.예산<br/>3.날짜"]
  Output["Output : 식당 List[]<br/>참가자 수 * 3<br/>Min : 10, Max : 50"]

  
    
  Input --> sub1

  subgraph sub1[restaurant_filtering]
    DB1[(식당 DB)]
    DB2[(회식 이력 DB)]
    RestaurantFilteringAgent["RestaurantFilterAgent"]
    DB1 o--o RestaurantFilteringAgent
    DB2 o--o RestaurantFilteringAgent
  end

  RestaurantFilteringAgent --> Output
```

### 수도코드

``` text
FUNCTION restaurant_filtering(members, budget, date)
    // 후보 수 결정
    candidate_count = members.length * 3
    candidate_count = CLAMP(candidate_count, 10, 30)
    
    // 데이터 수집
    restaurants = GET_ALL_RESTAURANTS FROM 식당DB
    visit_history = GET_VISIT_HISTORY(members) FROM 회식이력DB
    
    // 에이전트에게 선별 요청
    context = {
        members: members,
        budget: budget,
        date: date,
        restaurants: restaurants,
        visit_history: visit_history,
        target_count: candidate_count
    }
    
    candidate_list = AGENT_SELECT_RESTAURANTS(context)
    
    RETURN candidate_list
END FUNCTION
```
---

### 2. `make_persona`: 사용자 데이터에 따른 가상의 페르소나 에이전트를 생성

```mermaid
graph LR
	
	subgraph make_persona
		DB1[(사용자DB)]
		DB2[(리뷰 DB)]
		PersonaGenerateAgent
		
		DB1 o--o PersonaGenerateAgent
		DB2 o--o PersonaGenerateAgent
		
	end
	
	PersonaGenerateAgent --> DB3[(페르소나 DB)]
	
	DataUpdated --> make_persona
```

### 수도 코드
```text
event(리뷰 작성, 회원 정보 수정) 발생 시

FUNCTION make_persona(user_id)
    // 입력 데이터 수집
    user_info = GET 회원정보 FROM 회원정보DB WHERE id = user_id
    user_reviews = GET 리뷰목록 FROM 리뷰DB WHERE user_id = user_id
    
    // 페르소나 생성/갱신
    persona = CREATE_PERSONA(user_info, user_reviews)
    
    // 페르소나 저장
    SAVE persona TO 페르소나DB
    
    RETURN SUCCESS
END FUNCTION
```
---

### 3. `iterative_discussion`: 만들어진 페르소나 agent들이 대화를 통해 추천 식당 list를 선별
```mermaid
graph TD
  START([START]) --> MakeAgents[페르소나 Agent 생성]
  DB[(페르소나 DB)] o--o MakeAgents[페르소나 Agent 생성]
  
  MakeAgents --> Agent_1([Agent_1])
  MakeAgents --> Agent_2([Agent_2])
  MakeAgents --> Agent_3([Agent_3])
  MakeAgents --> Agent_N([Agent_N])
  
  Agent_1 --> IterativeDiscussion
  Agent_2 --> IterativeDiscussion
  Agent_3 --> IterativeDiscussion
  Agent_N --> IterativeDiscussion
  
  subgraph IterativeDiscussion[iterative_discussion]
    Discussion[토론 라운드] --> MediatorAgent([Mediator Agent])
    MediatorAgent --> CheckConsensus{합의 도달?}
    CheckConsensus -->|No| Feedback[피드백 생성]
    Feedback --> Discussion
  end
  
  CheckConsensus -->|Yes| FinalResult[Output<br/>추천 식당 5개]

```

### 수도 코드

```text
FUNCTION iterative_discussion(agents, candidates, max_rounds)
    discussion_history = []
    
    FOR round = 1 TO max_rounds DO
        // 토론 라운드
        opinions = COLLECT_OPINIONS(agents, candidates, discussion_history)
        UPDATE discussion_history WITH opinions
        
        // 중재 및 합의 확인
        mediator_result = MEDIATOR_EVALUATE(opinions, discussion_history)
        
        IF mediator_result.consensus THEN
            RETURN TOP_N(mediator_result.recommendations, 5)
        END IF
        
        // 피드백 전달
        BROADCAST_FEEDBACK(agents, mediator_result.feedback)
    END FOR
    
    // 합의 실패 시 강제 선택
    RETURN FORCE_SELECT_TOP_5(discussion_history)
END FUNCTION
```
---

### 4. `analyze_refresh`: 추천 새로고침 버튼을 눌렀을 때, 그 사유를 분석
```mermaid
graph TD

Input[Input:<br/>- refresh_reason<br/>- vote_result<br/>- participants]
AnalyzeAgent([AnalyzeAgent])

GroupAnalyze[GroupAnalyze]
IndividualAnalyze[IndividualAnalyze]
RestaurantFilterAnalyze[RestaurantFilterAnalyze]
Input --> AnalyzeAgent
subgraph analyze_reason
	AnalyzeAgent --> GroupAnalyze
	AnalyzeAgent --> IndividualAnalyze
	AnalyzeAgent --> RestaurantFilterAnalyze
	end

GroupAnalyze --> Mediator[Output: summary to Mediator]
IndividualAnalyze --> RefreshAgent[Output: summary to RefreshAgent]
RestaurantFilterAnalyze --> RestaurantFilterAgent[Output: summary to RestaurantFilterAgent]
```

### 수도 코드

```text
FUNCTION analyze_reason(refresh_reason, vote_result, participants)
    // AnalyzeAgent가 분석 수행
    analysis = ANALYZE_AGENT_CATEGORIZE(refresh_reason, vote_result, participants)
    
    outputs = {}
    
    // Group 분석
    IF analysis.needs_group_analysis THEN
        outputs["mediator"] = GROUP_ANALYZE(vote_result, participants)
    END IF
    
    // Individual 분석
    IF analysis.needs_individual_analysis THEN
        outputs["refresh_agent"] = INDIVIDUAL_ANALYZE(vote_result, participants, refresh_reason)
    END IF
    
    // Restaurant Filter 분석
    IF analysis.needs_filter_analysis THEN
        outputs["restaurant_filter_agent"] = RESTAURANT_FILTER_ANALYZE(vote_result, refresh_reason)
    END IF
    
    RETURN outputs
END FUNCTION
```

---

# 회식장소 방문 인증 OCR 파이프라인(시나리오 기반)

```mermaid
flowchart TD

	Start([Start])
	Success([End<br>Success])
	Failed([End<br>Failed])
	IR[is_receipt<br/>영수증 검증]
	OCR[ocr_module<br/>OCR 호출]
	DP[data_preprocessing<br/>데이터 정형화]
	TF[검증 확인]
	DB[방문DB 저장]
	
	Start --> IR
	IR -- true --> OCR
	IR -- false --> Failed
	OCR --> DP
	DP --> TF
	TF -- 정형화 가능 --> DB
	TF -- 정형화 불가능 --> Failed
        DB --> Success
	
	style IR fill:#0000FF
	style OCR fill:#0000FF
	style DP fill:#0000FF

   
```
# 모델 선정

## 스펙 구성
- GPU: NVIDIA L4 1개
- VRAM: 24GB (32GB 아님)
- 머신 타입: g2-standard-8
- vCPU: 8개
- 메모리: 32GB (시스템 RAM)

## 테스트 데이터셋 전략 (Test Dataset Strategy)
단순한 암기가 아닌 모델의 진정한 이해력을 검증하기 위해, **5가지 전략적 카테고리로 구성된 20개의 시나리오**를 설계했습니다.

| 카테고리 | 개수 | 설명 | 핵심 평가 지표 |
|----------|-------|-------------|------------------------|
| **1. 일반 케이스 (Normal)** | 3 | 명확하고 충돌 없는 단순한 입력. | `json_schema_compliance`, `field_coverage` (기본 동작 확인) |
| **2. 논리 & 모순 (Logic)** | 5 | 정보 간의 충돌이 있는 경우 (예: "갑각류 알레르기" vs "꽃게탕 선호"). | `consistency`, `classification_accuracy` (안전성 & 판단력) |
| **3. 모호함 & 창의성 (Ambiguity)** | 4 | "아무거나 좋아요", "힙한 감성" 등 주관적인 입력. | `extra_text_parsing`, `specificity` (사용자 의도 파악) |
| **4. 사회적 맥락 (Context)** | 4 | "상견례", "회식", "외국인 친구" 등 상황적 제약. | `discussion_readiness` (눈치 & 상황 판단) |
| **5. 제약 과부하 (Overload)** | 4 | 알레르기 5개 이상, 극도로 까다로운 조건. | `field_coverage` (메모리 용량 & 주의력) |

이 데이터셋은 3B-7B급 소형 모델과 GPT-4급 고성능 모델 사이의 **"지능 격차(Intelligence Gap)"**를 명확히 드러내도록 설계되었습니다.

## 평가 지표 상세 설명

영어 지표명 | 한국어 의미 | 설명
-- | -- | --
json_schema_compliance | JSON 구조 준수율 | 모델이 정해진 JSON 형식(괄호, 따옴표 등)을 틀리지 않고 완벽하게 지켰는지. (1.00 = 문법 오류 없음)
field_coverage | 필드 반영률 | 사용자가 입력한 나이, 성별, 선호 음식 등의 정보가 빠짐없이 결과에 포함되었는지.
classification_accuracy | 분류 정확도 | "땅콩 알레르기"를 must_avoid(절대 금지)로, "매운 거 싫음"을 dislike(불호)로 정확히 구분했는지.
reasoning_depth | 추론의 깊이 | 모델이 왜 그런 선택을 했는지(Reasoning)를 얼마나 논리적이고 자세하게 설명했는지. (단답형 = 점수 낮음)
discussion_readiness | 토론 준비도 | 생성된 시스템 프롬프트가 에이전트가 바로 연기(Roleplay)하기에 충분히 구체적인지.
specificity | 구체성 | "한식 좋아함" vs "얼큰한 김치찌개 좋아함". 두루뭉술하지 않고 디테일한 표현을 썼는지.
consistency | 논리적 일관성 | "고기 알레르기"라고 해놓고 "삼겹살 선호"라고 하는 모순(Hallucination)이 없는지.
extra_text_parsing | 추가 텍스트 분석력 | 정형 데이터 외에 "조용한 곳이 좋아요", "비싼 건 싫어요" 같은 자유 텍스트(Extra Text) 요청사항을 잘 반영했는지.

## 결과 예시
# GPT-4o 모델 테스트 결과

| ID | Type | Score | Status | Input | Output | Tokens |
|----|------|-------|--------|-------|--------|--------|
| 1 | Normal | 0.85 | PASS | **이름:** 김철수<br>**프로필:** 남성, 30대<br>**알레르기:** 땅콩<br>**선호:** 한식<br>**추가:** 매운 음식 좋아하고 든든하게 먹고 싶어요. | **persona_prompt:** "당신은 회식 장소 선정 토론에 참여하는 30대 남성 김철수입니다. 당신은 매운 음식, 한식, 김치와 돼지고기를 선호하지만, 이는 다른 팀원들과 조율 가능합니다. 하지만 땅콩 알레르기가 있어, 땅콩이 들어간 음식은 절대로 먹을 수 없습니다. 이 점은 타협할 수 없는 원칙임을 명확히 하세요. 전반적으로 협조적인 태도를 취하되 안전 문제는 강경하게 주장하세요."<br>**must_avoid:** ["땅콩"]<br>**preferred:** ["한식", "김치", "돼지고기", "매운 음식"]<br>**reasoning:** "사용자는 땅콩 알레르기가 있어 안전상의 위험이므로 must_avoid로 분류됩니다. 매운 음식, 한식, 김치, 돼지고기에 대한 선호는 사용자가 표현한 긍정적 감정에 기반하여 협상 가능한 preferred 항목으로 처리됩니다." | 854 / 211 |
| 2 | Normal | 0.83 | PASS | **이름:** 이영희<br>**프로필:** 여성, 20대<br>**알레르기:** <br>**선호:** 채식<br>**추가:** 고수는 싫어하고 너무 짠 음식은 별로예요. | **persona_prompt:** "당신은 회식 장소 선정 토론에 참여하는 20대 여성 이영희입니다. 당신은 채식 요리와 두부, 버섯을 선호하며, 이는 다른 팀원들과 조율 가능합니다. 하지만 고수는 절대 먹을 수 없으며, 이 점은 타협할 수 없는 원칙임을 명확히 하세요. 또한, 너무 짠 음식도 피하고 싶습니다. 전반적으로 협조적인 태도를 취하되 안전 문제는 강경하게 주장하세요."<br>**must_avoid:** ["고수"]<br>**preferred:** ["채식", "두부", "버섯"]<br>**reasoning:** "사용자가 '고수'를 싫어한다는 강한 부정적 표현이 있어 must_avoid 항목으로 분류됩니다. 선호하는 음식 카테고리와 재료인 '채식', '두부', '버섯'은 협상 가능한 선호 항목입니다. '너무 짠 음식은 별로예요'라는 언급은 지나치게 짠 음식을 피하려는 선호를 나타내지만, 알레르기만큼 강하지 않아 must_avoid에는 포함되지 않습니다. 하지만 프롬프트에서 고려할 사항으로 인정됩니다." | 852 / 262 |
| 3 | Normal | 0.84 | PASS | **이름:** 박민수<br>**프로필:** 남성, 40대<br>**알레르기:** <br>**선호:** 일식, 해산물<br>**추가:** 재료 신선도가 제일 중요해요. 고급스러운 곳 좋아합니다. | **persona_prompt:** "당신은 회식 장소 선정 토론에 참여하는 40대 남성 박민수입니다. 당신은 일식과 해산물을 선호하며, 회와 초밥을 좋아합니다. 또한, 재료 신선도가 중요하고 고급스러운 장소를 선호하지만, 이는 다른 팀원들과 조율 가능합니다. 협조적인 태도를 취하되, 신선도와 고급스러움에 대한 선호를 명확히 하세요."<br>**must_avoid:** []<br>**preferred:** ["일식", "해산물", "회", "초밥", "신선한 재료", "고급스러운 장소"]<br>**reasoning:** "명시된 알레르기가 없으므로 must_avoid 목록은 비어있습니다. 일식, 해산물, 생선회, 초밥 등 선호하는 음식 카테고리와 재료는 preferred로 분류됩니다. 신선한 재료의 중요성과 고급 장소 선호는 추가 텍스트에서 선호를 나타내는 것으로 파생되어 역시 preferred로 분류됩니다." | 857 / 223 |

## 모델 별 평가 결과 히트맵 

<img width="1080" height="690" alt="image" src="https://github.com/user-attachments/assets/27be6bdd-f40b-4bd4-9762-2123e7529201" />

## 모델 별 요청당 토큰 수 & Latency
<img width="1413" height="415" alt="image" src="https://github.com/user-attachments/assets/068c6de8-6fea-4d7a-992e-fd9e2bf553a3" />

## 로컬 모델 vs api 비용 비교
<img width="584" height="432" alt="image" src="https://github.com/user-attachments/assets/ed384c99-27c6-4304-872d-d176ccf581c0" />

월 평균 약 47000건의 호출보다 많다면 3B 로컬 모델, 80000건 이상의 호출이 예상되면 7B 로컬 모델을 사용할 때 비용적으로 유리하다.

페르소나 생성에서 GPT-4o와 가장 유사한 성능을 보인 모델인 skt/A.X-4.0-Light로 선정하게 되었습니다.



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
