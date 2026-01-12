# CS, CBF, CF 앙상블

```mermaid
graph TB
    subgraph Input[입력 단계]
        User[사용자 입력<br/>인원: 8명, 예산: 200,000원<br/>카테고리: 한식:5, 일식:3<br/>알러지: 갑각류 1명]
    end
    
    subgraph Feature[특징 추출]
        User --> Extract[특징 벡터 생성]
        Extract --> Manual[그룹 임베딩]
        Extract --> Text[이전 회식 리뷰<br/>리뷰1, 리뷰2, 리뷰3]
    end
    
    subgraph Cosine[코사인 유사도]
        Manual --> Cache[식당 임베딩]
        Cache --> Calc1[코사인 유사도 계산]
        Calc1 --> Score1[점수 1: 코사인]
    end
    
    subgraph CBF[Content-Based Filtering]
        Text --> Profile{이전 회식<br/>존재?}
        Profile -->|Yes| Match[과거 선호 매칭]
        Profile -->|No| Skip1[건너뛰기]
        Match --> Score2[점수 2: CBF]
        Skip1 --> Score2
    end
    
    subgraph CF[Collaborative Filtering]
        User --> RatingMatrix[평점 행렬 조회]
        RatingMatrix -->|데이터 충분| FindSimilar[유사 그룹 찾기]
        RatingMatrix -->|데이터 부족| Skip2[건너뛰기]
        FindSimilar --> Predict[예상 평점 계산]
        Predict --> Score3[점수 3: CF]
        Skip2 --> Score3
    end
    
    subgraph Ensemble[앙상블]
        Score1 --> Weight[가중치 결정<br/>데이터량 기반]
        Score2 --> Weight
        Score3 --> Weight
        Weight --> Final[최종 점수<br/>w1×코사인 + w2×CBF + w3×CF]
    end
    
    subgraph Output[출력 단계]
        Final --> Sort[점수 기준 정렬]
        Sort --> Top10[Top-10 선정]
        Top10 --> Explain[LLM 설명 생성]
        Explain --> Result[최종 추천 결과<br/>이유, 팁 포함]
    end
    
    style User fill:#e1f5ff
    style Manual fill:#fff4e1
    style Score1 fill:#ffe1e1
    style Score2 fill:#e1ffe1
    style Score3 fill:#f0e1ff
    style Final fill:#ffe1f0
    style Result fill:#e1fff5
```

# 멀티 에이전트
```mermaid
graph TB
    subgraph Input[사용자 입력]
        User[사용자 입력<br/>인원: 8명, 예산: 200,000원<br/>카테고리: 한식:5, 일식:3<br/>알러지: 갑각류 1명]
    end
    
    subgraph Coordinator[Coordinator Agent]
        User --> Coord[총괄 조정자<br/>작업 분배 및 통합]
    end
    
    subgraph Agents[전문 Agent들 - 병렬 실행]
        Coord --> Search[Search Agent<br/>식당 검색 필터링]
        Coord --> Personal[Personal Agent<br/>개인 요구사항 확인]
        Coord --> Budget[Budget Agent<br/>비용 분석]
        Coord --> Distance[Distance Agent<br/>거리 이동시간]
        
        Search --> DB1[(식당 DB)]
        Personal --> DB2[(메뉴 DB: 알러지)]
        Budget --> DB3[(메뉴 가격 DB)]
        Distance --> API1[지도 API: 거리 계산]
    end
    
    subgraph Analysis[분석 결과]
        DB1 --> R1[50개 후보]
        DB2 --> R2[35개 적합<br/>채식 가능]
        DB3 --> R3[25개 예산 내]
        API1 --> R4[20개 접근 가능]
    end
    
    subgraph Scoring[점수화 Agent]
        R1 --> Aggregate[결과 통합]
        R2 --> Aggregate
        R3 --> Aggregate
        R4 --> Aggregate
        
        Aggregate --> Score[종합 점수 계산]
        Score --> Rank[Top-N 선정<br/>순위화]
    end
    
    subgraph LLM[설명 생성]
        Rank --> vLLM[vLLM Agent]
        
        vLLM --> Prompt1[프롬프트 1: 순위1<br/>그룹특성 + 분석결과]
        vLLM --> Prompt2[프롬프트 2: 순위2]
        vLLM --> Prompt3[프롬프트 3: 순위3]
        vLLM --> PromptN[프롬프트 N: 순위N]
        
        Prompt1 --> Explain1[추천 이유 생성]
        Prompt2 --> Explain2[추천 이유 생성]
        Prompt3 --> Explain3[추천 이유 생성]
        PromptN --> ExplainN[추천 이유 생성]
    end
    
    subgraph Output[최종 결과]
        Explain1 --> Final[결과 통합]
        Explain2 --> Final
        Explain3 --> Final
        ExplainN --> Final
        
        Final --> Result[Top-10 추천<br/>각각의 이유<br/>장점, 고려사항<br/>실용 팁]
    end
    
    style User fill:#e1f5ff
    style Coord fill:#fff4e1
    style Search fill:#ffe1e1
    style Personal fill:#e1ffe1
    style Budget fill:#f0e1ff
    style Distance fill:#ffe1f0
    style vLLM fill:#e1fff5
    style Result fill:#fff0e1
```