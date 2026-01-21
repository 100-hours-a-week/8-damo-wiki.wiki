작성일 : 2026년 1월 8일<br>
수정일 : 2026년 1월 21일<br>
작성자 : [jerry.kim](https://github.com/KT20201224), [hayden.jeong](https://github.com/james0103)

> [!IMPORTANT]
> 2026/01/21 업데이트<br>
> (수정) [RestaurantData](https://github.com/100-hours-a-week/8-damo-wiki/wiki/%5BAI%5D-API-%EC%84%A4%EA%B3%84-%EB%AC%B8%EC%84%9C/_edit#%EC%B6%94%EC%B2%9C%EC%8A%A4%ED%82%A4%EB%A7%88%EC%8B%9D%EB%8B%B9-%EB%8D%B0%EC%9D%B4%ED%84%B0), [RestaurantReviewData](https://github.com/100-hours-a-week/8-damo-wiki/wiki/%5BAI%5D-API-%EC%84%A4%EA%B3%84-%EB%AC%B8%EC%84%9C/_edit#%EC%B6%94%EC%B2%9C%EC%8A%A4%ED%82%A4%EB%A7%88%EC%8B%9D%EB%8B%B9-%EB%A6%AC%EB%B7%B0-%EB%8D%B0%EC%9D%B4%ED%84%B0---%ED%94%8C%EB%9E%AB%ED%8F%BC-%EB%A6%AC%EB%B7%B0) 구조 변경<br>
> (신규) [RestaurantMenuData](https://github.com/100-hours-a-week/8-damo-wiki/wiki/%5BAI%5D-API-%EC%84%A4%EA%B3%84-%EB%AC%B8%EC%84%9C/_edit#%EC%B6%94%EC%B2%9C%EC%8A%A4%ED%82%A4%EB%A7%88%EC%8B%9D%EB%8B%B9-%EB%A9%94%EB%89%B4-%EB%8D%B0%EC%9D%B4%ED%84%B0) 추가<br>

---
## 목차
1. [API 엔드포인트 목록](#1-api-엔드포인트-목록)
2. [API 입출력 명세](#2-api-입출력-명세)
3. [API 역할 및 연동 관계](#3-api-역할-및-연동-관계)
4. [API 호출 및 응답 예시](#4-api-호출-및-응답-예시)


---

## 1. API 엔드포인트 목록

| HTTP Method | 엔드포인트                             | 기능 설명                    |
| ----------- | ----------------------------------- | ------------------------ |
| POST        | `/api/v1/recommendations`           | 그룹 선호도 기반 식당 추천 생성       
| POST        | `/api/v2/classify`                  | 입력된 데이터 기반으로 사용자 특성을 분석
| POST        | `/api/v1/validation-receipt`        | 영수증을 검증 후 상호명과 일치하는지 확인 


## 2. API 입출력 명세(Pydantic Model)

### 공통스키마(사용자 데이터)

#### Enum
```python
class AllergyType(str, Enum):
    LEGUMES = "LEGUMES"
    NUTS = "NUTS"
    SHELLFISH = "SHELLFISH"
    FISH = "FISH"
    GRAINS = "GRAINS"
    MILK = "MILK"
    SHRIMP = "SHRIMP"
    OYSTER = "OYSTER"
    CRAB = "CRAB"
    MUSSEL = "MUSSEL"
    SQUID = "SQUID"
    ABALONE = "ABALONE"
    MACKEREL = "MACKEREL"
    BUCKWHEAT = "BUCKWHEAT"
    WHEAT = "WHEAT"
    SOYBEAN = "SOYBEAN"
    WALNUT = "WALNUT"
    PEANUT = "PEANUT"
    PINE_NUT = "PINE_NUT"
    EGG = "EGG"
    BEEF = "BEEF"
    PORK = "PORK"
    CHICKEN = "CHICKEN"
    PEACH = "PEACH"
    TOMATO = "TOMATO"
    SULFITES = "SULFITES"

class Gender(str, Enum):
    MALE = "MALE"
    FEMALE = "FEMALE"

class AgeGroup(str, Enum):
    TWENTIES = "TWENTIES"
    THIRTIES = "THIRTIES"
    FORTIES = "FORTIES"
    FIFTIES_PLUS = "FIFTIES_PLUS"

class DislikeType(str, Enum):
    SEAFOOD = "SEAFOOD"
    OFFAL = "OFFAL"
    RAW = "RAW"
    STRONG_SPICES = "STRONG_SPICES"
```

#### Model

```python
class UserData(BaseModel):
    """사용자 데이터 모델(사용자 특이사항은 별도의 mongoDB에서 조회)"""
    id: int = Field(..., description="사용자 테이블의 PK (snowflake)", example=123456789)
    email: str = Field(..., max_length=100, description="소셜 가입 계정 이메일(성향을 분석하기 위함)")
    nickname: str = Field(
        ..., 
        min_length=1, 
        max_length=10, 
        pattern=r'^[^\s!@#$%^&*(),.?":{}|<>]*$',
        description="닉네임 (1-10자, 공백 및 특수문자 금지)"
    )
    gender: Gender = Field(..., description="성별 (MALE, FEMALE)")
    age_group: AgeGroup = Field(..., description="연령대")
    is_push_notification_allowed: bool = Field(default=False, description="푸시 알림 허용 여부(계획적인지 아닌지)")
    created_at: datetime = Field(..., description="생성 일시")
    updated_at: datetime = Field(..., description="수정 일시")
    withdraw_at: Optional[datetime] = Field(None, description="사용자 탈퇴 일시(탈퇴와 리뷰를 연관지어서 식당이 마음에 안들었을수도 있음)")
    is_withdraw: bool = Field(default=False, description="탈퇴 여부")
    allergies: List[AllergyType] = Field(default_factory=list, description="알레르기 정보 목록")
    dislikes: List[DislikeType] = Field(default_factory=list, description="비선호 음식 정보 목록")
```
---
### 공통스키마(회식 데이터)

#### Enum
```python
class DiningStatus(str, Enum):
    ATTENDANCE_VOTING = "ATTENDANCE_VOTING"
    RESTAURANT_VOTING = "RESTAURANT_VOTING"
    CONFIRMED = "CONFIRMED"
    COMPLETE = "COMPLETE"
```
#### Model
```python
class DiningData(BaseModel):
    """회식 데이터 모델"""
    id: int = Field(..., description="회식 테이블의 PK (snowflake)", example=1234567890)
    groups_id: int = Field(..., description="그룹 테이블의 PK")
    dining_date: datetime = Field(..., description="회식 진행 날짜")
    vote_due_date: datetime = Field(..., description="투표 마감 날짜")
    budget: int = Field(..., description="회식 진행 예산")
    created_at: datetime = Field(..., description="생성 일시")
```
---
### 추천스키마(요청, 식당 아이템, 응답)

```python
class RecommendationRequest(BaseModel):
    """식당 추천 요청"""
    user_data: List[UserData] = Field(..., description="회식에 참여하는 사용자 데이터 목록(list)")
    dining_data: DiningData = Field(..., description="회식 데이터 목록(dict)")
    # 리뷰 데이터는 mongoDB에서 직접 조회
    # review_data: List[ReviewData] = Field(..., description="리뷰 데이터 목록(list)")
    # 후보 식당 데이터는 mongoDB에서 직접 조회
    # candidate_restaurants: List[RestaurantData] = Field(..., description="후보 식당 데이터 목록(list)")

class RecommendedItem(BaseModel):
    """추천 식당 아이템"""
    restaurant_id: str = Field(..., description="식당 식별자")
    restaurant_name : str = Field(..., description="식당 이름")
    reasoning_description: str = Field(..., max_length=500, description="추천 사유")
    relevance_score: float = Field(..., description="추천 적합도 점수")
    address_name: str = Field(..., description="전체 지번 주소")
    # 응답 데이터를 백엔드와 논의해서 책임 소재를 확실히 할것

class RecommendationResponse(BaseModel):
    """식당 추천 응답"""
    success: bool = Field(..., description="작업 성공 여부")
    process_time: float = Field(..., description="서버 프로세스 시간")
    recommendations: List[RecommendedItem] = Field(..., description="추천된 식당 목록(list)")
    total_count: int = Field(..., ge=0, le=50, description="추천된 식당 목록의 총 개수")
```
---
### 추천스키마(서비스 리뷰 데이터)
```python
class ReviewData(BaseModel):
    """리뷰 데이터 모델"""
    id: int = Field(..., description="리뷰 테이블의 PK (snowflake)", example=1234567890)
    restaurants_id: int = Field(..., description="식당 테이블 PK")
    users_id: int = Field(..., description="사용자 테이블 PK")
    rating: float = Field(..., ge=0.0, le=5.0, description="별점")
    comment: Optional[str] = Field(None, description="리뷰 상세 내용")
    created_at: datetime = Field(..., description="생성 일시")

```
---
### 추천스키마(식당 데이터)
> [!NOTE]
> 26년 1월 21일 수정
```python
class RestaurantData(BaseModel):
    """식당 데이터 모델 (카카오 로컬 API + 네이버 지도 기반)"""
    address_name: str = Field(..., description="전체 지번 주소")
    category_group_name: str = Field(..., description="카테고리 그룹 명 (예: 음식점)")
    category_detail: str = Field(..., description="육류, 양식 등 세부 분류")
    # distance: str = Field(..., description="중심좌표로부터의 거리 (단위: m)") 동적으로 변경됨
    id: str = Field(..., description="식당 ID")
    phone: str = Field(..., description="전화번호")
    place_name: str = Field(..., description="식당 이름")
    place_url: str = Field(..., description="식당 상세 페이지 URL")
    road_address_name: str = Field(..., description="전체 도로명 주소")
    x: str = Field(..., description="X 좌표 (경도, Longitude)")
    y: str = Field(..., description="Y 좌표 (위도, Latitude)")
    review_count: int = Field(..., description="식당 리뷰 갯수")
    review_id: str = Field(..., description="리뷰 데이터 ID"),
    naver_url: Optional[str] = Field(..., description="네이버 URL(예약이 될 경우)"),
    shop_url: str = Field(..., description="매장 URL"),
    business_hour: List[dict[str,str]] = Field(default_factory=dict, description="영업 시간"),
    amenities: List[str] = Field(default_factory=list, description="고객 편의 제공 사항(단체, 주차 등)"),
    menu_count: int = Field(..., description="식당 메뉴 갯수")
    menu_id: str = Field(..., description="메뉴 데이터 ID"),

```
---
### 추천스키마(식당 리뷰 데이터 - 플랫폼 리뷰)
> [!NOTE]
> 26년 1월 21일 수정

```python
class ReviewerData(BaseModel):
    nickname: str = Field(..., description="리뷰어 닉네임")
    prev_review_count: int = Field(..., description="지난 후기 수")
    picture_count: int = Field(..., description="사진 업로드 수")
    visited_time: Optional[str] = Field(..., description="방문 일시(저녁, 점심)")
    wait_time: Optional[str] = Field(..., description="대기 시간")
    reservation: Optional[bool] = Field(..., description="예약 후 이용/예약없이 이용")
    group_attribute: Optional[str] = Field(..., description="모임 형태(가족, 비즈니스 등)")
    contents: str = Field(..., description="리뷰 내용")
    n_visited: int = Field(..., description="방문 횟수")
    visited_date: str = Field(..., description="방문 일시")
    authenticate: str = Field(..., description="인증 수단")
    reaction: int = Field(..., description="반응수")
    image_url: List[str] = Field(default_factory=list, description="이미지 URL 목록")

class RestaurantReviewData(BaseModel):
    """식당별 개별 리뷰 데이터 모델 (크롤링 데이터 등)"""
    id: str = Field(..., description="리뷰 ID")
    restaurant_review_keywords: List[dict[str,str]] = Field(default_factory=dict, description="식당 리뷰 요약본"),
    review_details: List[ReviewerData] = Field(..., description="리뷰어 데이터")
```
---
### 추천스키마(식당 메뉴 데이터)
> [!NOTE]
> 26년 1월 21일 신규 추가

```python
class MenuData(BaseModel):
    title: str = Field(..., description="메뉴 이름")
    price: Optional[str] = Field(..., description="메뉴 가격")
    description: Optional[str] = Field(..., description="메뉴 설명")
    image_url: Optional[str] = Field(..., description="메뉴 이미지 URL")

class RestaurantMenuData(BaseModel):
    id: str = Field(..., description="식당 메뉴 ID")
    menus: List(MenuData) = Field(default_factory=list, description="메뉴 상세 목록")
```
---
### 특성분석 스키마(요청, 분석 내용, 응답)
```python
class ClassifyRequest(BaseModel):
    """개인 특성 분석 요청"""
    user_data: UserData = Field(..., description="회식에 참여하는 사용자 데이터")
    group_data: List[GroupData] = Field(..., description="참여 그룹 데이터(list)")
    dining_data: List[DiningData] = Field(..., description="회식 데이터(list)")
    # mongoDB에서 직접 조회
    # otherCharacteristics: str = Field(..., description="기타 특성")

class ClassifyKeywords(BaseModel):
    """개인 특성 분석 키워드"""
    words: str = Field(..., description="키워드")
    category: str = Field(..., description="키워드 분류 카테고리(음식, 주류, 분위기 등)")
    sentiment: str = Field(..., description="키워드 감정(긍정, 부정, 중립)")

class ClassifyAnalysis(BaseModel):
    """개인 특성 분석 내용"""
    keywords: List[ClassifyKeywords] = Field(..., description="키워드")
    contents: str = Field(..., max_length=300, description="분석된 내용")

class ClassifyResponse(BaseModel):
    """개인 특성 분석 응답"""
    success: bool = Field(..., description="작업 성공 여부")
    process_time: float = Field(..., description="서버 프로세스 시간")
    user_id: int = Field(..., description="회식에 참여하는 사용자 ID")
    otherCharacteristics: str = Field(..., description="기타 특성")
    analysis: ClassifyAnalysis = Field(..., description="분석된 내용")
    created_at: datetime = Field(..., description="생성 일시")
```
---
### 특성분석 스키마(그룹 데이터)
```python
class GroupData(BaseModel):
    """그룹 데이터 모델"""
    id: int = Field(..., description="그룹 테이블의 PK (snowflake)", example=1234567890)
    name: str = Field(..., min_length=2, max_length=10, description="그룹 이름 (2-10자, 특수문자/이모지 가능)")
    introduction: Optional[str] = Field(
        None, 
        max_length=30, 
        pattern=r'^[^\n\r]*$', 
        description="그룹 소개 (최대 30자, 줄바꿈 불가)"
    )
    total_members: int = Field(default=1, ge=1, description="그룹 인원 수")
    created_at: datetime = Field(..., description="생성 일시")
```
---
### 영수증 분석 스키마(요청)
- 모델을 별도로 만들지 않고 요청시 multipart-formdata로 이미지 파일과 상호명을 동시에 받음
- pydantic의 경우 모델 생성시 기본 형식이 application/json이라 multipart와 맞지 않음
- 이런 이유로 함수에 직접 인자로 받음

```python
async def validate_receipt_v2(
    file: UploadFile = File(..., description="영수증 이미지 파일"),
    store_name: str = Form(..., description="검증할 상호명")
):
```
---
### 영수증 분석 스키마(응답)

```python
class ReceiptValidationResponse(BaseModel):
    """영수증 검증 응답"""
    success: bool = Field(..., description="API 요청 성공 여부 (비즈니스 로직 성공과는 별개)")
    process_time: float = Field(..., description="서버 프로세스 시간")
    is_valid: bool = Field(..., description="영수증 검증 결과 (상호명 일치 여부)")
    message: str = Field(..., description="결과 메시지 (성공, 이미지 아님, 텍스트 불일치 등)")
```

## 3. API 역할 및 연동 관계

### 3.1 시스템 아키텍처
```
USER
  ↕
Frontend 
  ↕
Backend 
  ├─→ ML API Server (FastAPI)
  │   ├─→ POST /api/v1/recommendations (식당 추천)
  │   ├─→ POST /api/v2/classify (특성 분석)
  │   └─→ POST /api/v1/validation-receipt (영수증 검증)
  ├─→ MySQL (사용자, 그룹, 회식 데이터)
  └─→ MongoDB (리뷰, 식당, 특성 데이터)
```

---

### 3.2 API별 역할 및 책임

#### 1) Recommendations API (`POST /api/v1/recommendations`)

**주요 기능**: 그룹 회식을 위한 맞춤형 식당 추천

**핵심 역할**:
- 그룹원들의 알레르기, 비선호 음식 필터링
- 회식 예산 및 날짜 고려
- 과거 리뷰 데이터 기반 선호도 분석
- 후보 식당 중 최적 매칭 계산
- 추천 사유 자동 생성

**입력 데이터**:
- `user_data` (List): 참여 사용자 정보 (알레르기, 비선호 음식 포함)
- `dining_data` (Dict): 회식 정보 (예산, 날짜, 투표 마감일)
- **MongoDB 내부 조회**: 
  - 리뷰 데이터 (`ReviewData`)
  - 후보 식당 데이터 (`RestaurantData`)

**출력 데이터**:
- `success`: 작업 성공 여부
- `process_time`: 서버 처리 시간
- `recommendations` (List): 추천 식당 목록 (최대 50개)
  - `restaurant_id`: 식당 고유 ID
  - `restaurant_name`: 식당 이름
  - `reasoning_description`: 추천 사유 (최대 500자)
  - `relevance_score`: 적합도 점수 (0.0 ~ 1.0)
  - `address_name`: 전체 지번 주소
- `total_count`: 추천된 식당 총 개수

**데이터 흐름**:
```
1. Backend → ML API: 추천 요청 전송 (user_data, dining_data)
2. ML API → MongoDB: 리뷰 및 후보 식당 데이터 조회
3. ML API 내부: 
   - 알레르기/비선호 필터링
   - 예산 범위 내 식당 필터링
   - 리뷰 기반 선호도 분석
   - 적합도 점수 계산 및 랭킹
4. ML API → Backend: 추천 결과 반환
5. Backend → Frontend: 최종 추천 목록 표시
```

---

#### 2) Classify API (`POST /api/v2/classify`)

**주요 기능**: 사용자 개인 특성 분석 및 선호도 키워드 추출

**핵심 역할**:
- 사용자가 입력한 자유 텍스트(기타 특성) 분석
- 그룹 참여 이력 및 회식 패턴 분석
- 선호도 키워드 자동 추출 (음식, 주류, 분위기 등)
- 감성 분석 (긍정/부정/중립)
- 개인화된 특성 프로필 생성

**입력 데이터**:
- `user_data` (Dict): 사용자 기본 정보
- `group_data` (List): 참여 그룹 데이터 목록
- `dining_data` (List): 회식 이력 데이터 목록
- **MongoDB 내부 조회**: 
  - `otherCharacteristics`: 사용자 기타 특성 텍스트

**출력 데이터**:
- `success`: 작업 성공 여부
- `process_time`: 서버 처리 시간
- `user_id`: 분석 대상 사용자 ID
- `otherCharacteristics`: 분석에 사용된 기타 특성 원문
- `analysis`: 분석 결과
  - `keywords` (List): 추출된 키워드 목록
    - `word`: 키워드
    - `category`: 분류 (음식, 주류, 분위기 등)
    - `sentiment`: 감정 (긍정, 부정, 중립)
  - `contents`: 분석 요약 (최대 300자)
- `created_at`: 분석 생성 일시

**데이터 흐름**:
```
1. Backend → ML API: 특성 분석 요청 전송
2. ML API → MongoDB: 사용자 기타 특성 텍스트 조회
3. ML API 내부:
   - 자연어 처리 (NLP)
   - 키워드 추출 및 카테고리 분류
   - 감성 분석 (Sentiment Analysis)
   - 그룹/회식 패턴 분석
4. ML API → Backend: 분석 결과 반환
5. Backend → MongoDB: 분석 결과 저장
6. Backend → Frontend: 사용자 프로필 업데이트
```

---

#### 3) Validation Receipt API (`POST /api/v1/validation-receipt`)

**주요 기능**: 영수증 이미지에서 상호명을 추출하여 실제 방문 식당과 일치 여부 검증

**핵심 역할**:
- 영수증 이미지 유효성 검사
- OCR을 통한 텍스트 추출
- 상호명 매칭 및 검증
- 검증 결과 메시지 생성

**입력 데이터**:
- `file` (multipart/form-data): 영수증 이미지 파일 (jpg, png, pdf 등)
- `store_name` (form field): 검증할 상호명 (문자열)

**출력 데이터**:
- `success`: API 요청 성공 여부
- `process_time`: 서버 처리 시간
- `is_valid`: 영수증 검증 결과 (상호명 일치 여부)
- `message`: 결과 메시지
  - 성공: "영수증 검증 성공: 상호명이 일치합니다."
  - 실패: "영수증 검증 실패: 상호명이 일치하지 않습니다. (감지된 상호명: XXX)"
  - 오류: "유효하지 않은 이미지 파일입니다." / "텍스트를 인식할 수 없습니다."

**데이터 흐름**:
```
1. Frontend → Backend: 영수증 이미지 + 상호명 업로드
2. Backend → ML API: 검증 요청 전송 (multipart/form-data)
3. ML API 내부:
   - 이미지 파일 유효성 검사
   - OCR 텍스트 추출
   - 상호명 매칭 알고리즘 수행
   - 검증 결과 생성
4. ML API → Backend: 검증 결과 반환
5. Backend → Frontend: 검증 결과 표시 (성공/실패)
```

---

### 3.3 데이터베이스 역할 분리

#### MySQL (관계형 데이터)
- **저장 데이터**: 사용자, 그룹, 회식 기본 정보
- **특징**: ACID 보장, 정규화된 구조화 데이터
- **사용 API**: 모든 API의 기본 메타데이터 조회

#### MongoDB (비정형 데이터)
- **저장 데이터**: 
  - 리뷰 데이터 (`ReviewData`)
  - 식당 정보 (`RestaurantData`)
  - 플랫폼 리뷰 (`RestaurantReviewData`)
  - 사용자 특성 분석 결과 (`ClassifyResponse`)
  - 사용자 기타 특성 텍스트 (`otherCharacteristics`)
- **특징**: 유연한 스키마, 대용량 텍스트 저장
- **사용 API**: 
  - Recommendations API (리뷰, 식당 데이터 조회)
  - Classify API (특성 데이터 조회/저장)

---

### 3.4 API 간 의존성 관계
```
Classify API 
    ↓ (사용자 특성 분석 결과 저장)
MongoDB
    ↓ (분석된 특성 데이터 활용)
Recommendations API
    ↓ (추천 결과 생성)
Backend → Frontend
```

**흐름 설명**:
1. 사용자가 회식 그룹 가입 시 → **Classify API** 호출
2. 분석된 특성이 MongoDB에 저장
3. 회식 일정 생성 시 → **Recommendations API** 호출
4. MongoDB에서 사용자 특성 + 리뷰 데이터 조합하여 추천 생성
5. 회식 완료 후 → **Validation Receipt API**로 방문 인증

## 4. API 호출 및 응답 예시

#### 엔드포인트 : `POST /api/v1/recommendations`

기능 : 그룹원들의 알레르기, 비선호 음식, 예산, 선호도 등을 분석하여 최적의 식당을 추천


**Request Body**:
```json
{
  "user_data": [
    {
      "id": "integer",
      "email": "string",
      "nickname": "string",
      "gender": "string",  // "MALE" | "FEMALE" | "OTHER"
      "age_group": "string",  // "TEENS" | "TWENTIES" | "THIRTIES" | "FORTIES" | "FIFTIES" | "SIXTIES_PLUS"
      "is_push_notification_allowed": "boolean",
      "created_at": "string",  // ISO 8601 (YYYY-MM-DDTHH:MM:SS.sssZ)
      "updated_at": "string",  // ISO 8601 (YYYY-MM-DDTHH:MM:SS.sssZ)
      "withdraw_at": "string",  // ISO 8601 (YYYY-MM-DDTHH:MM:SS.sssZ) or null
      "is_withdraw": "boolean",
      "allergies": ["string"],  // 예: ["LEGUMES", "SEAFOOD", "DAIRY"]
      "dislikes": ["string"]    // 예: ["SEAFOOD", "SPICY"]
    }
  ],
  "dining_data": [
    {
      "id": "integer",
      "groups_id": "integer",
      "dining_date": "string",  // ISO 8601 (YYYY-MM-DDTHH:MM:SS.sssZ)
      "vote_due_date": "string",  // ISO 8601 (YYYY-MM-DDTHH:MM:SS.sssZ)
      "budget": "integer",
      "created_at": "string"  // ISO 8601 (YYYY-MM-DDTHH:MM:SS.sssZ)
    }
  ]
}
```

**Request 예시**:
```json
{
  "user_data": [
    {
      "id": 123456,
      "email": "kim.minjun@company.com",
      "nickname": "맛집탐험가민준",
      "gender": "MALE",
      "age_group": "TWENTIES",
      "is_push_notification_allowed": true,
      "created_at": "2025-06-15T09:30:00.000Z",
      "updated_at": "2026-01-05T14:22:00.000Z",
      "withdraw_at": null,
      "is_withdraw": false,
      "allergies": ["SEAFOOD", "DAIRY"],
      "dislikes": ["SPICY", "ORGAN_MEAT"]
    },
    {
      "id": 123457,
      "email": "park.soyeon@company.com",
      "nickname": "채식러버소연",
      "gender": "FEMALE",
      "age_group": "THIRTIES",
      "is_push_notification_allowed": false,
      "created_at": "2025-08-20T11:15:00.000Z",
      "updated_at": "2026-01-03T10:10:00.000Z",
      "withdraw_at": null,
      "is_withdraw": false,
      "allergies": ["LEGUMES"],
      "dislikes": ["MEAT", "OILY_FOOD"]
    },
    {
      "id": 123458,
      "email": "lee.jihoon@company.com",
      "nickname": "고기킬러지훈",
      "gender": "MALE",
      "age_group": "TWENTIES",
      "is_push_notification_allowed": true,
      "created_at": "2025-09-10T16:45:00.000Z",
      "updated_at": "2025-12-28T20:30:00.000Z",
      "withdraw_at": null,
      "is_withdraw": false,
      "allergies": [],
      "dislikes": ["VEGETABLE"]
    },
    {
      "id": 123459,
      "email": "choi.yuna@company.com",
      "nickname": "디저트퀸유나",
      "gender": "FEMALE",
      "age_group": "TWENTIES",
      "is_push_notification_allowed": true,
      "created_at": "2025-07-05T13:20:00.000Z",
      "updated_at": "2026-01-07T09:15:00.000Z",
      "withdraw_at": null,
      "is_withdraw": false,
      "allergies": ["NUTS"],
      "dislikes": ["BITTER"]
    }
  ],
  "dining_data": [
    "id": 7890123,
    "groups_id": 4567,
    "dining_date": "2026-01-15T19:00:00+09:00",
    "vote_due_date": "2026-01-14T18:00:00+09:00",
    "budget": 50000,
    "created_at": "2026-01-07T10:30:00.000Z"
  ]
}
```

**Response (200 OK)**:
```json
{
  "groupId": "group_1",
  "dinnerId": "dining_1",
  "recommendations": [
    {
      "restaurant_name": "양우양꼬치",
      "restaurant_id": 23,
      "score": 0.87,
      "reasoning_description": "육류를 좋아하는 사람이 있고, 사이드로 마라탕 같은 매운 음식이 존재해서 회식으로 적합합니다."
    },
    {
      "restaurant_name": "판교마라탕",
      "restaurant_id": 23,
      "score": 0.73,
      "reason": "매운 걸 좋아하시는 분들이 많아 회식 장소로 적합합니다"
    }
  ],
  "totalCount": 30,
}
```


---

**엔드포인트**: `POST /api/v2/classify`

**기능**: 사용자의 특이사항(extra)을 긍정/부정/중립으로 분류하고 주요 키워드 추출


**Request Body**:
```json
{
  "user_data":[
      "id": "integer",
      "email": "string",
      "nickname": "string",
      "gender": "string",
      "age_group": "string",
      "is_push_notification_allowed": "boolean",
      "created_at": "string",
      "updated_at": "string",
      "withdraw_at": "string",
      "is_withdraw": "boolean",
      "allergies": ["string"],
      "dislikes": ["string"]
  ],
  "group_data":[  
	"id": "integer",
	"name": "string",
	"introduction": "string",
	"total_members": "integer",
	"created_at": "string"
  ],
  "dining_data": [
    "id": "integer",
    "groups_id": "integer",
    "dining_date": "string",  // ISO 8601 (YYYY-MM-DDTHH:MM:SS.sssZ)
    "vote_due_date": "string",  // ISO 8601 (YYYY-MM-DDTHH:MM:SS.sssZ)
    "budget": "integer",
    "created_at": "string"  // ISO 8601 (YYYY-MM-DDTHH:MM:SS.sssZ)
  ]
}
```

**Request 예시**:
```json
{
  "user_data": [
    "id": 123456,
    "email": "kim.minjun@company.com",
    "nickname": "맛집탐험가민준",
    "gender": "MALE",
    "age_group": "TWENTIES",
    "is_push_notification_allowed": true,
    "created_at": "2025-06-15T09:30:00.000Z",
    "updated_at": "2026-01-05T14:22:00.000Z",
    "withdraw_at": null,
    "is_withdraw": false,
    "allergies": ["SEAFOOD", "DAIRY"],
    "dislikes": ["SPICY", "ORGAN_MEAT"]
  ],
  "group_data": [
    "id": 7890,
    "name": "개발팀 회식모임",
    "introduction": "매주 금요일 저녁 회식을 함께하는 개발팀입니다",
    "total_members": 12,
    "created_at": "2025-03-10T10:00:00.000Z"
  ],
  "dining_data": [
    "id": 45678,
    "groups_id": 7890,
    "dining_date": "2026-01-15T18:30:00.000Z",
    "vote_due_date": "2026-01-13T17:00:00.000Z",
    "budget": 25000,
    "created_at": "2026-01-08T11:20:00.000Z"
  ]
}
```

**Response (200 OK)**:
```json
{
  "success": true,
  "process_time": 1.43,
  "user_id": 1,
  "otherCharacteristics": "매운 음식을 정말 좋아하고 소맥도 즐깁니다. 다만 기름진 음식은 피하고 싶어요.",
  "analysis": {
    "keywords": [
      {
        "word": "매운 음식",
        "category": "preference",
        "sentiment": "positive"
      },
      {
        "word": "소맥",
        "category": "beverage",
        "sentiment": "positive"
      },
      {
        "word": "기름진 음식",
        "category": "dislike",
        "sentiment": "negative"
      }
    ]
  },
  "created_at": "2026-01-08T11:20:00.000Z"
}
```

**엔드포인트**: `POST /api/v1/validation-reciept`

**기능**: 방문한 식당의 상호명과 영수증을 비교해서 참/거짓 요소 반환


**Request Body**:
```json
{
  "file": [binary],
  "store_name": "string"
}
```

**Request 예시**:
```json
{
  "file": file,
  "store_name": "양우양꼬치"
}
```

**Response (200 OK)**:
```json
{
  "success": true,
  "process_time": 1.43,
  "is_valid": true,
  "message": "영수증 일치"
}
```


#### FUNCTION_NAME 리스트

| Request Method | URL                         | FUNCTION_NAME            |
| -------------- | --------------------------- | ------------------------ |
| POST           | /api/v1/recommendations     | RESTAURANT_RECOMMEND<br> |
| POST           | /api/v2/classify            | CLASSIFY_STRING          |
| POST           | /api/v1/vallidation-receipt | VALIDATION_RECEIPT       |


#### Status Code

| Status Code | Message                               | Description   |
| ----------- | ------------------------------------- | ------------- |
| 200         | {FUNCTION_NAME}_SUCCESS               | 요청 성공         |
| 400         | {FUNCTION_NAME}_BAD_REQUEST           | 잘못된 요청 형식     |
| 500         | {FUNCTION_NAME}_INTERNAL_SERVER_ERROR | 서버 처리 중 오류 발생 |

