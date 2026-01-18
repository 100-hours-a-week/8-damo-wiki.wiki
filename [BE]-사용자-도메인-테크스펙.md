# 도메인 테크스펙 - 사용자

# **배경 (Background)**

## 프로젝트 목표

사용자가 소셜 로그인을 통해 간편하게 유입 할 수 있도록 하여 서비스 이용의 문턱을 낮추고, 보안에 빈틈이 없는 안전한 인증/인가 사용자 시스템을 설계합니다. 또, AI 식당 추천에 기반이 되는 사용자 특성 정보를 수집합니다.

## 문제 정의

- 로그인과 회원가입 과정이 복잡하면 사용자 유입이 어려워질 수 있습니다.
- 정확도 높은 AI 식당 추천을 위해서 사용자 특성(알레르기, 선호 음식, 선호 식재료)을 수집해야합니다.

# **목표가 아닌 것 (Non-goals)**

- Admin과 관련한 관리자 기능은 구현하지 않습니다.
- OAuth 2를 통한 소셜 로그인은 카카오 로그인만 구현하고 다른 소셜 로그인은 구현하지 않습니다.
- 탈퇴한 회원은 soft delete 방식으로 처리하고, 영구 삭제를 위한 배치 처리는 고려하지 않습니다.

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## 데이터베이스 스키마 (ERD)

[ktb final 8](https://www.erdcloud.com/d/8sb4ZNQirN65NWAMK)

### 1. 주요 테이블

- `users` : 사용자 정보(사용자 ID, 닉네임, 이메일, 온보딩 단계, 성별, 연령대 등)
- `allergy_categories` : 알레르기 카테고리(카테고리ID, 카테고리 이름)
- `like_food_categories` : 선호 음식 카테고리(카테고리ID, 카테고리 이름)
- `like_ingredient_categories` : 선호 식재료 카테고리(카테고리ID, 카테고리 이름)
- `users_allergies` : 사용자 알레르기(사용자 알레르기 ID, 사용자 ID, 알레르기 카테고리 ID)
- `users_like_foods` : 사용자 선호 음식(사용자 선호 음식 ID, 사용자 ID, 선호 음식 카테고리 ID)
- `users_like_ingredient` : 사용자 선호 식재료(사용자 선호 식재료 ID, 사용자 ID, 선호 식재료 카테고리 ID)

### 2. DDL

```sql
// users
CREATE TABLE `users` (
	`id`	bigint	NOT NULL	COMMENT 'snowflake 알고리즘으로 애플리케이션에서 키 생성',
	`email`	varchar(100)	NOT NULL	COMMENT '회원가입 과정에서 수집한 사용자의 소셜 가입 계정 이메일 | 동일 계정으로 중복 가입 방지를 위한 UNIQUE 제약 조건 설정',
	`password`	varchar(255)	NULL	DEFAULT NULL	COMMENT '알파벳 대, 소문자 사용, 8자 이상 20자 이하, 특수문자(~, !, @, #, &) 1개 이상 포함 SHA256 암호화| 현재는 소셜 로그인만 구현할 예정이지만 서비스 자체 로그인도 염려하여 nullable로 설정',
	`nickname`	varchar(10)	NOT NULL	COMMENT '1자 이상 10자 이하, 공백 및 특수문자 금지 | 닉네임 중복 방지를 위한 UNIQUE 제약 조건 설정',
	`gender`	varchar(10)	NOT NULL	COMMENT 'MALE. FEMALE enum으로 분류',
	`age_group`	enum	NOT NULL	COMMENT '사용자 연령대 [20대(TWENTIES), 30대(THIRTIES), 40대(FORTIES), 50대 이상(FIFTIES_PLUS)]',
	`is_push_notification_allowed`	tinyint(1)	NOT NULL	DEFAULT false	COMMENT '0(false), 1(true)',
	`onboarding_step`	enum	NOT NULL	DEFAULT BASIC	COMMENT '사용자 온보딩 단계 [기본 정보 수집(BASIC), 개인 특성 수집(CHARACTERISTIC), 완료(DONE)]',
	`fcm_token`	varchar(100)	NULL	DEFAULT NULL	COMMENT '사용자가 최초로 푸시 알림을 허용하는 시점에 FCM으로 부터 토큰을 발급받아 저장',
	`is_push_notification_allowed`	tinyint(1)	NOT NULL	DEFAULT false	COMMENT '0(false), 1(true)',
	`created_at`	timestamp	NOT NULL	COMMENT 'jpa auditing 설정',
	`updated_at`	timestamp	NOT NULL	COMMENT 'jpa auditing 설정',
	`withdraw_at`	timestamp	NULL	DEFAULT NULL	COMMENT '사용자 탈퇴 전까지 NULL',
	`is_withdraw`	tinyint(1)	NOT NULL	COMMENT '0(false), 1(true) | true는 탈퇴 상태',
	CONSTRAINT `PK_USERS` PRIMARY KEY (`id`)
);

// allergy_categories
CREATE TABLE `allergy_categories` (
	`id`	tinyint	NOT NULL	COMMENT 'AUTO_INCREMENT',
	`category`	ENUM('LEGUMES', 'NUTS', 'SHELLFISH', 'FISH', 'GRAINS', 'MILK')	NOT NULL	COMMENT '콩류, 견과류, 갑각류, 생선, 곡류, 우유',
	CONSTRAINT `PK_ALLERGY_CATEGORIES` PRIMARY KEY (`id`)
);

// like_food_categories
CREATE TABLE `like_food_categories` (
	`id`	tinyint	NOT NULL	COMMENT 'AUTO_INCREMENT',
	`category`	ENUM('KOREAN', 'CHINESE', 'JAPANESE', 'WESTERN', 'INTERNATIONAL')	NOT NULL	COMMENT '한식, 중식, 일식, 양식, 세계 음식'
	CONSTRAINT `PK_DISLIKE_FOOD_CATEGORIES` PRIMARY KEY (`id`)
);

// like_ingredient_categories
CREATE TABLE `like_ingredient_categories` (
	`id`	tinyint	NOT NULL	COMMENT 'AUTO_INCREMENT',
	`category`	ENUM('MEAT', 'POULTRY', 'SEAFOOD', 'VEGETABLE', 'GRAIN', 'DAIRY')	NOT NULL	COMMENT '육류, 가금류, 해산물, 채소, 곡물/면, 유제품'
);

// users_allergies
CREATE TABLE `users_allergies` (
	`id`	bigint	NOT NULL	COMMENT 'snowflake 알고리즘으로 애플리케이션에서 키 생성',
	`users_id`	bigint	NOT NULL,
	`allergy_categories_id`	tinyint	NOT NULL,
	CONSTRAINT `PK_USERS_ALLERGIES` PRIMARY KEY (`id`),
	CONSTRAINT `UK_USERS_ALLERGIES` UNIQUE (`users_id`, `allergy_categories_id`),
	CONSTRAINT `FK_USERS_ALLERGIES_USERS` FOREIGN KEY (`users_id`) REFERENCES `users` (`id`),
	CONSTRAINT `FK_USERS_ALLERGIES_CATEGORIES` FOREIGN KEY (`allergy_categories_id`) REFERENCES `allergy_categories` (`id`)
);

// users_like_foods
CREATE TABLE `users_like_foods` (
	`id`	bigint	NOT NULL	COMMENT 'snowflake 알고리즘으로 애플리케이션에서 키 생성',
	`users_id`	bigint	NOT NULL,
	`like_food_categories_id`	tinyint	NOT NULL,
	CONSTRAINT `PK_USERS_LIKE_FOODS` PRIMARY KEY (`id`),
	CONSTRAINT `UK_USERS_LIKE_FOODS` UNIQUE (`users_id`, `like_food_categories_id`),
	CONSTRAINT `FK_USERS_LIKE_FOODS_USERS` FOREIGN KEY (`users_id`) REFERENCES `users` (`id`),
	CONSTRAINT `FK_USERS_LIKE_FOODS_CATEGORIES` FOREIGN KEY (`like_food_categories_id`) REFERENCES `like_food_categories` (`id`)
);

// users_like_ingredient
CREATE TABLE `users_ingredient_foods` (
	`id`	bigint	NOT NULL	COMMENT 'snowflake 알고리즘으로 애플리케이션에서 키 생성',
	`users_id`	bigint	NOT NULL,
	`like_ingredient_categories_id`	tinyint	NOT NULL,
	CONSTRAINT `PK_USERS_INGREDIENT_FOODS` PRIMARY KEY (`id`),
	CONSTRAINT `UK_USERS_INGREDIENT_FOODS` UNIQUE (`users_id`, `like_ingredient_categories_id`),
	CONSTRAINT `FK_USERS_INGREDIENT_FOODS_USERS` FOREIGN KEY (`users_id`) REFERENCES `users` (`id`),
	CONSTRAINT `FK_USERS_INGREDIENT_FOODS_CATEGORIES` FOREIGN KEY (`like_ingredient_categories_id`) REFERENCES `like_ingredient_categories` (`id`)
);
```

```mermaid
sequenceDiagram
    autonumber
    actor U as User/Browser
    participant N as Next.js Middleware
    participant B as Backend API (Spring)
    participant A as Auth Service (Spring)
    participant R as Redis

    %% =========================
    %% Login
    %% =========================
   
    note over U,R: 로그인
    U->>N: POST /login (credentials)
    N->>A: POST /api/v1/auth/login
    A->>A: Access JWT 생성 (15m, userId/email/nickname)
    A->>A: Refresh Token 생성 (14d, userId)
    A->>R: SET refresh:token:{userId} = refreshToken (TTL=14d)
    A-->>N: 200 OK + Set-Cookie(accessToken=Lax, refreshToken=Strict)
    N-->>U: 200 OK (Set-Cookie 전달)


    %% =========================
    %% Normal API Request
    %% =========================

    note over U,R: 요청 인증 (정상)
    U->>N: GET/POST /some-api (Cookie: accessToken)
    N->>N: Cookie에서 accessToken 추출
    N->>B: 요청 전달 (Authorization: Bearer accessToken)
    B->>B: JwtAuthenticationFilter 검증(jwtProvider.validate)
    alt accessToken 유효
        B-->>N: 200 OK (응답)
        N-->>U: 200 OK
    else accessToken 만료/무효
        B-->>N: 401 Unauthorized
        N-->>U: 401 Unauthorized (재발급 유도)
    end

    %% =========================
    %% Reissue (Refresh)
    %% =========================
    note over U,R: 재발급 요청
    U->>N: POST /reissue (Cookie: refreshToken)
    N->>A: POST /api/v1/auth/reissue (Cookie 포함 전달)
    A->>A: Cookie에서 refreshToken 추출
    A->>A: refreshToken 만료 확인
    alt refreshToken 만료
        A-->>N: 401 Unauthorized (재로그인 필요)
        N-->>U: 401 Unauthorized
    else refreshToken 유효
        A->>A: refreshToken에서 userId 파싱
        A->>R: GET refresh:token:{userId}
        alt Redis token != cookie token
            A-->>N: 401 Unauthorized (재로그인 필요)
            N-->>U: 401 Unauthorized
        else Redis token == cookie token
            A->>A: 새 Access JWT 생성 (15m)
            A->>A: 새 Refresh Token 생성 (14d)
            A->>R: SET refresh:token:{userId}=newRefresh (TTL=14d)
            A-->>N: 200 OK + Set-Cookie(new access=Lax, new refresh=Strict)
            N-->>U: 200 OK (Set-Cookie 전달)
        end
    end

```

## API 명세

- API 구글 시트 링크: [Google sheets API 명세](https://docs.google.com/spreadsheets/d/1kSJhraDg7dMm2qOmhys6x7OkUiIncwSPR0cxtFuS9oA/edit?gid=1878554884#gid=1878554884)
- 공통 응답 포맷
    - 성공
        
        ```json
        {
          "httpStatus": // OK, CREATED, NO CONTENT,
          "data": {
        	  // 반환 데이터
          },
          "errorMessage": null
        }
        
        ```
        
    - 예외
        
        ```json
        {
          "httpStatus": // 예외 상태 코드명,
          "data": null,
          "errorMessage": // 예외 설명 메시지
        }
        
        ```
        

### 카카오 로그인(or 회원가입)

- 요청: `POST /api/v1/users/oauth`
- 권한: 모든 사용자
- 요청 바디
    
    ```json
    {
      "code": "oauth_authorize_token"
    }
    ```
    
- 구현 상세
    1. 클라이언트가 카카오 로그인을 수행하고 얻은 카카오 인가 토큰을 요청 바디에 담아서 요청합니다.
    2. 이후  `GET https://kapi.kakao.com/oauth/token` 경로로 요청 바디 `code` 에 클라이언트에서 받은 인가 코드 첨부하여 요청하면 카카오 access token을 발급 받을 수 있습니다.
        
        
        | 이름 | 타입 | 설명 | 필수 |
        | --- | --- | --- | --- |
        | grant_type | `String` | `authorization_code`로 고정 | O |
        | client_id | `String` | 앱 REST API 키 | O |
        | redirect_uri | `String` | 인가 코드가 전달된 [리다이렉트 URI](https://developers.kakao.com/docs/latest/ko/app-setting/app#redirect-uri) | O |
        | code | `String` | 인가 코드 요청으로 얻은 인가 코드 | O |
        | client_secret | `String` | 토큰 발급 시, 보안을 강화하기 위해 추가  | X |
    3. 카카오 access token으로 `GET https://kapi.kakao.com/v2/user/me` 경로로 요청 시 Authorization 헤더에 Bearer ${access token}을 첨부하여 요청하면 카카오 사용자 정보를 얻을 수 있습니다.
    4. 카카오에서 조회한 사용자 정보(카카오ID, 이메일) 중 이메일로 가입된 사용자 인지 확인합니다.
        - 신규 사용자: 사용자 정보(카카오ID, 이메일)를 `User` 엔티티로 만들어 저장
        - 기존 사용자: 서비스 내에서 사용하는 JWT 발급 단계로 이동
    5. 서비스 내에서 사용하는 access token(15분)과 refresh token(30일)을 발급합니다.
    6. access token은 쿠키(Http Only, Secure, Strict)에 유효기간을 15분으로 설정하고, refresh token은 ttl을 30일로 설정하여 RedisHash(userId, accessToken, expiredAt) 형태로 Redis에 저장합니다.
    7. 기존, 신규 사용자인지에 따라서 응답 바디와 상태 코드가 다르게 반환됩니다.
        - 신규 사용자: `201` 응답 반환
        - 기존 사용자: `200` 응답 반환
- **응답**
    - `200 OK`
        
        ```json
        {
          "httpStatus": "OK",
          "data": {
            "userId": 1,
            "onboardingStatus": "BASIC",
            "accessToken": "eydfpwpld.."
          },
          "errorMessage": null
        }
        
        ```
        
    - `201 CREATED`
        
        ```json
        {
          "httpStatus": "CREATED",
          "data": {
            "userId": 1,
            "accessToken": "eydfpwpld.."
          },
          "errorMessage": null
        }
        
        ```
        
    - `400 BAD REQUEST`
        
        ```json
        {
          "httpStatus": "BAD_REQUEST",
          "data": null,
          "errorMessage": "유효하지 않은 소셜 로그인 인가 코드입니다."
        }
        
        ```
        
    - `500 INTERNAL SERVER ERROR`
        
        ```json
        {
          "httpStatus": "INTERNAL_SERVER_ERROR",
          "data": null,
          "errorMessage": "예상치 못한 서버 오류입니다."
        }
        
        ```
        

### 로그아웃

- 요청: `DELETE /api/v1/users/me/tokens`
- 권한: 로그인 한 사용자
- 구현 상세
    1. `HandlerMethodArgumentResolver` 를 구현한 `JwtTokenResolver`로 부터 `AuthUser` 를 얻어옵니다.
    2. `authUser.getUserId()` 로 Redis에 저장된 refresh token(Redis Hash)을 삭제합니다.
    3. 정상적으로 수행되면 클라이언트에 `204 NO CONTENT`를 반환하여 성공을 알려줍니다.
- **응답**
    - `204 NO CONTENT`
        
        ```json
        {
          "httpStatus": "NO_CONTENT",
          "data": null,
          "errorMessage": null
        }
        
        ```
        
    - `401 UNAUTHORIZED`
        
        ```json
        {
          "httpStatus": "UNAUTHORIZED",
          "data": null,
          "errorMessage": "리프레시 토큰이 만료되었거나, 유효하지 않습니다."
        }
        
        ```
        
    - `500 INTERNAL SERVER ERROR`
        
        ```json
        {
          "httpStatus": "INTERNAL_SERVER_ERROR",
          "data": null,
          "errorMessage": "예상치 못한 서버 오류입니다."
        }
        
        ```
        

### Access Token 재발급

- 요청: `POST /api/v1/users/me/tokens`
- 권한: 로그인 한 사용자
- 구현 상세
    1. `HandlerMethodArgumentResolver` 를 구현한 `JwtTokenResolver`로 부터 `AuthUser` 를 얻어옵니다.
    2. `authService.reissueToken(authUser.getUserId())` 을 호출합니다.
    3. `userId` 로 Redis에 저장된 refresh token(Redis Hash)을 조회합니다.
        - 조회되지 않는다면 ttl 기간이 지나 만료된 토큰이므로 클라이언트로 로그인 페이지로 리다이렉트 요청을 반환
    4.  `jwtProvider.resolveToken` 으로 access token을 얻어옵니다.
    5. refresh token에 내부에 저장된 access token과 `jwtProvider.resolveToken` 로 얻은 access token이 일치하는지 확인합니다.
        - 일치하지 않을 경우 refresh token을 삭제하고, 로그아웃 처리합니다.
    6. `jwtProvider.createAccessToken` 으로 access token을 `jwtProvider.createRefreshToken`으로  refresh token을 생성합니다.
    7. 생성된 refresh token은 Redis Hash로 (userId, access token, expiredAt) Redis에 저장하고, access token은 응답 바디에 넣어서 `201 CREATED` 를 반환합니다.
- **응답**
    - `201 CREATED`
        
        ```json
        {
          "httpStatus": "CREATED",
          "data": {
            "accessToken": "eydfpwpld.."
          },
          "errorMessage": null
        }
        
        ```
        
    - `401 UNAUTHORIZED`
        
        ```json
        {
          "httpStatus": "UNAUTHORIZED",
          "data": null,
          "errorMessage": "리프레시 토큰이 만료되었거나, 유효하지 않습니다."
        }
        
        ```
        
    - `500 INTERNAL SERVER ERROR`
        
        ```json
        {
          "httpStatus": "INTERNAL_SERVER_ERROR",
          "data": null,
          "errorMessage": "예상치 못한 서버 오류입니다."
        }
        
        ```
        

### 사용자 기본 정보 수집

- 요청: `PATCH /api/v1/users/me/basic`
- 권한: 로그인 한 사용자
- 요청 바디
    
    ```json
    {
      "nickname": "맛집탐험가",
      "gender": "MALE",
      "ageGroup": "TWENTIES"
    }
    ```
    
- 구현 상세
    1. `@Valid` 를 통해 요청 바디 유효성 검사를 수행합니다.
        - 닉네임: 공백이나 특수문자 금지, 1자 이상 10자 이하까지 가능
    2. `HandlerMethodArgumentResolver` 를 구현한 `JwtTokenResolver`로 부터 `AuthUser` 를 얻어옵니다.
    3. `userService.updateUserBasic(authUser.getUserId()` 를 호출합니다.
    4. `userRepository.findById(userId)` 로 User 엔티티를 조회합니다. 이 과정에서 조회되지 않는다면 `orElseThrow(() -> new CustomException(USER_NOT_FOUND))` 예외가 발생합니다.
    5. 더티 체킹을 활용해서 `user.updateBasic(nickname, gender, ageGroup)` 기본 정보를 반영합니다.
    6. 정상적으로 수행되면 클라이언트에 `204 NO CONTENT`를 반환하여 성공을 알려줍니다.
- 응답
    - `204 NO CONDENT`
        
        ```json
        {
          "httpStatus": "NO_CONTENT",
          "data": null,
          "errorMessage": null
        }
        ```
        
    - `400 BAD REQUEST`
        
        ```json
        {
          "httpStatus": "BAD REQUEST",
          "data": null,
          "errorMessage": "닉네임은 1자 이상, 10자 이하까지 가능합니다."
        }
        ```
        
    - `400 BAD REQUEST`
        
        ```json
        {
          "httpStatus": "BAD REQUEST",
          "data": null,
          "errorMessage": "닉네임에 공백이나 특수문자를 포함할 수 없습니다.."
        }
        ```
        
    - `409 CONFLICT`
        
        ```json
        {
          "httpStatus": "CONFLICT",
          "data": null,
          "errorMessage": "이미 사용중인 닉네임입니다."
        }
        ```
        

### 사용자 개인 특성 수집

- 요청: `POST /api/v1/users/me/characteristics`
- 권한: 로그인 한 사용자
- 요청 바디
    
    ```json
    {
      "allergieIds": [1, 4, 6],
      "likeFoodIds": [3, 8],
      "likeIngredientIds": [2]
      "otherCharacteristics": "매운 음식을 좋아합니다."
    }
    ```
    
- 상세 구현
    1. `@Valid` 를 통해 요청 바디 유효성 검사를 수행합니다.
        - `otherCharacteristics` : 최대 100자 까지 작성 가능
    2. `HandlerMethodArgumentResolver` 를 구현한 `JwtTokenResolver`로 부터 `AuthUser` 를 얻어옵니다.
    3. allergyIds 배열을 순회하며 `new UserAllergy(snowflake.nextId(), userId, allergyId)` 엔티티 생성 후 `List<UserAllergy> userAllergies` 에 추가하고, `saveAll(userAllergies)` 로 저장합니다.
    4. likeFoodIds 배열을 순회하며 `new UserLikeFood(snowflake.nextId(), userId, liekFoodId)` 엔티티 생성 후 `List<UserLikeFood> userLikeFoods` 에 추가하고, `saveAll(userLikeFoods)` 로 저장합니다.
    5. likeIngredientIds 배열을 순회하며 `new UserLikeIngredient(snowflake.nextId(), userId, likeIngredientId)` 엔티티 생성 후 `List<UserLikeIngredient> userIngredients` 에 추가하고, `saveAll(userIngredients)` 로 저장합니다.
    6. otherCharacteristics는 `findById(userId)` 로 User 엔티티 조회 후  `user.changeOtherCharacteristics(otherCharacteristics)` 수행하여 더티 체킹으로 추가 특성 정보를 반영합니다.
    7. 정상적으로 수행되면 클라이언트에 `201 CREATED`를 반환하여 성공을 알려줍니다.
- **응답**
    - `201 CREATED`
        
        ```json
        {
        	"httpStatus":"CREATED",
        	"data":null,
        	"errorMessage":null
        }
        ```
        
    - `400 BAD REQUEST`
        
        ```json
        {
        	"httpStatus":"BAD_REQUEST",
        	"data":null,
        	"errorMessage":"추가 특성 정보는 최대 100자 까지 작성 가능합니다."
        }
        ```
        
    - `400 BAD REQUEST`
        
        ```json
        {
        	"httpStatus":"BAD_REQUEST",
        	"data":null,
        	"errorMessage":"잘못된 카테고리입니다."
        }
        ```
        
    - `404 NOT FOUND`
        
        ```json
        {
          "httpStatus": "NOT_FOUND",
          "data": null,
          "errorMessage": "존재하지 않는 사용자입니다."
        }
        ```
        
    - `409 CONFLICT`
        
        ```json
        {
        	"httpStatus":"CONFLICT",
        	"data":null,
        	"errorMessage":"알레르기 카테고리가 중복 선택 되었습니다."
        }
        ```
        
    - `409 CONFLICT`
        
        ```json
        {
        	"httpStatus":"CONFLICT",
        	"data":null,
        	"errorMessage":"비선호 음식 카테고리가 중복 선택 되었습니다."
        }
        ```
        
    - `500 INTERNAL SERVER ERROR`
        
        ```json
        {
        	"httpStatus":"INTERNAL_SERVER_ERROR",
        	"data":null,
        	"errorMessage":"예상치 못한 서버 오류입니다."
        }
        ```
        

### 사용자 프로필 조회

- 요청: `GET /api/v1/users/me/profile`
- 권한: 로그인 한 사용자
- 상세 구현
    1. `HandlerMethodArgumentResolver` 를 구현한 `JwtTokenResolver`로 부터 `AuthUser` 를 얻어옵니다.
    2. `userService.getUserProfile(authUser.getUserId())` 을 호출합니다.
    3. `userRepository.findById(userId)` 로 User 엔티티를 조회합니다. 이 과정에서 조회되지 않는다면 `orElseThrow(() -> new CustomException(USER_NOT_FOUND))` 예외가 발생합니다.
    4. `UserAllergy` , `UserLikeIngredient` , `UserLikeFood` 와 `AllergyCategory`, `LikeIngredientCategory` , `LikeFoodCategory` 를 JOIN하는 `findByUserIdWithCategory(userId)` 메서드를 호출하여 사용자가 선택한 카테고리를 조회합니다.
    5. `userId` , `user.getNickname()` 과 위에서 조회한 사용자가 선택한 알레르기, 선호 음식, 선호 식재로 카테고리를 `UserProfileResponse` 를 생성하여 `200 OK` 로 반환합니다.
- **응답**
    - `200 OK`
        
        ```json
        {
          "httpStatus": "OK",
          "data": {
            "userId": 1,
            "nickname": "맛집탐험가",
            "allergies": [
              { "id": 1, "category": "새우" },
              { "id": 2, "category": "굴" }
            ],
            "likeFoods": [
              { "id": 2, "category": "중식" },
              { "id": 3, "category": "일식" }
            ],
            "likeIngredients": [
              { "id": 5, "category": "곡물/면" },
              { "id": 6, "category": "유제품" }
            ]
          },
          "errorMessage": null
        }
        ```
        
    - `404 NOT FOUND`
        
        ```json
        {
        	"httpStatus":"NOT_FOUND",
        	"data":null,
        	"errorMessage":"존재하지 않는 사용자입니다."
        }
        ```
        
    - `500 INTERNAL SERVER ERROR`
        
        ```json
        {
        	"httpStatus":"INTERNAL_SERVER_ERROR",
        	"data":null,
        	"errorMessage":"예상치 못한 서버 오류입니다."
        }
        ```
        

### 사용자 프로필 수정

- 요청: `PATCH /api/v1/users/me/profile`
- 권한: 로그인 한 사용자
- 요청 바디
    
    ```json
    {
      "nickname": "맛집탐험가",
      "gender": "MALE",
      "ageGroup": "TWENTIES",
      "allergies": [1, 5],
      "likeFoods": [2],
      "likeIngredients": [4, 6], 
      "otherCharacteristics": "매운 음식을 좋아합니다."
    }
    ```
    
- 상세 구현
    1. `@Valid` 를 통해 요청 바디 유효성 검사를 수행합니다.
        - `nickname` : 공백이나 특수문자 금지, 1자 이상 10자 이하까지 가능
        - `otherCharacteristics` : 최대 100자 까지 작성 가능
    2. `HandlerMethodArgumentResolver` 를 구현한 `JwtTokenResolver`로 부터 `AuthUser` 를 얻어옵니다.
    3. `userService.updateUserProfile` 을 호출합니다.
    4. 닉네임 중복 검사를 수행하고, 중복 발생 시 `CustomException(ErrorCode.DUPLICATE_NICKNAME)` 예외가 발생합니다.
    5. `findAllCategoryIdsByUserId(userId)` 로 사용자가 선택한 `UserAllergy`, `UserLikeFood`, `UserLikeIngredient` 에 대한 카테고리ID를 `Set` 으로 조회합니다.
    6. 위에서 조회한 사용자 카테고리ID 집합과  사용자가 새롭게 선택한 `allergies` , `likeFoods` , `likeIngredients` 에 ID를 바탕으로 `기존 - 새로운 = 삭제 대상` , `새로운 - 기존 = 추가 대상` 공식을 적용하여 카테고리 삭제와 추가를 진행합니다.
    7. 정상적으로 수행되면 클라이언트에 `204 NO CONTENT`를 반환하여 성공을 알려줍니다.
- **응답**
    - `204 NO CONTENT`
        
        ```json
        {
          "httpStatus": "NO_CONTENT",
          "data": null,
          "errorMessage": null
        }
        ```
        
    - `400 BAD REQUEST`
        
        ```json
        {
          "httpStatus": "BAD_REQUEST",
          "data": null,
          "errorMessage": "선호음식은 필수 입력 사항입니다."
        }
        ```
        
    - `400 BAD REQUEST`
        
        ```json
        {
          "httpStatus": "BAD_REQUEST",
          "data": null,
          "errorMessage": "선호식재료는 필수 입력 사항입니다."
        }
        ```
        
    - `404 NOT FOUND`
        
        ```json
        {
          "httpStatus": "NOT_FOUND",
          "data": null,
          "errorMessage": "존재하지 않는 사용자입니다."
        }
        ```
        
    - `500 INTERNAL SERVER ERROR`
        
        ```json
        {
          "httpStatus": "INTERNAL_SERVER_ERROR",
          "data": null,
          "errorMessage": "예상치 못한 서버 오류입니다."
        }
        ```
        

### 사용자 기본 정보 조회

- 요청: `GET /api/v1/users/me/basic`
- 권한: 로그인 한 사용자
- 상세 구현
    1. `HandlerMethodArgumentResolver` 를 구현한 `JwtTokenResolver`로 부터 `AuthUser` 를 얻어옵니다.
    2. `userService.getUserBasic(authUser.getUserId())` 을 호출합니다.
    3. `userRepository.findById(userId)` 로 User 엔티티를 조회합니다. 이 과정에서 조회되지 않는다면 `orElseThrow(() -> new CustomException(USER_NOT_FOUND))` 예외가 발생합니다.
    4. User 엔티티에서 `userId` , `nickname` , `gender` , `ageGroup` 를 `UserBasicResponse` 로 `200 OK`를 반환합니다.
- **응답**
    - `200 OK`
        
        ```json
        {
          "httpStatus": "OK",
          "data": {
            "userId": 1,
            "nickname": "맛집탐험가",
            "gender": "FEMALE",
            "ageGroup": "THIRTIES"
          },
          "errorMessage": null
        }
        ```
        
    - `404 NOT FOUND`
        
        ```json
        {
          "httpStatus": "NOT_FOUND",
          "data": null,
          "errorMessage": "존재하지 않는 사용자입니다."
        }
        ```
        
    - `500 INTERNAL SERVER ERROR`
        
        ```json
        {
          "httpStatus": "INTERNAL_SERVER_ERROR",
          "data": null,
          "errorMessage": "예상치 못한 서버 오류입니다."
        }
        ```
        

### 푸시 알림 on, off 설정

- 요청: `PATCH /api/v1/users/me/push-notification`
- 권한: 로그인 한 사용자
- 요청 바디
    
    ```json
    {
      "allowed": true
    }
    ```
    
- 구현 상세
    1. `HandlerMethodArgumentResolver` 를 구현한 `JwtTokenResolver`로 부터 `AuthUser` 를 얻어옵니다.
    2. `userService.togglePushNotification(authUser.getUserId())` 를 호출합니다.
    3. `userRepository.findById(userId)` 로 User 엔티티를 조회합니다. 이 과정에서 조회되지 않는다면 `orElseThrow(() -> new CustomException(USER_NOT_FOUND))` 예외가 발생합니다.
    4. `user.togglePushNotification(alloewd)` 를 수행하고, 더티체킹을 통해 변경 내용을 반영합니다.
    5. 변경된 `allowed` 값을 `200 OK` 로 반환합니다.
- **응답**
    - `200 OK`
        
        ```json
        {
          "httpStatus": "OK",
          "data": {
            "allowed": true
          },
          "errorMessage": null
        }
        
        ```
        
    - `400 BAD REQUEST`
        
        ```json
        {
          "httpStatus": "BAD_REQUEST",
          "data": null,
          "errorMessage": "allowed 값은 true 또는 false만 가능합니다."
        }
        
        ```
        
    - `500 INTERNAL SERVER ERROR`
        
        ```json
        {
          "httpStatus": "INTERNAL_SERVER_ERROR",
          "data": null,
          "errorMessage": "예상치 못한 서버 오류입니다."
        }
        ```
        

### 회원 탈퇴

- 요청: `DELETE /api/v1/users/me`
- 권한: 로그인 한 사용자
- 상세 구현
    1. `HandlerMethodArgumentResolver` 를 구현한 `JwtTokenResolver`로 부터 `AuthUser` 를 얻어옵니다.
    2. `userService.withdraw(authUser.getUserId())` 를 호출합니다.
    3. `userRepository.findById(userId)` 로 User 엔티티를 조회합니다. 이 과정에서 조회되지 않는다면 `orElseThrow(() -> new CustomException(USER_NOT_FOUND))` 예외가 발생합니다.
    4. soft delete를 위해 `user.withdraw(true)` 를 수행하고, 더티체킹을 통해 변경 내용을 반영합니다.
    5. Redis에 저장된 refresh token도 정리하고, 정상적으로 수행되면 `204 NO CONTENT` 를 반환합니다.
- **응답**
    - `204 NO CONTENT`
        
        ```json
        {
          "httpStatus": "NO_CONTENT",
          "data": null,
          "errorMessage": null
        }
        
        ```
        
    - `404 NOT FOUND`
        
        ```json
        {
          "httpStatus": "NOT_FOUND",
          "data": null,
          "errorMessage": "존재하지 않는 사용자입니다."
        }
        
        ```
        
    - `409 CONFLICT`
        
        ```json
        {
          "httpStatus": "CONFLICT",
          "data": null,
          "errorMessage": "이미 탈퇴한 사용자입니다."
        }
        
        ```
        
    - `500 INTERNAL SERVER ERROR`
        
        ```json
        {
          "httpStatus": "INTERNAL_SERVER_ERROR",
          "data": null,
          "errorMessage": "예상치 못한 서버 오류입니다."
        }
        
        ```
        

## **사용 기술**

- Backend: Spring Boot / Java
- Database: MySQL
- Cache: Redis(refresh token 관리)

# **이외 고려사항들 (Other Considerations) (Optional)**

<aside>
💡

**🤔 이 섹션은 왜 필요한가요?**

- 주요 설계 외에 추가적으로 고민했거나, 특별히 주의해야 할 점, 혹은 내린 결정의 배경 등을 기록합니다.
- 성능, 보안, 확장성, 장애 대응 등 다양한 측면에서의 고려사항을 담을 수 있습니다.
</aside>

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

## 인증 관련 고민

### Access Token 저장 위치

# **용어 정의 (Glossary)**

## Enum 정리

### Onboarding Status

| Enum 값 | 한국어 설명 |
| --- | --- |
| `BASIC` | 기본 정보 수집 |
| `CHARACTERISTIC` | 개인 특성 수집 |
| `DONE` | 완료 |

### Age Group

| Enum 값 | 한국어 설명 |
| --- | --- |
| `TWENTIES` | 20대 |
| `THIRTIES` | 30대 |
| `FORTIES` | 40대 |
| `FIFTIES_PLUS` | 50대 이상 |

### Gender

| Enum 값 | 한국어 설명 |
| --- | --- |
| `MALE` | 남성 |
| `FEMALE` | 여성 |

### Allergy Category

| Enum 값 | 한국어 설명 |
| --- | --- |
| `SHRIMP` | 새우 |
| `OYSTER` | 굴 |
| `CRAB` | 게 |
| `MUSSEL` | 홍합 |
| `SQUID` | 오징어 |
| `ABALONE` | 전복 |
| `MACKEREL` | 고등어 |
| `SHELLFISH` | 조개류 |
| `BUCKWHEAT` | 메밀 |
| `WHEAT` | 밀 |
| `SOYBEAN` | 대두 |
| `WALNUT` | 호두 |
| `PEANUT` | 땅콩 |
| `PINE_NUT` | 잣 |
| `EGG` | 알류(가금류) |
| `MILK` | 우유 |
| `BEEF` | 쇠고기 |
| `PORK` | 돼지고기 |
| `CHICKEN` | 닭고기 |
| `PEACH` | 복숭아 |
| `TOMATO` | 토마토 |
| `SULFITES` | 아황산류 |

### Like Food Category

| Enum 값 | 한국어 설명 |
| --- | --- |
| `KOREAN` | 한식 |
| `CHINESE` | 중식 |
| `JAPANESE` | 일식 |
| `WESTERN` | 양식 |
| `INTERNATIONAL` | 세계 음식 |

### Like Ingredient Category

| Enum 값 | 한국어 설명 |
| --- | --- |
| `MEAT` | 육류 |
| `POULTRY` | 가금류 |
| `SEAFOOD` | 해산물 |
| `VEGETABLE` | 채소 |
| `GRAIN` | 곡물/면 |
| `DAIRY` | 유제품 |