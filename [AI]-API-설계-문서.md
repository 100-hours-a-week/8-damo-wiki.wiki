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
| POST        | `/api/v1/classify`                  | 입력된 데이터 기반으로 사용자 특성을 분석


## 2. API 입출력 명세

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

#### 기본 공통 스키마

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

#### Request 스키마

```python
class RecommendationRequest(BaseModel):
    """그룹 추천 요청"""
   
class ReasoningRequest(BaseModel):
   """추천 이유 생성"""


#### Response 스키마

```python

``` 

class ReviewRequest(BaseModel):
   """리뷰 데이터"""
```

#### 에러 응답 스키마

```python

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
| POST           | /api/v1/classify        | CLASSIFY_STRING          |


#### Status Code

| Status Code | Message                               | Description   |
| ----------- | ------------------------------------- | ------------- |
| 200         | {FUNCTION_NAME}_SUCCESS               | 요청 성공         |
| 400         | {FUNCTION_NAME}_BAD_REQUEST           | 잘못된 요청 형식     |
| 500         | {FUNCTION_NAME}_INTERNAL_SERVER_ERROR | 서버 처리 중 오류 발생 |

