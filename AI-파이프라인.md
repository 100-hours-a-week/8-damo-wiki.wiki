최초 작성일 : 2026년 1월 13일<br>
수정일 : 2026년 1월 18일<br>
작성자 : [jerry.kim](https://github.com/KT20201224), [hayden.jeong](https://github.com/james0103)

---
# 회식 장소 추천 파이프라인 

```mermaid
flowchart TD

    %% 데이터 베이스
    DB1[(식당 DB)]
    DB2[(회식 이력 DB)]
    DB3[(사용자 DB)]
    DB4[(사용자 리뷰 DB)]
    DB5[(투표 결과 DB)]

    %% 에이전트
    Agent_1([Agent_1])
    Agent_2([Agent_2])
    Agent_3([Agent_3])
    Agent_N([Agent_N])
    MediatorAgent([Mediator])
    RestaurantListUpAgent([RestaurantListUpAgent])
    AnalyzeAgent([AnalyzeAgent])


    %% 노드
    RecommendedRestaurant
    RestaurantSelect{마음에 드는 식당 있음}
    End

    %% 모듈
    MakeAgents



    subgraph RestaurantListUp["RestaurantListUp"]

        DB1
        DB2
        RestaurantListUpAgent

        DB1 --> RestaurantListUpAgent
        DB2 --> RestaurantListUpAgent
    end

    subgraph MakeUserPersona["MakeUserPersona"]

        DB3
        DB4
        MakeAgents

        DB3 --> MakeAgents
        DB4 --> MakeAgents
    end

    subgraph RecommendOchestration["RecommendOchestration"]
        MediatorAgent
        subgraph Discussion["Discussion"]

            Agent_1
            Agent_2
            Agent_3
            Agent_N
      

            MakeAgents --> Agent_1
            MakeAgents --> Agent_2
            MakeAgents --> Agent_3
            MakeAgents --> Agent_N

            Agent_1 --> DiscussionResult
            Agent_2 --> DiscussionResult
            Agent_3 --> DiscussionResult
            Agent_N --> DiscussionResult
        end
    
        
    end

    subgraph AnalyzeRefresh["AnalyzeRefresh"]

        DB5
        AnalyzeAgent

        DB5 --> AnalyzeAgent
        AnalyzeAgent --> GroupAnalyze
        AnalyzeAgent --> IndividualAnalyze
        AnalyzeAgent --> DistanceAnalyze
    end

    %% 플로우
    DiscussionResult --> RecommendedRestaurant
    MediatorAgent --> RecommendedRestaurant
    RestaurantListUpAgent --> MediatorAgent
    RecommendedRestaurant --> RestaurantSelect
    RestaurantSelect -- yes --> End
    RestaurantSelect -- no --> AnalyzeAgent
    
    GroupAnalyze --> MediatorAgent
    IndividualAnalyze --> MakeAgents
    DistanceAnalyze --> RestaurantListUpAgent



```
## 주요 단계
### 전체 프로세스 요약
```mermaid
flowchart TB
  A(["START"])
  B["회식 장소 추천<br>*3) RecommendOrchestration"]
  C{"사용자 피드백<br>마음에 드는 식당 있음"}
  D["Pre-Process<br>1. 레스토랑 리스트업<br>*1) RestaurantListUp<br>2. 페르소나 Agent 생성<br>*2) MakeUserPersona"]
  E["새로고침 로직<br>*4) AnalyzeRefresh"]
  G(["END"])
  
  subgraph START
    direction TB
    D o--o A
  end
  
  subgraph MAIN-PROCESS
    B --> C
    subgraph USER-ASKED
      direction TB
      C -- NO --> E
      end
  end
  
  START --> B
  E --> B
  C -- YES --> G
```

### 1. `restaurant_filtering`
```mermaid
flowchart TD
  Input["Input : <br/>1.회식 인원<br/>2.예산<br/>3.날짜"]
  Output["Output : 식당 List[]<br/>참가자 수 * 3<br/>Min : 10, Max : 30"]
  Feedback["새로고침 피드백"]
  
    
  Input --> RestaurantFilteringAgent
  Feedback --> RestaurantFilteringAgent

  subgraph sub1[restaurant_filtering]
    DB1[(식당 DB)]
    DB2[(회식 이력 DB)]
    RestaurantFilteringAgent["식당 리스트 필터링 Agent"]
    DB1 --> RestaurantFilteringAgent
    DB2 --> RestaurantFilteringAgent
  end

  RestaurantFilteringAgent --> Output
```

초기 추천 식당 리스트를 1차적으로 필터링 하는 단계이다. 입력으로 주어지는 인원, 위치, 가용 예산과 식당 DB, 그룹 회식 이력 DB를 참고하여 토론할 식당을 약 50개 정도 선별하는 프로세스

### 2. MakeUserPersona
```mermaid
graph TD
    DB3[(사용자 DB)]
    DB4[(사용자 리뷰 DB)]
    MakeAgents["페르소나 생성 Agent"]

    DB3 o--o MakeAgents
    DB4 o--o MakeAgents
```

그룹 내 회식에 참여하는 참여자들을 대변하는 에이전트들을 생성하는 단계이다. 사용자 개인 특성과 남겼던 리뷰들을 바탕으로 페르소나를 생성한다. 정해지지는 않았지만 두가지 방법이 존재한다.
1. User, Review 데이터를 사전에 참고하여 미리 생성
    - 장점 : Cold Start 방지
    - 단점 : 데이터 갱신 시 페르소나를 수정해야 하는 로직 필요, 페르소나 전용 DB 필요
2. 회식이 생성될 때마다 페르소나 생성
    - 장점 : 페르소나 수정 불필요. 항상 최신의 정보로 페르소나 생성
    - 단점 : 매 회식마다 페르소나를 생성하는 시간이 필요

**방식 미정**

### 3. Recommend Ochestration
```mermaid
graph TD
  Agent_1([Agent_1])
  Agent_2([Agent_2])
  Agent_3([Agent_3])
  Agent_N([Agent_N])
  MediatorAgent([Mediator])  

  START([START]) --> MakeAgents

  MakeAgents --> Agent_1
  MakeAgents --> Agent_2
  MakeAgents --> Agent_3
  MakeAgents --> Agent_N

  Agent_1 --> DiscussionResult
  Agent_2 --> DiscussionResult
  Agent_3 --> DiscussionResult
  Agent_N --> DiscussionResult
    
  DiscussionResult --> MediatorAgent --> END(["END<br>식당 추천 결과로 전달"])
```

식당 리스트와 유저 에이전트를 기반으로 실제 식당 추천이 일어나는 과정이다. 협상 로직 내부에서 두가지 역할이 존재하는데, 식당에 대한 의견을 내는 참가자 에이전트와 중앙에서 최종 결정을 하는 중재자 에이전트가 존재한다. 협상 로직은 다음과 같이 3가지가 존재한다.

1. 턴 기반 협상 : 에이전트들이 순서대로(A->B->C->A) 발언하는 방식으로 합의점에 도달하거나, 최대 턴 수에 도달하게 되면 중단하고 중앙 중재자가 추천하는 방식
2. 중재자 기반 협상 : 중앙 중재자(Mediator)가 에이전트들의 의견을 수집하고 조율해나가면서 식당 추천 리스트를 생성하는 방식이다. 에이전트들이 자유롭게 의견을 제시하고 협상이 필요한 부분들을 중재자의 주도하에 협상을 이어나가는 방식이다.
3. 제안-평가-선택 방식 : 각 Agent가 제안을 생성하고 이를 중앙에서 Scoring하여 점수 기반으로 top-K를 추천하는 방식

**현재는 2번 방식으로 개발할 계획**

중재자의 중재 방식
1. 선택적 협상 : 충돌 부분만 관계자들과 협상
2. 중재자 임의 판단 : 중재자가 과정을 보고 임의 판단


### 4. Analyze Refresh
```mermaid
graph TD
  START([START<br>마음에 드는 식당이 없을 경우])
  END1(["END<br>3의 중재자(Mediator)에 전달"])
  END2(["END<br>2의 MakeAgents에 전달"])
  END3(["END<br>1의 RestaurantListUpAgent에 전달"])
  DB5[(투표 결과 DB)]
  AnalyzeAgent([AnalyzeAgent])

  DB5 o--o AnalyzeAgent
  START --> AnalyzeAgent
  AnalyzeAgent --> GroupAnalyze
  AnalyzeAgent --> IndividualAnalyze
  AnalyzeAgent --> DistanceAnalyze
  
  GroupAnalyze --> END1
  IndividualAnalyze --> END2
  DistanceAnalyze --> END3
```
실제 그룹장이 여러 이유(예약 불가, 마음에 드는게 없음, 등)로 refresh 버튼을 눌렀을 때 발생하는 단계이다. 다음과 같은 분석이 들어간다.
1. 그룹 분석 : 그룹 대다수가 싫어했던 식당 분석
2. 개인 분석 : 개개인의 선호도 투표 기반으로 페르소나를 수정하기 위한 특성 분석(기존의 페르소나를 수정하더라도 저장하면 안됨, 그날의 기분따라 달라지는 경우일수도 있음)
3. 충돌 지점 분석 : 어디서 사람들의 의견이 많이 갈리는지 분석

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
