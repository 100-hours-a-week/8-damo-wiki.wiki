작성일 : 2026년 1월 8일<br>
수정일 : 2026년 1월 27일<br>
작성자 : [jerry.kim](https://github.com/KT20201224), [hayden.jeong](https://github.com/james0103)

> [!IMPORTANT]
> 2026/01/27 업데이트<br>
> (수정) [API 엔드포인트 목록](#1-api-엔드포인트-목록) MVP에 맞게 엔드포인트 규칙 수정<br>

---
## 목차
1. [API 엔드포인트 목록](#1-api-엔드포인트-목록)
2. [API 입출력 명세](#2-api-입출력-명세)
3. [API 역할 및 연동 관계](#3-api-역할-및-연동-관계)
4. [API 요청 및 응답 예시](#4-api-요청-및-응답-예시)


---

## 1. API 엔드포인트 목록

| HTTP Method | 엔드포인트                             | 기능 설명                    |
| ----------- | ----------------------------------- | ------------------------ |
| POST        | `/ai/api/v1/update_persona_db`      | 사용자 데이터로 Persona 업데이트
| POST        | `/ai/api/v1/recommendations`        | 식당 추천시 호출하는 API
| POST        | `/ai/api/v1/analyze_refresh`        | 사용자가 재추천을 원할 경우 호출하는 API
| POST        | `/ai/api/v2/validate_receipt`       | 영수증 OCR 검수시 사용하는 API


## 2. API 입출력 명세

### 2-1) 공통 Enum
여러 API에서 공통으로 사용하는 기준 값(Enum) 목록입니다.
- 알레르기 타입
- 성별
- 연령대
- 음식 기피 유형

<details>
<summary>Pydantic 모델 상세보기</summary>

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
</details>

---

### 2-2) 사용자 페르소나

사용자의 기본 정보와 리뷰 데이터를 기반으로 페르소나를 생성 또는 갱신하는 API입니다.

#### 2-2-1. 사용자 기본 데이터

사용자의 인적 정보 및 음식 선호 정보를 포함합니다.

<details>
<summary>Pydantic 모델 상세보기</summary>

```python
class UserData(BaseModel):
    """사용자 데이터 모델(사용자 특이사항은 별도의 mongoDB에서 조회)"""
    model_config = ConfigDict(alias_generator=to_camel, populate_by_name=True)
    id: int = Field(
        ...,
        description="사용자 테이블의 PK (snowflake)",
        json_schema_extra={"example": 123456789},
    )
    nickname: str = Field(
        min_length=2,
        max_length=10,
        pattern=r'^[^\s!@#$%^&*(),.?":{}|<>]*$',
        description="닉네임 (2-10자, 공백 및 특수문자 금지)",
    )
    gender: Gender = Field(..., description="성별 (MALE, FEMALE)")
    age_group: AgeGroup = Field(..., description="연령대")
    allergies: List[AllergyType] = Field(..., description="알레르기 정보 목록")
    like_food_categories_id: List[str] = Field(
        ..., description="좋아하는 음식 카테고리 ID 목록"
    )
    categories_id: List[str] = Field(..., description="음식 카테고리 ID 목록")
    other_characteristics: str = Field(..., description="기타 특이사항")
```
</details>

#### 2-2-2. 사용자 리뷰 데이터

사용자가 작성한 식당 리뷰 정보입니다.

<details>
<summary>Pydantic 모델 상세보기</summary>

```python
class ReviewData(BaseModel):
    """리뷰 데이터 모델"""
    model_config = ConfigDict(alias_generator=to_camel, populate_by_name=True)
    restaurant_id: str = Field(..., description="식당 ID")
    user_id: int = Field(..., description="사용자 ID")
    rating: int = Field(..., description="평점")
    comment: str = Field(..., description="리뷰 내용")
```
</details>

#### 2-2-3. 페르소나 API 요청/응답
> [!TIP] 
> **요청**<br>
> 사용자 기본 데이터<br>
> 리뷰 데이터 리스트<br>

> [!TIP] 
> **응답**<br>
> 처리 성공 여부<br>
> 대상 사용자 ID<br>

<details>
<summary>Pydantic 모델 상세보기</summary>

```python
# UserData Request
class UserDataRequest(BaseModel):
    """
    페르소나 업데이트를 위한 사용자 데이터 요청 모델입니다.
    """

    model_config = ConfigDict(alias_generator=to_camel, populate_by_name=True)
    user_data: UserData = Field(..., description="업데이트할 사용자 데이터")
    review_data: List[ReviewData] = Field(..., description="리뷰 데이터 리스트")

# UserData Response
class UserDataResponse(BaseModel):
    """
    페르소나 업데이트 결과 응답 모델입니다.
    처리 결과 상태와 소요 시간, 대상 사용자 ID를 포함합니다.
    """

    model_config = ConfigDict(alias_generator=to_camel, populate_by_name=True)
    success: bool = Field(
        ..., description="API 호출 성공 여부 (true: 성공, false: 실패)"
    )
    user_id: int = Field(
        ..., description="성공적으로 처리된 사용자의 고유 ID (Snowflake ID)"
    )
```
</details>

---

### 2-3) 식당 추천

회식 정보와 사용자 목록을 입력받아 조건에 맞는 식당을 추천합니다.

#### 2-3-1. 회식 데이터

회식 일자
예산
대상 그룹

<details>
<summary>Pydantic 모델 상세보기</summary>

```python
class DiningData(BaseModel):
    """회식 데이터 모델"""
    model_config = ConfigDict(alias_generator=to_camel, populate_by_name=True)
    dining_id: int = Field(
        ...,
        description="회식 테이블의 PK (snowflake)",
        json_schema_extra={"example": 1234567890},
    )
    groups_id: int = Field(..., description="그룹 테이블의 PK")
    dining_date: datetime = Field(..., description="회식 진행 날짜")
    budget: int = Field(..., description="회식 진행 예산")

```
</details>

#### 2-3-2. 추천 식당 아이템

식당 ID
추천 사유 (자연어 설명)

<details>
<summary>Pydantic 모델 상세보기</summary>

```python
# RecommendedItem
class RecommendedItem(BaseModel):
    """추천 식당 아이템"""
    model_config = ConfigDict(alias_generator=to_camel, populate_by_name=True)
    restaurant_id: str = Field(..., description="식당 식별자")
    reasoning_description: str = Field(..., max_length=500, description="추천 사유")
```
</details>

#### 2-3-3. 추천 API 요청/응답

> [!TIP] 
> **요청**<br>
> 회식 데이터<br>
> 사용자 ID 리스트<br>

> [!TIP] 
> **응답**<br>
> 추천 횟수<br>
> 추천 식당 리스트<br>

<details>
<summary>Pydantic 모델 상세보기</summary>

```python
# Recommendation Request
class RecommendationRequest(BaseModel):
    """
    추천을 위한 사용자 데이터 요청 모델입니다.
    회식 데이터와 사용자 데이터를 함께 전달받아 처리합니다.
    """

    model_config = ConfigDict(alias_generator=to_camel, populate_by_name=True)

    dining_data: DiningData = Field(..., description="회식 데이터")
    user_ids: List[int] = Field(..., description="추천할 사용자 id 리스트")

# Recommendation Response
class RecommendationResponse(BaseModel):
    """
    추천 결과 응답 모델입니다.
    처리 결과 상태와 소요 시간, 추천 식당 정보 상위 5개를 포함합니다.
    """

    model_config = ConfigDict(alias_generator=to_camel, populate_by_name=True)

    recommendation_count: int = Field(..., description="추천된 횟수")
    recommended_items: List[RecommendedItem] = Field(
        ..., description="추천 식당 정보 상위 5개"
    )
```
</details>

---

### 2-4) 식당 스키마
AI 엔진 내부에서 사용될 식당 데이터 구조

<details>
<summary>Pydantic 모델 상세보기</summary>

```python
class BusinessHour(BaseModel):
    """영업 시간 모델"""

    model_config = ConfigDict(alias_generator=to_camel, populate_by_name=True)

    day: str = Field(..., description="요일 (예: 월, 화, 수...)")
    time: str = Field(..., description="영업 시간 (예: 16:30 - 02:00)")
    last_order: str = Field(default="", description="라스트 오더 시간")


class Menu(BaseModel):
    """식당 메뉴 정보 모델"""

    model_config = ConfigDict(alias_generator=to_camel, populate_by_name=True)

    title: str = Field(..., description="메뉴 이름")
    price: Optional[int] = Field(default=None, description="메뉴 가격")
    description: str = Field(default="", description="메뉴 상세 설명")
    image_url: List[str] = Field(default_factory=list, description="메뉴 이미지 URL 리스트")


class ReviewKeyword(BaseModel):
    """식당 리뷰 분석 키워드 모델"""

    model_config = ConfigDict(alias_generator=to_camel, populate_by_name=True)

    keyword: str = Field(..., description="키워드 내용")
    count: int = Field(..., description="키워드 언급 빈도/횟수")


class Restaurant(BaseModel):
    """식당 전체 정보 모델"""

    model_config = ConfigDict(alias_generator=to_camel, populate_by_name=True)

    address_name: str = Field(..., description="지번 주소")
    category_group_name: str = Field(..., description="카테고리 그룹 이름 (예: 음식점)")
    category_detail: str = Field(..., description="상세 업종 카테고리 (예: 치킨)")
    phone: str = Field(default="", description="전화번호")
    place_name: str = Field(..., description="식당 이름")
    place_url: str = Field(..., description="카카오맵 상세 페이지 URL")
    road_address_name: str = Field(..., description="도로명 주소")
    x: str = Field(..., description="경도 (longitude)")
    y: str = Field(..., description="위도 (latitude)")
    review_count: int = Field(default=0, description="리뷰 총 개수")
    review_ids: List[str] = Field(default_factory=list, description="리뷰 PK 리스트")
    is_naver_available: bool = Field(default=False, description="네이버 예약/정보 가용 여부")
    naver_url: str = Field(default="", description="네이버 플레이스 URL")
    shop_url: str = Field(default="", description="매장 홈페이지 URL")
    business_hour: List[BusinessHour] = Field(
        default_factory=list, description="요일별 영업 시간 리스트"
    )
    amenities: List[str] = Field(default_factory=list, description="편의 시설 정보 (예: 주차, 포장)")
    menu_count: int = Field(default=0, description="등록된 메뉴 총 개수")
    menus: List[Menu] = Field(default_factory=list, description="메뉴 상세 정보 리스트")
    restaurant_review_keywords: List[ReviewKeyword] = Field(
        default_factory=list, description="네이버/카카오 리뷰 키워드 통계 리스트"
    )

```

</details>

---

## 3. API 역할 및 연동 관계

### 3-1) 시스템 아키텍처
```
USER
  ↕
Frontend 
  ↕
Backend 
  ├─→ ML API Server (FastAPI)
  │   ├─→ POST ai/api/v1/update_persona_db (페르소나 업데이트)
  │   ├─→ POST ai/api/v1/recommendation    (식당 추천)
  │   └─→ POST ai/api/v1/analyze_refresh   (식당 재추천)
  ├─→ MySQL (사용자, 그룹, 회식 데이터)
  └─→ MongoDB (리뷰, 식당, 특성 데이터)
```

---

### 3-2) 데이터베이스 역할 분리

#### MySQL (관계형 데이터)
- **저장 데이터**: 사용자, 그룹, 회식 기본 정보
- **특징**: ACID 보장, 정규화된 구조화 데이터
- **사용 API**: 모든 API의 기본 메타데이터 조회

#### MongoDB (비정형 데이터)
- **저장 데이터**: 
  - 식당 정보 (`RestaurantData`)
  - 플랫폼 리뷰 (`ReviewData`)
  - 사용자 페르소나 (`Persona`)
- **특징**: 유연한 스키마, 대용량 텍스트 저장
- **사용 API**: AI 분석시 내부에서 연결해서 사용

---

## 4. API 요청 및 응답 예시

#### - 엔드포인트 : `POST ai/api/v1/update_persona_db`

기능 : 사용자 데이터로 Persona를 업데이트하는 API(회원가입시, 리뷰 작성시 호출)

<details>
<summary>요청 예시</summary>

```json
{
  "userData": {
    "id": 123456789,
    "nickname": "코딩하는미식가",
    "gender": "MALE",
    "ageGroup": "THIRTIES",
    "allergies": ["SHRIMP", "NUTS"],
    "likeFoodCategoriesId": ["cate_001", "cate_005"],
    "categoriesId": ["korean", "western"],
    "otherCharacteristics": "매운 음식을 잘 못 먹고 조용한 분위기를 선호함"
  },
  "reviewData": [
    {
      "restaurantId": "rest_98765",
      "userId": 123456789,
      "rating": 5,
      "comment": "인근주민 미금점의 퐁듀통닭은 정말 환상적이었어요! 치즈가 아주 풍부합니다."
    }
  ]
}
```
</details>

<details>
<summary>응답 예시</summary>

```json
{
  "success": true,
  "userId": 123456789
}
```
</details>

#### - 엔드포인트 : `POST ai/api/v1/recommendations`

기능 : 식당 추천시 호출하는 API로 내부 그래프 처리 후 최종 5개의 식당 정보를 반환합니다.

<details>
<summary>요청 예시</summary>

```json
{
  "diningData": {
    "diningId": 1234567890,
    "groupsId": 98765,
    "diningDate": "2026-01-30T19:00:00",
    "budget": 200000
  },
  "userIds": [123456789, 223456789, 323456789]
}

```
</details>

<details>
<summary>응답 예시</summary>

```json
{
  "recommendationCount": 1,
  "recommendedItems": [
    {
      "restaurantId": "kakao_1436837482",
      "reasoningDescription": "참여 인원 중 2명이 치킨을 선호하며, 모든 멤버의 알레르기(새우, 견과류)로부터 안전한 메뉴를 보유하고 있습니다. 또한 30대 남성들이 선호하는 '가성비' 키워드가 높은 곳입니다."
    },
    {
      "restaurantId": "naver_1287675340",
      "reasoningDescription": "예산 범위 내에서 풍성한 메뉴 구성이 가능하며, '단체 모임하기 좋아요'라는 리뷰가 많아 이번 회식 장소로 적합합니다."
    },
    {
      "restaurantId": "kakao_998877665",
      "reasoningDescription": "조용한 분위기를 선호하는 사용자의 특성을 고려하여 별도의 룸 예약이 가능한 식당으로 추천드립니다."
    }
  ]
}

```
</details>

#### - 엔드포인트 : `POST ai/api/v1/analyze_refresh`

기능 : 식당 재추천시 호출하는 API로 내부 그래프 처리 후 최종 5개의 식당 정보를 반환합니다.

> [!NOTE]
> **요청 및 응답은 /recommendations와 동일함**

---

#### Status Code

| Status Code | Message                               | Description   |
| ----------- | ------------------------------------- | ------------- |
| 200         | {FUNCTION_NAME}_SUCCESS               | 요청 성공         |
| 400         | {FUNCTION_NAME}_BAD_REQUEST           | 잘못된 요청 형식     |
| 500         | {FUNCTION_NAME}_INTERNAL_SERVER_ERROR | 서버 처리 중 오류 발생 |

