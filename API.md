# ML 모델 API 설계 문서

## 목차
1. [API 엔드포인트 목록](#1-api-엔드포인트-목록)
2. [상세 API 명세](#2-상세-api-명세)
3. [공통 에러 응답 형식](#3-공통-에러-응답-형식)
4. [서비스 아키텍처 연동 설명](#4-서비스-아키텍처-연동-설명)
5. [API 테스트 예시](#5-api-테스트-예시)

---

## 1. API 엔드포인트 목록

| HTTP Method | 엔드포인트 | 기능 설명 |
|-------------|-----------|----------|
| POST | `/api/v1/recommendations` | 그룹 선호도 기반 식당 추천 생성 |
| POST | `/api/v1/recommendations/reasoning` | 특정 식당 추천 이유 생성 |
| POST | `/api/v1/ranking` | 사용자 리뷰 기반 식당 점수 산출 |
| POST | `/api/v1/classify` | 사용자 특이사항의 감성 분석 및 키워드 추출 |
| POST | `/api/v1/analyze` | 그룹 간 유사도 및 성향 분석 |
| GET | `/api/v1/health` | API 서버 상태 확인 |

---

## 2. 상세 API 명세

### 2.1 그룹 추천 생성 API

**엔드포인트**: `POST /api/v1/recommendations`

**기능**: 그룹원들의 선호도, 알레르기, 기피음식 등을 분석하여 최적의 식당을 추천

**Request Body**:
```json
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

**Request 예시**:
```json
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

**Response (200 OK)**:
```json
{
  "groupId": "group_12345",
  "dinnerId": "dinner_67890",
  "recommendations": [
    {
      "storeName": "양우양꼬치",
      "score": 0.87,
      "address": "성남시 판교동...",
      "category": "중식"
    },
    {
      "storeName": "더착한곱창",
      "score": 0.73,
      "address": "성남시 판교동...",
      "category": "한식"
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

### 2.2 추천 이유 생성 API

**엔드포인트**: `POST /api/v1/recommendations/reasoning`

**기능**: 특정 식당이 해당 그룹에게 추천된 이유를 자연어로 생성

**Request Body**:
```json
{
  "groupId": "string",
  "dinnerId": "string",
  "storeName": "string",
  "groupInfo": {
    "memberCount": "integer",
    "averageAge": "number",
    "commonAllergies": ["string"],
    "commonDislikes": ["string"]
  },
  "storeInfo": {
    "category": "string",
    "priceRange": "string",
    "features": ["string"]
  }
}
```

**Request 예시**:
```json
{
  "groupId": "group_12345",
  "dinnerId": "dinner_67890",
  "storeName": "양우양꼬치",
  "groupInfo": {
    "memberCount": 5,
    "averageAge": 30,
    "commonAllergies": ["새우"],
    "commonDislikes": ["내장류"]
  },
  "storeInfo": {
    "category": "중식",
    "priceRange": "15000-25000",
    "features": ["단체석", "주차가능", "예약필수"]
  }
}
```

**Response (200 OK)**:
```json
{
  "groupId": "group_12345",
  "dinnerId": "dinner_67890",
  "storeName": "양우양꼬치",
  "reasoning": {
    "summary": "그룹 전체의 만족도가 높을 것으로 예상됩니다",
    "details": [
      "그룹원 중 해산물 알레르기가 있는 회원이 있어 중식이 안전한 선택입니다",
      "단체석이 구비되어 있어 5명이 편안하게 식사할 수 있습니다",
      "가격대가 적정하여 부담 없이 즐길 수 있습니다"
    ],
    "matchScore": 0.87
  }
}
```

---

### 2.3 리뷰 기반 랭킹 API

**엔드포인트**: `POST /api/v1/ranking`

**기능**: 그룹원들의 리뷰를 분석하여 식당의 점수 산출

**Request Body**:
```json
{
  "groupId": "string",
  "dinnerId": "string",
  "storeName": "string",
  "reviews": [
    {
      "userAttributes": {
        "userId": "integer",
        "gender": "string",
        "age": "integer",
        "allergies": ["string"],
        "dislike": ["string"],
        "extra": "string"
      },
      "userReview": "string"
    }
  ]
}
```

**Request 예시**:
```json
{
  "groupId": "group_12345",
  "dinnerId": "dinner_67890",
  "storeName": "양우양꼬치",
  "reviews": [
    {
      "userAttributes": {
        "userId": 1,
        "gender": "male",
        "age": 28,
        "allergies": ["땅콩"],
        "dislike": ["내장류"],
        "extra": "매운 음식 선호"
      },
      "userReview": "양념이 정말 맛있었고 양도 푸짐했어요. 다만 조금 매워서 순한맛도 있으면 좋겠어요."
    },
    {
      "userAttributes": {
        "userId": 2,
        "gender": "female",
        "age": 32,
        "allergies": [],
        "dislike": ["해산물"],
        "extra": "채식 위주"
      },
      "userReview": "채소 요리가 다양해서 좋았습니다. 직원분들도 친절하셨어요."
    }
  ]
}
```

**Response (200 OK)**:
```json
{
  "groupId": "group_12345",
  "dinnerId": "dinner_67890",
  "storeName": "양우양꼬치",
  "ranking": {
    "absoluteScore": 8.5,
    "maxScore": 10,
    "reviewCount": 2,
    "sentimentDistribution": {
      "positive": 0.75,
      "neutral": 0.15,
      "negative": 0.10
    },
    "groupCommons": {
      "positiveKeywords": ["맛있다", "푸짐하다", "친절하다"],
      "negativeKeywords": ["맵다"],
      "overallSentiment": "positive"
    }
  }
}
```

---

### 2.4 선호도 분류 및 키워드 추출 API

**엔드포인트**: `POST /api/v1/classify`

**기능**: 사용자의 특이사항(extra)을 긍정/부정/중립으로 분류하고 주요 키워드 추출

**Request Body**:
```json
{
  "userAttributes": {
    "userId": "integer",
    "gender": "string",
    "age": "integer",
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
    "age": 28,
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
    "sentiment": "mixed",
    "sentimentScores": {
      "positive": 0.6,
      "neutral": 0.1,
      "negative": 0.3
    },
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
    ],
    "extractedPreferences": {
      "likes": ["매운맛", "소주+맥주"],
      "dislikes": ["기름진음식"]
    }
  }
}
```

---

### 2.5 그룹 분석 API

**엔드포인트**: `POST /api/v1/analyze`

**기능**: 여러 그룹 간 유사도를 계산하고 공통 성향 분석

**Request Body**:
```json
{
  "groupInfo": [
    {
      "groupId": "string",
      "groupAttributes": [
        {
          "userId": "integer",
          "gender": "string",
          "age": "integer",
          "allergies": ["string"],
          "dislike": ["string"],
          "extra": "string"
        }
      ]
    }
  ]
}
```

**Request 예시**:
```json
{
  "groupInfo": [
    {
      "groupId": "group_12345",
      "groupAttributes": [
        {
          "userId": 1,
          "gender": "male",
          "age": 28,
          "allergies": ["땅콩"],
          "dislike": ["내장류"],
          "extra": "매운 음식 선호"
        },
        {
          "userId": 2,
          "gender": "female",
          "age": 32,
          "allergies": [],
          "dislike": ["해산물"],
          "extra": "채식 위주"
        }
      ]
    },
    {
      "groupId": "group_67890",
      "groupAttributes": [
        {
          "userId": 3,
          "gender": "male",
          "age": 30,
          "allergies": [],
          "dislike": ["유제품"],
          "extra": "고기 좋아함"
        }
      ]
    }
  ]
}
```

**Response (200 OK)**:
```json
{
  "analysis": {
    "totalGroups": 2,
    "similarities": [
      {
        "group1": "group_12345",
        "group2": "group_67890",
        "similarityScore": 0.45,
        "commonAttributes": {
          "ageRange": "20-30대",
          "sharedAllergies": [],
          "sharedDislikes": []
        }
      }
    ],
    "groupCommons": {
      "mostCommonAllergies": ["땅콩"],
      "mostCommonDislikes": ["내장류", "해산물"],
      "ageDistribution": {
        "20s": 0.33,
        "30s": 0.67
      },
      "dietaryPatterns": [
        "채식 선호 그룹 존재",
        "육식 선호 그룹 존재",
        "매운맛 선호 경향"
      ]
    },
    "recommendations": {
      "suitableForAllGroups": ["한식당", "뷔페"],
      "groupSpecificRecommendations": {
        "group_12345": ["채식 레스토랑", "중식당"],
        "group_67890": ["고깃집", "스테이크 하우스"]
      }
    }
  }
}
```

---

### 2.6 헬스 체크 API

**엔드포인트**: `GET /api/v1/health`

**기능**: API 서버 상태 및 모델 로드 상태 확인

**Response (200 OK)**:
```json
{
  "status": "healthy",
  "timestamp": "2025-01-07T10:30:00Z",
  "services": {
    "recommendationModel": "loaded",
    "sentimentModel": "loaded",
    "database": "connected"
  },
  "version": "1.0.0"
}
```

---

## 3. 공통 에러 응답 형식

모든 API는 다음과 같은 통일된 에러 형식을 사용합니다:
```json
{
  "error": "ERROR_CODE",
  "message": "Human-readable error message",
  "details": {
    "field": "problematic field name (optional)",
    "constraint": "constraint that was violated (optional)"
  },
  "timestamp": "2025-01-07T10:30:00Z",
  "path": "/api/v1/recommendations"
}
```

### HTTP 상태 코드

| 코드 | 의미 | 사용 예시 |
|------|------|----------|
| 200 | OK | 정상 처리 |
| 400 | Bad Request | 잘못된 입력 형식 |
| 401 | Unauthorized | 인증 실패 |
| 404 | Not Found | 리소스 없음 |
| 422 | Unprocessable Entity | 비즈니스 로직 검증 실패 |
| 500 | Internal Server Error | 서버 내부 오류 |
| 503 | Service Unavailable | 모델 로드 실패 또는 과부하 |

### 주요 에러 코드
```python
# 클라이언트 에러 (4xx)
INVALID_INPUT = "입력 데이터 형식 오류"
MISSING_REQUIRED_FIELD = "필수 필드 누락"
INVALID_USER_ATTRIBUTE = "사용자 속성 값이 유효하지 않음"
EMPTY_GROUP = "그룹원이 최소 1명 이상 필요"

# 서버 에러 (5xx)
MODEL_INFERENCE_FAILED = "모델 추론 실패"
MODEL_NOT_LOADED = "모델이 로드되지 않음"
DATABASE_ERROR = "데이터베이스 연결 오류"
TIMEOUT = "처리 시간 초과"
```