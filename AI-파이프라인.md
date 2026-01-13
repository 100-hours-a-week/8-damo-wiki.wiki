
회식 장소 추천은 복잡한 의사결정 프로세스입니다.
- 각 참석자의 선호도 분석
- 위치 기반 후보 검색
- 알러지 안전성 검증
- 개별 투표 및 집계
- 예산 최적화

이는 단일 호출이 아닌 여러 단계의 파이프라인이 필요하며, 각 단계는 서로 다른 도구와 LLM 호출을 요구합니다.

# 회식 장소 추천 시스템 파이프라인

```mermaid
flowchart TD
    Start([START])
    Input[InputData: <br/>- 회식 정보: 회식 인원, 예산<br/>- 그룹원 정보: 개인 특성, <br/>리뷰 히스토리]
    
    Input --> Persona[페르소나 생성기:<br/>회식 인원 데이터 기반<br/>투표 에이전트 생성]
    Input --> Location[거리 기반 식당 필터링:<br/>위치 기반 접근성 1차 필터링<br/>카카오맵 API tool-calling]
    
    Start --> Input
    
    Location --> Allergen[알러지 데이터 필터링:<br/>유저 알러지 vs 메뉴 성분<br/>2차 필터링<br/>22종 알러지 체크]
    
    Persona --> Rating[선호 데이터 레이팅:<br/>페르소나 에이전트 투표<br/>식당별 선호도 점수화<br/>Multi-Agent Voting]
    Allergen --> Rating
    
    Allergen --> Menu[메뉴 구성 제안:<br/>예산, 인원수 기반<br/>최적 메뉴 조합 생성]
    
    Rating --> Combine[결과 통합:<br/>투표 점수 + 메뉴 구성안]
    Menu --> Combine
    
    Combine --> End([END])
```

# 회식장소 방문 인증 OCR 파이프라인

```mermaid
flowchart TD
    Start([START])
    Input[이미지 입력<br/>- 영수증 사진<br/>- 예약된 식당명<br/>- 회식 날짜/시간]
    
    Start --> Input
    
    Input --> Validate[이미지 검증:<br/>영수증 여부 확인<br/>품질 체크]
    
    Validate --> IsReceipt{영수증인가?}
    
    IsReceipt -->|No| Error1[Error: 영수증이 아님<br/>재업로드 요청]
    
    IsReceipt -->|Yes| OCR[OCR 텍스트 추출]
    
    OCR --> Parse[정보 파싱<br/>- 상호명<br/>- 날짜/시간<br/>- 금액<br/>- 메뉴 항목]
    
    Parse --> MatchName[Step 4: 상호명 매칭<br/>예약 식당 vs 영수증 식당]
    
    MatchName --> IsMatch{매칭 성공?}
    
    IsMatch -->|No| Error2[Error: 식당 불일치<br/>상호명 확인 요청]
    
    IsMatch -->|Yes| VerifyDetails[세부 정보 검증<br/>- 날짜 일치]
    
    VerifyDetails --> IsValid{검증 통과?}
    
    IsValid -->|No| End[Error: 재업로드]
    
    IsValid -->|Yes| Success[데이터 저장<br/>- 영수증 정보 DB 저장]
    
    Success --> End([END])
    Error1 --> End
    Error2 --> End
   
```

# 개인 특성 텍스트 분석 파이프라인
```mermaid
flowchart TD
    Start([START])
    Input[API 입력 데이터<br/>- user_data<br/>- 리뷰 기록]
    
    Start --> Input
    
    Input --> Preprocess[전처리<br/>- 텍스트 정제<br/>- 이모지/특수문자 처리<br/>]
    
    Preprocess --> Extract[키워드 추출<br/>- LLM 기반 핵심 키워드 추출<br/>- 음식명, 재료, 분위기 등 식별]
    
    Extract --> Categorize[카테고리 분류<br/>- 키워드 → 카테고리 매핑<br/>음식/주류/분위기/상황/제약사항]
    
    Categorize --> Sentiment[감성 분석<br/>- 키워드별 긍정/부정/중립<br/>- 선호도 강도 측정]
    
    Sentiment --> Structure[구조화<br/>- JSON 포맷 변환<br/>- DB 스키마 맞춤<br/>- 메타데이터 추가]
    
    Structure --> Validate[검증<br/>- 필수 필드 확인<br/>- 데이터 품질 체크<br/>- 이상치 탐지]
    
    Validate --> IsValid{검증 통과?}
    
    IsValid -->|No| Refine[재처리<br/>보완 분석]
    Refine --> Structure
    
    IsValid -->|Yes| Save[Step 9: 저장<br/>- MongoDB 저장<br/>- 사용자 프로필 업데이트<br/>- 분석 결과 캐싱]
    
    Save --> End([END<br/>분석 완료])
```