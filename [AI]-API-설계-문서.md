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
    email: str = Field(..., max_length=100, description="소셜 가입 계정 이메일")
    password: Optional[str] = Field(None, max_length=255, description="SHA256 암호화된 비밀번호")
    nickname: str = Field(
        ..., 
        min_length=1, 
        max_length=10, 
        pattern=r'^[^\s!@#$%^&*(),.?":{}|<>]*$',
        description="닉네임 (1-10자, 공백 및 특수문자 금지)"
    )
    gender: Gender = Field(..., description="성별 (MALE, FEMALE)")
    age_group: AgeGroup = Field(..., description="연령대")
    is_push_notification_allowed: bool = Field(default=False, description="푸시 알림 허용 여부")
    created_at: datetime = Field(..., description="생성 일시")
    updated_at: datetime = Field(..., description="수정 일시")
    withdraw_at: Optional[datetime] = Field(None, description="사용자 탈퇴 일시")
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
    status: DiningStatus = Field(..., description="회식의 진행 상태")
    created_at: datetime = Field(..., description="생성 일시")
```
---
### 추천스키마(요청, 식당 아이템, 응답)

```python
class RecommendationRequest(BaseModel):
    """식당 추천 요청"""
    group_id: str = Field(..., description="회식 그룹 ID")
    dinner_id: str = Field(..., description="회식 ID")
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
    address: str = Field(..., description="식당 주소")

class RecommendationResponse(BaseModel):
    """식당 추천 응답"""
    success: bool = Field(..., description="작업 성공 여부")
    precess_time: float = Field(..., description="서버 프로세스 시간")
    group_id: str = Field(..., description="회식 그룹 ID")
    dinner_id: str = Field(..., description="회식 ID")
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
    rating: int = Field(..., ge=0, le=5, description="별점 (tinyint)")
    comment: Optional[str] = Field(None, description="리뷰 상세 내용 (text)")
    created_at: datetime = Field(..., description="생성 일시")

```
---
### 추천스키마(식당 데이터)
```python
class RestaurantData(BaseModel):
    """식당 데이터 모델 (카카오 로컬 API 기반)"""
    address_name: str = Field(..., description="전체 지번 주소")
    category_group_code: str = Field(..., description="카테고리 그룹 코드 (예: FD6)")
    category_group_name: str = Field(..., description="카테고리 그룹 명 (예: 음식점)")
    category_name: str = Field(..., description="카테고리 이름")
    distance: str = Field(..., description="중심좌표로부터의 거리 (단위: m)")
    id: str = Field(..., description="식당 ID")
    phone: str = Field(..., description="전화번호")
    place_name: str = Field(..., description="식당 이름")
    place_url: str = Field(..., description="식당 상세 페이지 URL")
    road_address_name: str = Field(..., description="전체 도로명 주소")
    x: str = Field(..., description="X 좌표 (경도, Longitude)")
    y: str = Field(..., description="Y 좌표 (위도, Latitude)")
    category_type: str = Field(..., description="카테고리 타입 (예: 음식점)")
    reviews: List[RestaurantReviewData] = Field(default_factory=list, description="식당 리뷰 목록")

```
---
### 추천스키마(식당 리뷰 데이터 - 플랫폼 리뷰)
```python
class RestaurantReviewData(BaseModel):
    """식당별 개별 리뷰 데이터 모델 (크롤링 데이터 등)"""
    nickname: str = Field(..., description="리뷰어 닉네임")
    rating: int = Field(..., description="평점")
    average_rating: int = Field(..., description="리뷰어 평균 평점")
    follower: int = Field(..., description="리뷰어 팔로워 수")
    created_at: datetime = Field(..., description="리뷰 생성 일시")
    content: str = Field(..., description="리뷰 내용")
    image_url: List[str] = Field(default_factory=list, description="이미지 URL 목록")
    like: int = Field(..., description="좋아요 수")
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
    precess_time: float = Field(..., description="서버 프로세스 시간")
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

## 3. API 역할 및 연동 관계


## 4. API 호출 및 응답 예시

#### 엔드포인트 : `POST /api/v1/recommendations`

기능 : 그룹원들의 알레르기, 비선호 음식, 예산, 선호도 등을 분석하여 최적의 식당을 추천


**Request Body**:
```json
{
  "groupId": "string",
  "diningId": "string",
  "reservationDate": "2025-01-15T19:00:00+09:00",
  "budget": "integer",
  "participantCount": "integer",
  "groupAttributes": [
    {
      "userId": "integer",
      "gender": "string",  // "male" | "female"
      "age": "string",
      "allergies": ["string"],  // 빈 배열 가능
      "dislike": ["string"],    // 빈 배열 가능
      "extra": "string"         // 추가 특이사항
    }
  ]
}
```

**Request 예시**:
```json
{
  "groupId": "group_1",
  "dinnerId": "dining_1",
  "reservationDate": "2025-01-15T19:00:00+09:00",
  "budget": "100000",
  "participantCount": "2",
  "groupAttributes": [
    {
      "userId": 1,
      "gender": "male",
      "age": "20대",
      "allergies": ["땅콩", "새우"],
      "dislike": ["내장류"],
      "extra": "매운 음식을 좋아합니다"
    },
    {
      "userId": 2,
      "gender": "female",
      "age": "30대",
      "allergies": [],
      "dislike": ["해산물"],
      "extra": "육류를 선호, 매운 걸 잘먹음"
    }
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
      "storeName": "양우양꼬치",
      "score": 0.87,
      "address": "성남시 판교동...",
      "reason": "육류를 좋아하는 사람이 있고, 사이드로 마라탕 같은 매운 음식이 존재해서 회식으로 적합합니다."
    },
    {
      "storeName": "판교마라탕",
      "score": 0.73,
      "address": "성남시 판교동...",
      "reason": "매운 걸 좋아하시는 분들이 많아 회식 장소로 적합합니다"
    }
  ],
  "totalCount": 30,
  "generatedAt": "2025-01-07T10:30:00Z"
}
```

**Error Response (400 Bad Request)**:
```json
{
  "error": "INVALID_INPUT",
  "message": "groupAttributes must contain at least one member",
  "details": {
    "field": "groupAttributes",
    "constraint": "minItems: 1"
  }
}
```




---

**엔드포인트**: `POST /api/v1/classify`

**기능**: 사용자의 특이사항(extra)을 긍정/부정/중립으로 분류하고 주요 키워드 추출


**Request Body**:
```json
{
  "userAttributes": {
    "userId": "integer",
    "gender": "string",
    "age": "string",
    "allergies": ["string"],
    "dislike": ["string"],
    "extra": "string"
  }
}
```

**Request 예시**:
```json
{
  "userAttributes": {
    "userId": 1,
    "gender": "male",
    "age": "20대",
    "allergies": ["땅콩", "새우"],
    "dislike": ["내장류"],
    "extra": "매운 음식을 정말 좋아하고 소맥도 즐깁니다. 다만 기름진 음식은 피하고 싶어요."
  }
}
```

**Response (200 OK)**:
```json
{
  "userId": 1,
  "extra": "매운 음식을 정말 좋아하고 소맥도 즐깁니다. 다만 기름진 음식은 피하고 싶어요.",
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
  }
}
```

#### FUNCTION_NAME 리스트

| Request Method | URL                     | FUNCTION_NAME            |
| -------------- | ----------------------- | ------------------------ |
| POST           | /api/v1/recommendations | RESTAURANT_RECOMMEND<br> |
| POST           | /api/v2/classify        | CLASSIFY_STRING          |


#### Status Code

| Status Code | Message                               | Description   |
| ----------- | ------------------------------------- | ------------- |
| 200         | {FUNCTION_NAME}_SUCCESS               | 요청 성공         |
| 400         | {FUNCTION_NAME}_BAD_REQUEST           | 잘못된 요청 형식     |
| 500         | {FUNCTION_NAME}_INTERNAL_SERVER_ERROR | 서버 처리 중 오류 발생 |

