## 목차
1. [API 엔드포인트 목록](#1-api-엔드포인트-목록)
2. [API 입출력 명세](#2-api-입출력-명세)
3. [API 역할 및 연동 관계](#3-api-역할-및-연동-관계)
4. [API 호출 및 응답 예시](#4-api-호출-및-응답-예시)


---

## 1. API 엔드포인트 목록

| HTTP Method | 엔드포인트                             | 기능 설명                    |
| ----------- | ----------------------------------- | ------------------------ |
| POST        | `/api/v1/recommendations`           | 그룹 선호도 기반 식당 추천 생성       |
| POST        | `/api/v1/recommendations/reasoning` | 특정 식당 추천 이유 생성           |
| POST        | `/api/v1/ranking`                   | 사용자 리뷰 기반 식당 점수 산출       |
| POST        | `/api/v1/classify`                  | 사용자 특이사항의 감성 분석 및 키워드 추출 |
| POST        | `/api/v1/analyze`                   | 그룹 간 유사도 및 성향 분석 |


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

엔드포인트 : `POST /api/v1/recommendations`

기능 : 그룹원들의 알레르기, 비선호 음식, 선호도 등을 분석하여 최적의 식당을 추천

**Request Body:**
```JSON
{
  "groupId": "string",
  "dinnerId": "string",
  "groupAttributes": [
    {
      "userId": "integer",
      "gender": "string",  // "male" | "female" | "other"
      "age": "integer",
      "allergies": ["string"],  // 빈 배열 가능
      "dislike": ["string"],    // 빈 배열 가능
      "extra": "string"         // 추가 특이사항
    }
  ]
}
```

**Request 예시:**
```JSON
{
  "groupId": "group_12345",
  "dinnerId": "dinner_67890",
  "groupAttributes": [
    {
      "userId": 1,
      "gender": "male",
      "age": 28,
      "allergies": ["땅콩", "새우"],
      "dislike": ["내장류"],
      "extra": "매운 음식을 좋아합니다"
    },
    {
      "userId": 2,
      "gender": "female",
      "age": 32,
      "allergies": [],
      "dislike": ["해산물"],
      "extra": "채식 위주 선호"
    }
  ]
}
```
