# Rest API 설계 Best Practice

“다모(그룹 참여자의 개인 특성을 분석하여 회식 장소를 추천하는 서비스)”의 REST API를 설계하면서 RESTful 원칙을 실제로 적용해보았습니다. 이 글에서는 프로젝트를 진행하며 학습하고 적용한 REST API 설계 원칙들을 작성했습니다.

## 📐 핵심 설계 원칙

### 1. 리소스 중심 URL 설계

**원칙: 명사를 사용**

REST API의 가장 중요한 원칙 중 하나는 URL에 동사를 사용하지 않는 것입니다. HTTP Method 자체가 동작을 나타내기 때문입니다.

### ❌ 나쁜 예

```
POST /api/v1/createGroup
GET /api/v1/getUser/123
DELETE /api/v1/deleteReview/456
```

### ✅ 좋은 예

```
POST /api/v1/groups
GET /api/v1/users/123
DELETE /api/v1/reviews/456
```

**실전 적용 사례:**

```
# 그룹 참여 - 동사(join)를 사용하지 않음
POST /api/v1/users-groups
{
  "groupId": 1
}

# 회식 생성 - 리소스의 계층 구조 표현
POST /api/v1/groups/{groupId}/dining

# 리뷰 작성 - 식당 리소스 하위의 리뷰 컬렉션
POST /api/v1/restaurants/{restaurantId}/reviews
```

### 2. URL 명명 규칙 (Naming Conventions)

### 복수형 명사 사용

컬렉션을 나타내는 리소스는 복수형을 사용합니다.

```
✅ GET /api/v1/users
✅ GET /api/v1/groups
❌ GET /api/v1/user
❌ GET /api/v1/group
```

### 소문자와 하이픈 사용

- URL은 소문자만 사용
- 단어 구분은 하이픈() 사용
- 언더스코어(`_`)는 사용하지 않음

```
✅ /api/v1/users-groups
✅ /api/v1/recommend-restaurants
❌ /api/v1/Users_Groups
❌ /api/v1/recommendRestaurants
```

**참고:** [REST API URI Naming Conventions](https://restfulapi.net/resource-naming/)에서는 하이픈 사용을 권장하며, 언더스코어는 일부 브라우저나 화면에서 숨겨질 수 있어 가독성이 떨어진다고 설명합니다.

### 3. 계층 구조 표현

리소스 간의 관계를 URL 경로로 명확하게 표현합니다.

```
# 그룹의 회식 목록
GET /api/v1/groups/{groupId}/dining

# 회식의 참석 투표
PATCH /api/v1/groups/{groupId}/dining/{diningId}/vote

# 추천 식당 투표
PATCH /api/v1/groups/{groupId}/dining/{diningId}/restaurants-vote/{recommendRestaurantsId}
```

### 4. API 버저닝

API는 정적 상태로 유지되지 않고, 시간이 지나면서 변경될 수 있기 때문에 버전 관리가 필수입니다. [Web API 모범 사례](https://learn.microsoft.com/ko-kr/azure/architecture/best-practices/api-design#implement-versioning)를 참고하여 URI에 버전을 명시했습니다. 

```
/api/v1/users
/api/v1/groups
/api/v1/restaurants
```

---

## 🔢 HTTP Method 사용 가이드

### CRUD 작업과 HTTP Method 매핑

| 작업 | HTTP Method | 설명 |
| --- | --- | --- |
| Create | POST | 새로운 리소스 생성 |
| Read | GET | 리소스 조회 |
| Update (전체) | PUT | 리소스 전체 교체 |
| Update (부분) | PATCH | 리소스 일부 수정 |
| Delete | DELETE | 리소스 삭제 |

```
# 회원가입 (생성)
POST /api/v1/users/oauth

# 프로필 조회 (읽기)
GET /api/v1/users/me/profile

# 프로필 수정 (부분 업데이트)
PATCH /api/v1/users/me/profile

# 회원 탈퇴 (삭제)
DELETE /api/v1/users/me
```

### PUT vs PATCH

- **PUT**: 리소스 전체를 교체할 때 사용
- **PATCH**: 리소스의 일부만 수정할 때 사용

```
# PATCH - 일부 필드만 수정
PATCH /api/v1/groups/{groupId}
{
  "name": "새로운 그룹명"  # introduction은 수정하지 않음
}
```

---

## 📊 HTTP Status Code 활용

### 기본 원칙

상태 코드는 API의 실행 결과를 명확하게 전달하는 중요한 수단입니다. 항상 가장 정확한 상태 코드를 선택해야 합니다. [REST API 관점에서 바라보는 HTTP 상태 코드](https://library.gabia.com/contents/8346/)에서는 상태 코드의 정확한 사용이 API의 품질을 결정한다고 강조합니다.

예를 들어서, 닉네임이 유니크 제약 조건이여서 중복 닉네임이 발생하면 서버 상태와 요청이 충돌하여 `409 CONFLICT`로 클라이언트에게 알려주어야 하는데, 이를 `200 OK`를 통해 결과를 반환하면 요청이 성공했다는 의미로 해석할 수 있습니다.

```
# ❌ 나쁜 예: 200 응답인데 실패 내용 포함
Response: 200 OK
{
  "success": false,
  "message": "닉네임이 중복됩니다."
}

# ✅ 좋은 예: 적절한 상태 코드 사용
Response: 409 CONFLICT
{
  "httpStatus": "CONFLICT",
  "data": null,
  "errorMessage": "중복되는 닉네임입니다."
}
```

### 주요 상태 코드와 사용 사례

## 2xx - 성공

| 코드 | 의미 | 사용 시점 |
| --- | --- | --- |
| 200 OK | 성공 | GET, PATCH 성공 |
| 201 CREATED | 생성됨 | POST로 새 리소스 생성 |
| 204 NO CONTENT | 성공 (응답 본문 없음) | DELETE, PATCH 성공 |

### 200 - 조회 성공

```json
GET /api/v1/groups/{groupId}
Response: 200 OK
{
  "httpStatus": "OK",
  "data": { ... },
  "errorMessage": null
}
```

### 201 - 회식 생성 성공

```json
POST /api/v1/groups/{groupId}/dining
Response: 201 CREATED
{
  "httpStatus": "CREATED",
  "data": {
    "diningId": 1
  },
  "errorMessage": null
}
```

### 204 - 회원 탈퇴 성공 (응답 본문 불필요)

```json
DELETE /api/v1/users/{userId}
Response: 204 NO CONTENT
{

}
```

## 4xx - 클라이언트 오류

| 코드 | 의미 | 사용 시점 |
| --- | --- | --- |
| 400 BAD REQUEST | 잘못된 요청 | 유효성 검증 실패 |
| 401 UNAUTHORIZED | 인증 필요 | 로그인 필요 |
| 403 FORBIDDEN | 권한 없음 | 인증은 되었으나 권한 없음 |
| 404 NOT FOUND | 리소스 없음 | 요청한 리소스가 존재하지 않음 |
| 409 CONFLICT | 충돌 | 중복 또는 상태 충돌 |

### 400 - 유효성 검증 실패

```json
POST /api/v1/groups
Response: 400 BAD REQUEST
{
  "httpStatus": "BAD_REQUEST",
  "data": null,
  "errorMessage": "그룹명은 2자 이상 10자 이하까지 가능합니다."
}
```

### 403 - 권한 없음 (그룹장만 가능)

```json
POST /api/v1/groups/{groupId}/dining
Response: 403 FORBIDDEN
{
  "httpStatus": "FORBIDDEN",
  "data": null,
  "errorMessage": "회식 생성은 그룹장만 가능합니다."
}
```

### 404 - 리소스 없음

```json
GET /api/v1/groups/{groupId}
Response: 404 NOT FOUND
{
  "httpStatus": "NOT_FOUND",
  "data": null,
  "errorMessage": "존재하지 않는 그룹입니다."
}
```

### 409 - 중복 (닉네임 중복)

```json
PATCH /api/v1/users/profile
Response: 409 CONFLICT
{
  "httpStatus": "CONFLICT",
  "data": null,
  "errorMessage": "중복되는 닉네임입니다."
}
```

**주의사항:**

- 401은 "인증(authentication)" 문제
- 403은 "권한(authorization)" 문제
- 409는 비즈니스 로직상의 충돌 (중복, 상태 불일치 등)

### 5xx - 서버 오류

```
500 INTERNAL SERVER ERROR
```

**중요:** API 레벨에서는 완벽한 예외 처리를 통해 5xx 오류를 최대한 방지해야 합니다. 클라이언트에게 5xx 에러는 "서버에 예상치 못한 문제가 발생했다"는 의미이므로, 예측 가능한 모든 오류는 4xx로 처리해야 합니다.

---

## 📦 응답 구조 표준화

### 공통 응답 포맷

일관된 응답 구조는 클라이언트 개발자의 API 사용 경험을 향상시킵니다.

```json
{
  "httpStatus": "OK",
  "data": { /* 실제 데이터 */ },
  "errorMessage": null
}
```

**원칙:**

- 성공 시: `errorMessage`는 항상 `null`
- 실패 시: `data`는 항상 `null`

### 성공 응답 예시

```json
{
  "httpStatus": "OK",
  "data": {
    "userId": 1,
    "nickname": "맛집탐험가",
    "allergies": ["LEGUMES", "NUTS"]
  },
  "errorMessage": null
}
```

### 에러 응답 예시

```json
{
  "httpStatus": "BAD_REQUEST",
  "data": null,
  "errorMessage": "회식 진행 날짜는 현재 날짜보다 이후여야 합니다."
}
```

---

## 🔐 JWT 기반 인증에서의 URL 설계

JWT를 사용하면 토큰에서 사용자 정보를 추출할 수 있으므로, URL에 userId를 포함할 필요가 없습니다.

대신, `me` 키워드를 사용하여 인증된 사용자 리소스에 접근하는 것을 명시적으로 표현했습니다. [me 키워드 사용 참고 링크](https://developers.worksmobile.com/kr/docs/api-call#me-keyword)

```
# ❌ 나쁜 예: userId를 URL에 포함
GET /api/v1/users/{userId}/profile

# ✅ 좋은 예: JWT에서 userId 추출
GET /api/v1/users/me/profile
```

**적용 사례:**

```
# 사용자 본인의 그룹 목록 조회
GET /api/v1/users/me/groups

# 푸시 알림 설정
PATCH /api/v1/users/me/push-notificatio

# 본인이 작성한 리뷰 목록
GET /api/v1/users/me/reviews?limit={limit}
```

## 🔍 Query Parameter 활용

### 필터링과 정렬

Query parameter는 컬렉션을 페이징하는 데 사용합니다.

```
# 회식 상태별 필터링
GET /api/v1/groups/dinings?status=ATTENDANCE_VOTING

# 닉네임 중복 체크
GET /api/v1/users/nickname/check?nickname=맛집탐험가

# 리뷰 목록 제한
GET /api/v1/users/me/reviews?limit=10
```

**원칙:**

- 필수 데이터는 Path parameter
- 선택적 필터/옵션은 Query parameter

## 📝 요청 Body 설계

### camelCase 사용

JSON 요청/응답에서는 JavaScript와 Java 컨벤션을 따라 camelCase를 사용합니다.

```json
{
  "diningDate": "2024-12-25 18:00",
  "voteDueDate": "2024-12-20 23:59",
  "groupId": 1
}
```

### ENUM 값 표현

ENUM 값은 배열 형태로 가능한 값들을 명시하여 문서화합니다.

```
필수
  voteStatus: ["ATTEND", "NON_ATTEND"]

필수
  gender: ["MALE", "FEMALE"]
  ageGroup: ["TWENTIES", "THIRTIES", "FORTIES", "FIFTIES_PLUS"]
```

## 📚 체크리스트

- [ ]  URL에 명사만 사용했는가?
- [ ]  소문자와 하이픈을 사용했는가?
- [ ]  복수형 명사를 사용했는가?
- [ ]  적절한 HTTP Method를 사용했는가?
- [ ]  정확한 HTTP Status Code를 반환하는가?
- [ ]  일관된 응답 구조를 사용하는가?
- [ ]  ENUM 값이 명확하게 문서화되었는가?
- [ ]  에러 메시지가 명확하고 이해하기 쉬운가?
- [ ]  API 버전이 명시되어 있는가?

## 📖 참고 자료

- [REST API URI Naming Conventions and Best Practices](https://restfulapi.net/resource-naming/)
- [Microsoft Azure - Web API 디자인 모범 사례](https://learn.microsoft.com/ko-kr/azure/architecture/best-practices/api-design)
- [REST API 관점에서 바라보는 HTTP 상태 코드 - Gabia Library](https://library.gabia.com/contents/8346/)
- [RESTful API Design Best Practices Guide 2024](https://daily.dev/blog/restful-api-design-best-practices-guide-2024)
- [The Ultimate Guide to REST API Naming Convention - Moesif](https://www.moesif.com/blog/technical/api-development/The-Ultimate-Guide-to-REST-API-Naming-Convention/)
- [REST API에서의 HTTP 상태 코드, 상태 메시지](https://jaeseongdev.github.io/development/2021/04/22/REST_API%EC%97%90%EC%84%9C%EC%9D%98_HTTP_%EC%83%81%ED%83%9C%EC%BD%94%EB%93%9C_%EC%83%81%ED%83%9C%EB%A9%94%EC%8B%9C%EC%A7%80.md/)