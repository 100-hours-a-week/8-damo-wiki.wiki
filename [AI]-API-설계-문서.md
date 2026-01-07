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
| POST        | `/api/v1/classify`                  | 사용자 특이사항의 감성 분석 및 키워드 


## 2. API 입출력 명세

### 스키마 구조

#### Enum
```python
class Gender(str, Enum):
    """성별"""
    MALE = "male"
    FEMALE = "female"
    OTHER = "other"

class Sentiment(str, Enum):
    """감성 분석 결과"""
    POSITIVE = "positive"
    NEGATIVE = "negative"

class KeywordCategory(str, Enum):
    """키워드 카테고리"""
    PREFERENCE = "preference"
    DISLIKE = "dislike"
    BEVERAGE = "beverage"
    COOKING_METHOD = "cooking_method"
    SPICE_LEVEL = "spice_level"

class ServiceStatus(str, Enum):
    """서비스 상태"""
    HEALTHY = "healthy"
    DEGRADED = "degraded"
    DOWN = "down"

```

#### 기본 공통 스키마

```python
class UserAttributes(BaseModel):
    """사용자 속성 정보 (공통)"""
    userId: int = Field(..., description="사용자 ID", ge=1)
    gender: Gender = Field(..., description="성별")
    age: int = Field(..., description="나이", ge=1, le=120)
    allergies: List[str] = Field(default_factory=list, description="알레르기 목록")
    dislike: List[str] = Field(default_factory=list, description="기피 음식 목록")
    extra: str = Field(default="", description="추가 특이사항 및 선호도")

class GroupAttributes(BaseModel):
    """그룹 속성 (여러 사용자 포함)"""
    groupId: str = Field(..., description="그룹 ID")
    groupAttributes: List[UserAttributes] = Field(
        ..., 
        min_items=1, 
        description="그룹 구성원 속성 목록"
    )

class StoreInfo(BaseModel):
    """식당 정보"""

class GroupInfo(BaseModel):    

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

