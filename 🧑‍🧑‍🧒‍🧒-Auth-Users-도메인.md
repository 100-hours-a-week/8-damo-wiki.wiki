# **배경 (Background)**

- **프로젝트 목표 (Objective)**

  카카오 OAuth 기반 사용자 인증을 서비스 전반의 진입 관문으로 안정적, 간편하게 설계하는 것이다.

  이를 위해 다음을 핵심 목표로 둔다.

  - 카카오 OAuth를 기반으로 사용자가 최소한의 조작으로 인증을 완료할 수 있도록 한다.
  - 인증 이후 온보딩 상태(BASIC → CHARACTERISTIC → DONE) 에 따라 사용자를 정확한 화면으로 유도한다.
  - 인증 토큰을 안전하게 관리하여 XSS·토큰 탈취 위험을 최소화한다.
  - 인증이 필요한 페이지에서 데이터 로딩·에러·리디렉트 흐름을 일관되게 제어하여 UX 혼란을 방지한다.
  - 인증·유저 도메인을 명확히 분리해 기능 확장과 유지보수가 쉬운 구조를 만든다.

- **문제 정의 (Problem)**
 
  1. 인증 이후 흐름의 복잡성
  - 로그인 성공 이후에도 사용자는 온보딩 단계에 따라 서로 다른 페이지로 이동해야 한다.
  - 인증 성공 ≠ 서비스 진입 이기 때문에 인증 상태 + 온보딩 상태를 함께 고려한 분기 로직이 필수다.
  -> 이 로직이 분산되면 페이지 간 이동 규칙을 추적하기 어려워지고 버그 발생 가능성이 높아진다.

  2. 보안과 렌더링 전략의 충돌
  - 대부분의 페이지가 인증을 전제로 하며, 동시에 Server Component 기반 데이터 프리페칭을 적극 활용해 야 한다.
  - Access Token을 JS 메모리에서만 관리하면 서버에서 인증된 데이터 조회가 불가능해지는 구조적 한계가 존재한다. -> 쿠키 활용

  3. 인증 실패 / 만료 상황의 UX 문제
  - 토큰 만료, 인증 실패, 권한 부족(401/403)은 언제든 발생할 수 있다.
  - 이를 각 페이지마다 개별 처리하면 리디렉트 기준이 달라지고 에러 메시지 표현 방식이 통일되지 않으며 사용자 경험이 불안정해진다.

  4. 모바일 환경에서의 사용성
  - OAuth 인증은 대부분 모바일 환경에서 수행된다.
  - 팝업 차단, 네트워크 불안정, 앱 전환 등으로 인해 인증 실패 가능성을 염두에 두어야 한다.
  - 실패 시 재시도, 안내, 복구 흐름이 명확하지 않으면 이탈로 이어진다.

- **가설 (Hypothesis)**
  인증 도메인을 “상태 기반 진입 시스템”으로 재정의하고, 다음과 같은 전략을 적용한다면 문제를 해결할 수 있다고 가정한다. 
  - 인증 상태와 온보딩 상태를 기준으로 라우팅 책임을 중앙화한다. 인증 실패, 토큰 만료, 권한 오류를 공통 에러 처리 정책으로 흡수한다.
  - Access Token을 HTTP Only Cookie로 관리하여 Server Component에서도 인증된 데이터 조회가 가능하도록 한다. 

  인증 흐름을 컴포넌트 단위로 명확히 분리하여 UI·로직·보안을 독립적으로 개선할 수 있도록 한다.

# **설계 및 기술 자료 (Architecture and Technical Documentation)**

## **아키텍처 개요 (Architecture Overview)**

- **프레임워크/라이브러리:** React (v19) + Next.js (v15)
- **상태 관리 (State Management):** Zustand
- **UI 컴포넌트:** shadcn/ui
- **스타일링:** tailwind
- **폼(Form) 관리:** React Hook Form
- **데이터 페칭(Data Fetching):** Tanstack Query
- **SSR/ISR/SSG 적용 범위**
    - next.js app router 사용에 따라 컴포넌트 별로 렌더링 전략을 다르게 취할 것
    - 사용자 입력, 상호 작용이 있는 컴포넌트의 경우 client component로 정의해서 사용

## **주요 페이지 / 컴포넌트 구조**

- **페이지 (Pages):**
    - `/login` : 로그인 페이지
        - **주요 기능:** 카카오 OAuth 로그인 버튼 제공 / 로그인 성공 시 온보딩 상태에 따라 동적 라우팅
        - **사용 컴포넌트:** `OAuthLoginButton` , `LoginStatusChecker`
        - **라우팅:**
            
            /login 페이지에서 사용자 온보딩 단계에 따라 동적 라우팅
            
            | 응답 | onboarding_status  | 이동 |
            | --- | --- | --- |
            | 200 | BASIC | `/onboarding?step=basic` |
            |  | CHARACTERISTIC | `/onboarding?step=characteristics` |
            |  | DONE | `/main` |
            | 201 | BASIC | `/onboarding?step=basic` |
    - `/onboarding/basic`: 온보딩 - 기본정보 입력 페이지
        - **주요 기능:** 닉네임, 프로필 사진, 성별, 연령대 입력
        - **사용 컴포넌트:** `BasicInfoForm` , `ProfileImageField` , `NicknameField`, `GenderField`, `AgeGroupField`
        - **라우팅**: /onboarding/basic → (기본 정보 입력 완료 후) → /onboarding/characteristics
    - `/onboarding/characteristics`: 온보딩 - 개인 특성 입력 페이지
        - **주요 기능:** 개인 특성 입력 (알레르기, 선호 음식, 선호 식재료, 추가 사항)
        - **사용 컴포넌트:** `CharacteristicsForm` , `CharacterSelectGridItem`, `CharacterSelectGridField`, `OtherCharacteristicsField`
        - **라우팅:** /onboarding/characteristics → (개인 특성 정보 입력 후) → /main
    - `/mypage`: 마이 페이지
        - **주요 기능:** 프로필 조회, 푸시 알림 설정, 프로필 수정, 로그아웃, 회원 탈퇴, 리뷰 조회 가능
        - **사용 컴포넌트:** `UserProfileCard` , `MyPageActionItem` , `MyPageActionList` , `WithdrawConfirmModal` , `PushNotificationToggle`
        - **데이터 로딩 시점:** 페이지 진입 시 `GET /api/v1/users/me/basic-information` 로 기본 정보 조회
        - **라우팅:**
            - → (프로필 수정 클릭 시) → /mypage/editProfile 이동
            - → (리뷰 관리 클릭 시) → /mypage/reviews 이동
    - `/mypage/editProfile`: 마이 페이지 - 프로필 수정
        - **주요 기능:** 기본 정보, 개인 특성 정보 수정
        - **사용 컴포넌트:** `ProfileEditForm` , `ProfileImageField` , `NicknameField` , `GenderField`, `AgeGroupField` , `CharacterSelectGridItem` , `CharacterSelectGridField` , `OtherCharacteristicsField`
        - **데이터 로딩 시점:** 프로필 수정 페이지 진입 시 서버 컴포넌트에서 사용자 프로필 정보를 조회
            
            → 조회된 데이터를 `defaultValues`로 가공해 클라이언트 컴포넌트인 `ProfileEditForm`에 props로 전달하여 초기화
            
        - **라우팅:** (뒤로 가기 버튼 클릭시) → /mypage 로 페이지 이동
    - `/mypage/reviews`: 마이 페이지 - 리뷰 관리
        - 주요 기능: 사용자가 작성한 리뷰를 시간순으로 조회, 리뷰 아이템 클릭시 상세 조회 페이지 이동
        - 사용 컴포넌트: `ReviewList` , `ReviewItem` , `BackButton`
        - 데이터 로딩 시점:
            - 페이지 진입 시 서버 컴포넌트에서 `GET /api/v1/users/me/reviews?limit={limit}`을 호출하여 초기 리뷰 목록을 사전 렌더링한다.
            - 이후 스크롤 이벤트 발생 시 클라이언트 컴포넌트에서 `lastReviewId`를 기준으로
            추가 리뷰를 조회하는 API를 호출한다.
        - 라우팅:
            - → (리뷰 아이템 클릭 시) → /mypage/review/{reviewId}
            - → (뒤로가기 버튼 클릭 시) → /mypage
    - `/mypage/reviews/{reviewId}`: 마이 페이지 - 리뷰 관리 - 리뷰 상세 조회
        - 주요 기능: 특정 리뷰 선택 시 상세 조회
        - 사용 컴포넌트: `ReviewDetailContainer` , `ReviewDiningInfoSection` , `RestaurantMapView` , `MyReviewDetailSection`
        - 데이터 로딩 시점: 페이지 요청시 서버에서 `GET /api/v1/reviews/{reviewId}` 로 호출해서 필요한 데이터를 조회 (사전 렌더링)
        - 라우팅:
            - → (뒤로가기 버튼 클릭시) → /mypage/reviews
- **주요 컴포넌트 (Components):**
    - `OAuthLoginButton` - 카카오 OAuth 로그인 버튼
        - **개요 (Overview)**
            - 역할: 카카오 OAuth 팝업을 열고 인가 코드를 받아 백엔드에 전송하여 액세스 토큰을 발급받는 컴포넌트
            - 디자인 시안: [https://developers.kakao.com/tool/resource/login](https://developers.kakao.com/tool/resource/login)
        - **Props & Interface**
            
            ```tsx
            interface OAuthLoginButtonProps {
                onClick: () => void; 
            }
            ```
            
        - **내부 상태 & 이벤트**
            
            버튼 클릭시 onClick 수행, `window.location.href = KAKAO_AUTH_URL`로 리디렉션
            
            - KAKAO_AUTH_URL은 client_id, redirect_uri, response_type 포함
        - **사용 예시 (Usage)**
            
            ```tsx
            const handleKakaoLogin = () => {
            	window.location.href = KAKAO_AUTH_URL;
            };
            
            <OAuthLoginButton onClick={handleKakaoLogin}>
            ```
            
        - **에러 처리 / 엣지 케이스**
            - 카카오 OAuth 팝업 차단: 팝업 차단 감지 → 사용자에게 팝업 허용 안내
            - 인증 코드 발급 타임아웃: 30초 후 자동 재시도 또는 취소
            - 백엔드 API 400 에러: "유효하지 않은 인증 코드입니다" 메시지
        - **스타일링**
            - 카카오 디자인 가이드라인 적용
    - `LoginStatusChecker` - 로그인 상태 확인 로직
        - **개요**
            - 역할: 카카오 서버로부터 받은 인가 코드를 추출, 백엔드 서버에 요청을 보내는 로직 수행
            - useEffect 로직으로 수행
        - **내부 상태 & 이벤트**
            1. URL에서 인가 코드 추출
            2. 인가 코드로 백엔드 서버에 `POST /api/v1/users/oauth` 호출 
            3. 응답에 따른 분기 처리 
                1. onboardingStatus가 Done인 경우 → 기존 유저 → /main로 이동 
                2. onboardingStatus가 Basic인 경우 → /onboarding/basic로 이동 
                3. onboardingStatus가 Characteristic인 경우 → /onboarding/characteristic로 이동
                4. 토큰 만료된 경우 → /login로 이동 
        - **사용 예시 (Usage)**
            
            ```tsx
            const router = useRouter();
            const searchParams = useSearchParams();
            
            useEffect(() => {
            	const code = searchParams.get('code');
            	
              const fetchOAuth = async () => {
                const res = await axios.post('/api/v1/users/oauth', { code });
            
                const { userId, onboardingStatus, accessToken } = res.data;
            
            		// onboardingStatus를 기준으로 동작 정의 
            		// 1. done -> /main 페이지로 이동 
            		// 2. basic -> /onboarding/basic 이동 
            		// 3. characteristic -> /onboarding/characteristic 이동 
            		// 4. 토큰 만료 -> /login 페이지로 이동
              };
              
              fetchOAuth(); 
              
             }, []);
            }
            ```
            
        - **에러 처리 / 엣지 케이스**
            - 인증 실패 시 toast 알림 또는 에러메시지 노출
            - 카카오 로그인을 위한 코드가 유효하지 않은 경우 다시 /login 페이지로 이동
    - `BasicInfoForm`: 기본 정보 입력 폼
        - **개요**
            - **역할:** 온보딩 시 닉네임, 성별, 연령대를 입력받는 폼
        - **Props & Interface**
            
            ```tsx
            type BasicInfoFormValues = {
            	profileImage: string | null; // (선택) 프로필 이미지 url 
            	nickname: string; // (필수) 닉네임 
            	gender: 'MALE' | 'FEMALE'; // (필수) 성별 
            	ageGroup: 'TWENTIES' | 'THIRTIES' | 'FORTIES' | 'FIFTIES_PLUS'; // (필수) 연령대
            }
            ```
            
        - **내부 상태 및 이벤트**
            - RHF를 사용하여 폼 상태를 관리
            - 모든 필수 필드가 유효한 경우에만 다음 단계 이동 가능 → formState.isValid를 기준으로 판단
            - 데이터 폼 제출 시 `PATCH /api/v1/users/me/profile` 호출
        - **에러 처리 / 엣지 케이스**
            - 각 입력 필드는 RHF의 validataion rule을 통해 자체 에러 관리
        - **스타일링**
            
            Tailwind CSS 기반으로 하위 컴포넌트가 vertical form layout
            
    - `ProfileImageField` : 프로필 이미지 입력 필드
        - 개요
            - 역할: 사용자 프로필 이미지 입력 필드로 BasicInfoForm의 useForm과 연결
        - Props & Interface
            
            ```tsx
            interface ProfileImageFieldProps {
              name: 'profileImage'; // useForm 필드 명 
              control: Control<BasicInfoFormValues>; // useForm의 control 
              fallbackUrl?: string; // 이미지 폴백 url 
            }
            ```
            
        - 계층 관계
            
            ```tsx
            ├─ ProfileImageField ←─ control, name
            │   ├─ <label>         (UI 자체 정의)
            │   ├─ <input>         (UI 자체 정의)
            │   └─ <button>        (UI 자체 정의)
            │   └─ useController() (control로 연결)
            ```
            
            - 컴포넌트 UI 요소는 자체적으로 정의
            - 데이터 관리, 유효성 검증, 서버 제출 처리는 Form에서 따로 진행
        - 내부 상태 & 이벤트
            1. 사용자가 이미지 파일을 선택하면 파일 유효성 검사 수행 : `onChange`
            2. 유효성 검사 통과 이후 presigned URL 요청 
            3. 발급받은 URL을 사용하여 스토리지에 직접 업로드 
            4. 업로드 성공 시, 업로드된 이미지의 URL을 폼 값(profileImage)로 설정
            5. 업로드 실패 시, 폼 값은 변경하지 않고 입력 상태 초기화
        - 에러 처리 & 엣지 케이스
            
            이미지 파일의 유효성 검사를 만족하지 못하는 경우→ onError 콜백 함수 호출, 입력 리셋 
            
            허용 포맷: jpeg / png / webp 
            
            최대 용량: 5MB
            
    - `NicknameField`: 닉네임 입력
        - 개요
            
            사용자 닉네임 입력 필드로 BasicInfoForm의 useForm과 연결
            
        - Props & Interface
            
            ```tsx
            interface NicknameFieldProps {
            	name: "nickname";
            	control: Control<BasicInfoFormValues>;
            }
            ```
            
        - 계층 관계
            
            ```tsx
            ├─ NicknameField ←─ control, name
            │   ├─ <input>         (UI 자체 정의)
            │   └─ useController() (control로 연결)
            ```
            
        - 내부 상태 & 이벤트
            1. 실시간 기본 검증 (`onChange`) : required / minLength / maxLength / pattern 
                
                → `RHF validation rule`로 처리 
                
                | 조건 | 값 | 조건 | 값 |
                | --- | --- | --- | --- |
                | **required** | true | **maxLength** | 10 |
                | **minLength** | 1 | **pattern** | /^[a-zA-Z가-힣]+$/ |
            2. 중복 검사 → `onBlur`
                
                `GET /api/v1/users/nickname/duplicate?nickname={nickname}` 요청
                
            3. 유효성 검증, 중복 검사를 모두 통과한 경우 폼 값(nickname)으로 설정 
            4. 통과하지 못한 경우 각 경우에 대한 에러 메시지 노출
        - 에러 처리 / 엣지 케이스
            - 닉네임 길이가 1자 ~ 10자가 아닌 경우 → “닉네임은 1자 이상, 10자 이하까지 가능합니다.”
            - 닉네임이 공백 또는 특수문자를 포함한 경우 → “닉네임에 공백이나 특수문자를 포함할 수 없습니다.”
            - 닉네임이 중복된 경우 → “이미 사용 중인 닉네임입니다.”
        - 스타일링
            - focus된 경우 border 강조
            - 에러의 경우 헬퍼 텍스트 빨간색으로 표시
    - `GenderField`: 성별 선택 (드롭다운)
        - 개요
            
            성별을 선택하는 드롭다운 컴포넌트로 BasicInfoForm과 연결
            
        - Props & Interface
            
            ```tsx
            interface GenderFieldProps {
            	name: "gender";
            	control: Control<BasicInfoFormValues>;
            }
            ```
            
        - 계층 관계
            
            ```tsx
            ├─ GenderField ←─ control, name
            │   ├─ <select>        
            │   │   ├─ <option value="MALE">남성</option>
            │   │   └─ <option value="FEMALE">여성</option>
            │   └─ useController() (control로 연결)
            ```
            
        - 내부 상태 & 이벤트
            1. 드롭다운 열림/닫힘 상태 관리
            2. 사용자가 옵션 선택 시 → `onChange`
                - 선택된 값('MALE' 또는 'FEMALE')을 폼 값(gender)으로 설정
            3. 필수 선택 검증: required
                - 미선택 시 "성별을 선택해주세요" 에러 메시지 노출
            4. 선택 완료 시 드롭다운 자동 닫힘
        - 스타일링
            
            shadcn/ui Select 사용 
            
            placeholder로 “성별을 선택해주세요” 표시 
            
    - `AgeGroupField`: 연령대 선택 (드롭다운)
        - 개요
            
            연령대를 선택하는 폼 필드로 BasicInfoForm과 연결 
            
        - Props & Interface
            
            ```tsx
            interface AgeGroupFieldProps {
            	name: "ageGroup";
            	control: Control<BasicInfoFormValues>;
            }
            ```
            
        - 계층 관계
            
            ```tsx
            ├─ AgeGroupFieldProps ←─ control, name
            │   ├─ <select>        
            │   │   ├─ <option value="TWENTIES">20대</option>
            │   │   ├─ <option value="THIRTIES">30대</option>
            │   │   ├─ <option value="FORTIES">40대</option>
            │   │   └─ <option value="FIFTIES_PLUS">50대</option>
            │   └─ useController() (control로 연결)
            ```
            
        - 내부 상태 & 이벤트
            1. 드롭다운 열림/닫힘 상태 관리
            2. 사용자가 옵션 선택 시 → `onChange`
                - 선택된 값을 폼 값(ageGroup)으로 설정
            3. 필수 선택 검증: required
                - 미선택 시 "연령대를 선택해주세요" 에러 메시지 노출
            4. 선택 완료 시 드롭다운 자동 닫힘
        - 스타일링
            
            shadcn/ui Select 사용 
            
            placeholder로 “연령대를 선택해주세요” 표시 
            
    - `CharacteristicsForm`: 개인 특성 입력 폼
        - **개요**
            - **역할:** 사용자 개인 특성을 선택하는 폼 컴포넌트
        - **Props & Interface**
            
            ```tsx
            type CharacteristicsFormValues = {
            	allergyTypes: AllergyType[]; // 선택: 사용자 알레르기
            	likedFoodTypes: LikedFoodType[]; // 필수: 사용자 선호 음식
            	likedIngredientTypes: LikedIngredientType[]; // 필수: 사용자 선호 식재료
            	otherCharacteristics: string | null; // 선택: 사용자 기타 입력 사항
            }
            ```
            
        - 내부 상태 & 이벤트
            - RHF를 사용하여 폼 상태 관리
            - 필수 입력: 사용자 선호 음식 / 사용자 선호 식재료 → 각각 최소 1개 ~ 모두 선택
            - 선택 입력: 알레르기 / 기타 입력 사항
            - 제출 버튼 클릭 시
                1. RHF validation 수행 
                2. validation 통과 시 API 요청 수행 : `POST /api/v1/users/me/characteristics`
                3. API 요청 성공 시 /main 이동 
                4. API 요청 실패 시 재접속 시도 메시지 노출
        - 에러 처리 및 엣지 케이스
            - 각 입력 필드는 RHF의 validataion rule을 통해 자체 에러 관리
        - 스타일링
            
            vertical form layout으로 구성 
            
    - `CharacterToggleGroupItem` : 특성 선택 토글 아이템
        - **개요**
            
            **역할:** 알레르기, 선호 음식, 선호 식재료에 대한 아이템 컴포넌트로 토글 버튼으로 구성된다. 
            
        - **Props & Interface**
            
            ```tsx
            interface CharacterGroupItem {
              value: T;          // enum 값
              label: string;     // 한국어 라벨
              isSelected: boolean; // 선택 여부: 파생 상태
             }
            ```
            
        - 내부 상태 & 이벤트
            - 내부 상태를 가지지 않는다.
            - 선택 상태는 상위 컴포넌트(CharacterGroup)에서 전달받는다.
            - 클릭 이벤트는 상위 컴포넌트(CharacterGroup)에 의해 처리된다.
        - 스타일링
            - isSelected가 true인 경우 아이템 배경 색이 바뀌고 아이템 위에 체크 표시가 추가된다.
    - `CharacterToggleGroup` : 특성 선택 토글 그룹
        - 개요
            - 역할: 특성 선택 토글 버튼의 그룹으로 컬럼 별 레이아웃 배치 등을 조정하거나 토글 버튼의 상태를 관리한다.
        - props & interface
            
            ```tsx
            interface CharacterGroup {
            	columns: 2 | 3 | 4; 
            	spacing: number; // 스페이싱 
              size?: "sm" | "md" | "lg";
              
              /* 값 선택에 관하여 */
              values: string[]; // 선택한 값들 
            	onValueChange: (values: string[]) => void; // 토글 버튼 선택시 핸들러 함수 
             }
            ```
            
        - 사용 예시 (usage)
            
            ```tsx
            const { values, setValues } = useState<string[]>([]);
            const handleValueChange = (nextValues: string[]) => {
            	setValues(nextValues);
            }; 
            
            <ToggleGroup
              type="multiple"
              variant="outline"
              value={values}
              onValueChange={handleValueChange}
            >
              {items.map(item => (
                <CharacterGroupItem
                  key={item.value}
                  value={item.value}
                  label={item.label}
                  isSelected={values.includes(item.value)}
                />
              ))}
            </ToggleGroup>
            
            ```
            
        - 내부 상태 & 이벤트
            - 사용자가 토글 버튼을 선택하면 선택한 상태에 따라 values (선택한 값) 배열이 갱신된다.
            - 각 토글 아이템에 isSelected(선택 유무)를 파생상태로 받으며 이 값을 통해 ui 상태가 바뀐다.
        - 스타일링
            
            shadcn/ui에서 제공하는 toggle-group 사용
            
            type: “multiple”으로 고정 → 개인 특성은 모두 다중 선택이므로 
            
            variant: “outline”으로 고정 → 토글 버튼에 보더 설정 
            
    - `CharacterToggleGroupField` : 특성 토글 그룹 제출 필드
        - 개요
            
            역할: 특성 요소 토글 버튼을 그룹으로 제출하는 필드
            
        - props & interface
            
            ```tsx
            interface CharacterGroupField {
            	name: 'allergy' | 'likedFood' | 'likedIngredient'; // rhf 연동 
            	control: Control<CharacteristicsFormValues>;
            }
            ```
            
            ```tsx
            ├─ CharacterSelectGridFieldProps ←─ control, name
            │   ├─ <ToggleGroup>        
            │   └─ useController() (control로 연결)
            ```
            
        - 내부 동작 및 이벤트
            1. 사용자가 옵션 선택 시 → `onValueChange` 로 선택한 값 배열(`values`) 갱신 
                1. 선택된 배열을 폼 값으로 설정 
            2. 필수 선택 검증
                1. likedFood, likedIngredient만 필수로 취급
        - 에러 및 에지 케이스
            - allergy는 선택 항목
            - likedFood, likedIngredient는 필수이기 때문에 선택하지 않은 경우 에러 메시지 노출
    - `OtherCharacteristicsField`: 기타 특성 텍스트 입력
        - 개요
            - 기타 사용자 특성에 해당하는 텍스트 입력 필드으로 선택 입력 가능
        - Props & Interface
            
            ```tsx
            interface OtherCharacteristicsFieldProps {
            	/* rhf 연동 */
            	name: string; 
            	control: Control<CharacteristicsFormValues>;
            }
            ```
            
            ```tsx
            OtherCharacteristicsField
             ├─ FieldLabel
             ├─ FieldDescription
             ├─ Textarea (shadcn/ui)
             │   ├─ value / onChange (useController)
             │   └─ maxLength
             └─ FieldErrorMessage
            ```
            
        - 내부 동작 & 이벤트
            1. 실시간 기본 검증: maxLength / pattern → `RHF validation rule`로 처리 
                
                
                | 조건 | 값 | 상세 |
                | --- | --- | --- |
                | required | false |  |
                | maxLength | 100 |  |
                | pattern | /^[0-9a-zA-Z가-힣\s\p{P}]*$/u | 가능: 영어 대소문자 / 한국어 / 공백 / 특수문자 / 숫자 |
            2. 사용자가 작성 중인 글자 수 UI에 반영 → `onChange`
                
                (현재 글자수 / 최대 글자수)
                
            3. 글자수 제한을 초과하는 경우 추가 입력 제한
        - 에러 처리 & 엣지케이스
            - 최대 길이를 초과하거나 pattern 검증에 실패한 경우 입력 필드 하단에 에러 메시지를 노출한다.
        - 스타일링
            
            shadcn/ui Textarea 컴포넌트 사용 
            
    - `UserProfileCard`: 유저 프로필 카드
        - 개요
            
            사용자 기본 정보를 조회하는 카드 컴포넌트로 서버 컴포넌트로 구성한다. 
            
            페이지 진입 시 `GET /api/v1/users/me/basic-information` 로 사용자 닉네임, 프로필 사진, 연령대, 성별을 조회한다. 
            
        - Props & Interface
            
            ```tsx
            interface UserProfileCardProps {
            	profileImage: string; // profile image url
            	nickname: string; // 사용자 닉네임 
            	gender: string; // 사용자 성별
            	ageGroup: string; // 사용자 연령대 
            }
            ```
            
        - 내부 상태 & 이벤트
            - 내부 상태 없음, 데이터는 부모로부터 props로 전달됨
            - 이벤트가 없는 조회용 컴포넌트로 서버 컴포넌트로 구성
        - 에러 처리 & 엣지케이스
            - profileImage가 없는 경우 → 기본 프로필 이미지로 대체
            - 네트워크 오류가 발생하는 경우 → error.tsx로 전환해서 에러 처리
        - 스타일링
            - flex, grid 기반
            - 프로필 이미지는 Avatar
            - border로 카드 형식 만들어주기
    - **`MyPageActionItem`: 마이 페이지 액션 아이템**
        - 개요
            
            마이 페이지 액션 아이템으로 마이페이지에서 수행할 수 있는 액션에 대한 아이템
            
        - Props & Interface
            
            ```tsx
            export type MyPageActionValue =
              | 'EDIT_PROFILE'
              | 'VIEW_REVIEWS'
              | 'LOGOUT'
              | 'WITHDRAW';
            ```
            
            ```tsx
            interface MyPageActionItem {
            	value: MyPageActionValue; // 도메인 액션 식별자 
            	label: string; // 화면에 보여줄 텍스트 
            	onClick: () => void; // 실행 핸들러 
            }
            ```
            
        - 내부 동작 & 이벤트
            - `EDIT_PROFILE`:  /mypage/editProfile 페이지로 이동
            - `VIEW_REVIEWS`: /mypage/reviews 페이지로 이동
            - `LOGOUT`: 로그아웃 액션 진행
                1. authStore에서 `clearAuth()` 함수 호출 → 메모리 상의 AT 무효화, 인증 상태 갱신 
                2. `router.replace(”/login”)`
                3. `POST /auth/logout` → 서버에 RefreshToken 무효화 요청 및 토큰 재발급 차단 
            - `WITHDRAW`: 회원 탈퇴 모달 (`WithdrawConfirmModal`) 노출
                
                `WithdrawConfirmModal` 에서 사용자가 “취소” 버튼 클릭 시 → 모달 닫기 
                
                `WithdrawConfirmModal` 에서 사용자가 “확인” 버튼 클릭 시 
                
                1. `DELETE /api/v1/users/me` 호출 
                2. 서버 응답 성공 시 
                    1. authStore에서 `clearAuth()` 함수 호출
                    2. 캐싱된 데이터 삭제: queryClient.clear();
                    3. `router.replace(”/login”)`
                3. 서버 응답 실패 시 
                    1. 토스트 메시지로 에러 노출
                    2. 모달 창 열림 상태는 유지 
        - 스타일링
            - 각 item hover 시 배경 색 변화
    - **`MyPageActionList`: 마이페이지 액션 리스트**
        - 개요
            
            마이페이지에서 사용자가 취할 수 있는 행동 목록 
            
            navigation + action 혼합 
            
        - Props & Interface
            
            ```tsx
            const myPageActions: MyPageActionItem[] = [
              {
                value: 'EDIT_PROFILE',
                label: '회원정보 수정',
                onClick: () => router.push('/profile/edit'),
              },
              {
                value: 'MANAGE_REVIEWS',
                label: '리뷰 관리',
                onClick: () => router.push('/reviews'),
              },
              {
                value: 'LOGOUT',
                label: '로그아웃',
                onClick: handleLogout,
              },
              {
                value: 'WITHDRAW',
                label: '회원 탈퇴',
                onClick: openWithdrawModal,
              },
            ];
            
            ```
            
            ```tsx
            interface MyPageActionListsProps {
              items: MyPageActionItem[];
            }
            ```
            
        - 내부 상태 & 이벤트
            - 각 item에 대한 이벤트 수행
        - 스타일링
            - 리스트 컨테이너
    - **`WithdrawConfirmModal` : 회원 탈퇴 확인 모달**
        - 개요
            
            회원 탈퇴 확인 모달
            
        - Props & Interface
            
            ```tsx
            interface WithdrawConfirmModalProps{
            	/*노출 제어*/
            	isOpen: boolean;
            	onClose: () => void; 
            	
            	title: string; // 회원 탈퇴하시겠습니까?
            	subtitle?: string; // 탈퇴 시 회원 정보는 영구 삭제됩니다.
            	
            	/* 액션 */ 
            	confirmLabel: string; // "확인" 
            	onConfirm: () => void; // 탈퇴 액션 함수 
            }
            ```
            
        - 내부 동작 & 이벤트
            
            `onClose`: `isOpen` 값을 true/false로 상태 변화, 모달 창 열고 닫는 함수 
            
            `onConfirm`: confirm 버튼 클릭시 `DELETE /api/v1/users/me` api 호출
            
        - 스타일링
            
            confirm 버튼 클릭시 배경 색 강조
            
    - **`PushNotificationToggle`: 푸시 알림 토글**
        - 개요
            - 번개 모임 알림, 회식 투표 관련 알림 수신 여부를 ON / OFF로 설정할 수 있는 토글 버튼
            - 기본값은 ON이며 해당 토글 버튼으로 변경 가능
        - Props & Interface
            
            ```tsx
            interface PushNotificationToggleProps{
            	isAllowed: boolean; // 현재 설정 상태 
            	onChange: (isAllowed: boolean) => void; // 토글 업데이트 시 함수
            }
            ```
            
        - 내부 상태 & 이벤트
            - 토클 상태는 기본값 ON으로 설정
            - 토글 클릭 시 PATCH api 호출
                
                `PATCH /api/v1/users/me/push-notification` api 호출 
                
            - 상태 변경 후 `onChange`를 통해 최신 상태 전달
        - 에러 처리 & 엣지케이스
            - 500 서버 에러 발생 시 : 토스트 메시지로 알림 “예상치 못한 서버 오류입니다.”
        - 스타일링
            - shadcn/ui switch 사용
    - **`ProfileEditForm` : 프로필 수정 폼**
        - 개요
            
            **역할:** 프로필 입력 사항을 수정하는 폼 컴포넌트 
            
            온보딩시 사용했던 기본 정보 입력 필드, 개인 특성 입력 필드 컴포넌트를 그대로 사용
            
        - Props & Interface
        
        ```tsx
        type ProfileEditFormValues = {
        	profileImage: string | null; // (선택) 프로필 이미지 url 
        	nickname: string; // (필수) 닉네임 
        	gender: 'MALE' | 'FEMALE'; // (필수) 성별 
        	ageGroup: 'TWENTIES' | 'THIRTIES' | 'FORTIES' | 'FIFTIES_PLUS'; // (필수) 연령대
        
        	allergyTypes: AllergyType[]; // 선택: 사용자 알레르기
        	likedFoodTypes: LikedFoodType[]; // 필수: 사용자 선호 음식
        	likedIngredientTypes: LikedIngredientType[]; // 필수: 사용자 선호 식재료
        	otherCharacteristics: string | null; // 선택: 사용자 기타 입력 사항
        }
        ```
        
        - 내부 상태 & 이벤트
            - RHF를 사용하여 폼 상태 관리, 각 필드별 유효성 검증은 필드 내부에서 처리
            - 필수 입력 사항: nickname, gender, ageGroup, likedFoodTypes, likedIngredientTypes
            - 페이지 진입 시: defaultValues로 초기 상태 설정
            - 제출 버튼 클릭 시
                1. RHF validation 수행 
                2. validation 통과 시 API 요청 수행: `PATCH /api/v1/users/me/profile`
                3. API 요청 성공 시 토스트 메시지 노출 
                4. API 요청 실패 시 오류 메시지 노출 
        - 에러 처리 & 엣지 케이스
            - 각 입력 필드는 RHF의 validataion rule을 통해 자체 에러 관리
        - 스타일링
            
            vertical form layout 
            
    - **`ReviewList`: 리뷰 목록 렌더링 및 무한 스크롤 트리거**
        - 개요
            
            리뷰 목록을 렌더링하는 컴포넌트로 초기 서버에서 전달받은 리뷰 데이터를 기반으로 스크롤 위치에 따라 추가 리뷰를 로딩한다. 
            
            사용자 스크롤 위치에 따라 Tanstack Query의 useInfitiniteQuery 훅을 이용하여 무한 스크롤을 구현한다. 
            
        - Props & Interface
            
            ```tsx
            interface ReviewListProps {
            	initialReviews: ReviewItem[]; // 서버 컴포넌트에서 내려준 데이터 목록 
            	hasNextPage: boolean; // UI 제어 (스크롤 중단) 관련 
            	lastReviewId: number | null; // API 호출 기준 값
            }
            ```
            
        - 내부 상태 & 이벤트
            1. `getNextPageParam` 옵션을 통해 마지막 페이지의 `lastReviewId`를 다음 요청의 cursor로 사용
            2. 리스트 하단 도달 시 `fetchNextPage`()를 호출하여 리뷰 데이터를 조회
            3. 이전 요청이 완료되지 않은 상태에서는 추가 요청을 제한하여 중복 호출을 방지
            4. 각 리뷰 아이템 항목을 클릭하면 해당 리뷰 아이템에 대한 상세 페이지 화면으로 이동 (`/mypage/reviews/{reviewId}`) 
        - 에러 & 엣지 케이스
            
            사용자가 작성한 리뷰가 존재하지 않은 경우 → 조회할 수 있는 리뷰가 없다는 메시지 노출 
            
            마지막 리뷰 아이템까지 조회했을 경우 (`hasNextPage`가 false인 경우) → 추가 데이터 요청을 중단하고 스크롤 감지 로직을 비활성화 
            
        - 스타일링
            
            리스트 레이아웃으로 구성 
            
            리뷰 아이템 간 시각적 구분을 위한 간격과 구분선 적용 
            
    - **`ReviewItem`: 리뷰 아이템**
        - 개요
            
            사용자가 작성한 리뷰를 목록 형태로 표시하기 위한 단일 리뷰 아이템 UI 컴포넌트이다. 리뷰 상세 페이지로의 이동을 위한 클릭 대상이 되며 데이터 표시 (조회) 외의 비즈니스 로직이나 상태를 가지지 않는다. 
            
        - Props & Interface
            
            ```tsx
            interface ReviewItemProps{
            	restaurantName: string, // 식당 이름 
            	groupName: string; // 그룹 이름 
            	diningDate: string;  // 회식 일자 : yyyy-MM-DD hh:mm
            	reviewRating: number; // 리뷰 평점 : 최소 1점 ~ 최대 5점 
            	onClick: () => void; // 리뷰 상세 페이지 이동 트리거 
            }
            ```
            
        - 내부 상태 & 이벤트
            
            별도 내부 상태를 가지지 않는다.
            
            아이템 클릭에 대해서 해당 리뷰 아이템에 대한 상세 조회 페이지로 이동한다.
            
        - 스타일링
            
            카드 형태의 레이아웃 
            
            평점 정보는 *평점 점수 / 5* 의 형태로 표현
            
    - **`ReviewDetailContainer` :  현재 페이지 정보에 맞는 데이터를 페칭하는 컴포넌트**
        - 개요
            
            동적 라우팅으로 전달된 페이지 파라미터 값인 reviewId에 맞게 리뷰 상세 데이터를 조회하는 서버 컴포넌트
            
            서버 컴포넌트로 브라우저의 라우팅 정보에 따라 데이터를 상세 조회한다.
            
        - Props & Interface
            
            ```tsx
            interface ReviewDetailContainerProps {
              reviewId: string; // 동적 라우트에서 전달된 리뷰 ID
            }
            ```
            
        - 내부 상태 & 이벤트
            
            서버 컴포넌트로 클라이언트에서 관리되는 상태나 사용자 이벤트를 가지지 않는다. 
            
            라우트 파라미터로 전달된 id에 따라 데이터를 조회하고 하위 컴포넌트에 전달하는 역할을 수행한다. (ReviewDiningInfoSection과 MyReviewDetailSection)
            
        - 에러 처리 & 엣지 케이스
            
            데이터 조회에 실패한 경우 → error.tsx 페이지에서 처리한다.
            
    - **`ReviewDiningInfoSection` : 회식 및 식당 관련 정보를 표시**
        - 개요
            
            리뷰 상세 페이지에서 해당 리뷰와 연관된 회식 및 식당 정보를 조회용으로 표시하는 섹션 컴포넌트이다.
            
            기본적으로 서버 컴포넌트로 구성되며, 식당의 위치 정보를 시각적으로 표현하는 지도 영역은 확대·이동 등 사용자 상호작용이 필요한 UI이므로 별도의 클라이언트 컴포넌트로 분리한다.
            
        - Props & Interface
            
            ```tsx
            interface ReviewDiningInfoSectionProps {
            	groupName: string; // 회식을 진행한 그룹의 이름 
            	diningDate: string; // 회식 날짜
            	restaurant: {
            		name: string;
            		location: {
            		latitude: number; // 식당의 위도
            		longitude: number; // 식당의 경도
            		}
            	}
            }
            ```
            
            식당 정보인 restaurant에 name, location 등의 정보를 받으며 식당 정보를 렌더링하는 restaurantMapView 컴포넌트에 전달 
            
        - 내부 상태 & 이벤트
            
            별도 내부 상태나 사용자 이벤트를 가지지 않는다. (조회용) 
            
        - 에러 & 엣지 케이스
        - 스타일링
            
            각 정보를 flex로 grid 형태로 디자인한다. 
            
            회식 정보, 그룹 정보를 구분하는 섹션 레이아웃이 필요하다. 
            
    - **`RestaurantMapView` : 식당 위치 기반 지도 렌더링을 위한 뷰**
        - 개요
            
            식당 위치 정보에 기반해 지도를 렌더링하는 뷰 컴포넌트 
            
            카카오 지도 API를 사용하며 지도 확대, 이동 등 브라우저 상호작용이 필요하므로 클라이언트 컴포넌트로 구성
            
        - Props & Interface
            
            ```tsx
            interface RestaurantMapViewProps {
            	name: string; // 식당의 이름 
            	location: {
            	  latitude: number;  // 식당의 위도
            	  longitude: number; // 식당의 경도
            	 }
            }
            ```
            
        - 내부 상태 & 이벤트
            
            지도 영역을 렌더링하는 뷰로 상위 컴포넌트 (ReviewDiningInfoSection)으로부터 전달받은 위도/경도 값을 기준으로 카카오 지도 API를 사용해 지도를 렌더링한다. 
            
            지도 확대, 이동 등의 사용자 상호작용은 카카오 지도 api가 제공하는 기본 기능을 사용한다.
            
        - 에러 처리 & 엣지 케이스
            
            맵 뷰 로딩을 실패한 경우 텍스트 메시지 노출 : “지도 로딩에 실패했습니다. 다시 시도해주세요.” 
            
        - 스타일링
            
            name을 마커로 표시
            
            식당의 위치를 항상 센터로 고정
            
    - **`MyReviewDetailSection` : 사용자가 작성한 리뷰 내용**
        - 개요
            
            사용자 리뷰에 관한 디테일을 확인하는 영역이다. 사용자 리뷰의 별점, 리뷰시 선택한 태그, 리뷰에 작성한 텍스트를 정적으로 렌더링한다. 
            
        - Props & Interface
            
            ```tsx
            type SatisfactionCategory = 
              | 'TASTE'           // 맛있는 음식
              | 'ATMOSPHERE'      // 즐거운 분위기
              | 'SERVICE'         // 친절한 서비스
              | 'LOCATION'        // 최적 위치 (접근성)
              | 'GROUP_COMPATIBILITY' // 그룹 궁합도/케미
              | 'DINNER_SUCCESS';  // 회식 성공도
            
            interface MyReviewDetailSectionProps {
              reviewRating: number; // 리뷰 평점 1 ~ 5
              satisfactionCategories: SatisfactionCategory[]; // 사용자가 선택한 만족도 카테고리 
              reviewDescription: string; // 사용자가 작성한 리뷰 텍스트
            }
            ```
            
        - 내부 상태 & 이벤트
            
            내부 상태를 가지거나 사용자 상호작용 이벤트를 처리하지 않음 
            
        - 에러 처리 & 엣지 케이스
            - `satisfactionCategories`가 빈 배열인 경우
                
                → 만족 카테고리 태그 영역은 렌더링하지 않음
                
            - `reviewDescription`이 빈 문자열이거나 존재하지 않는 경우
                
                → `"작성하신 리뷰가 없습니다."` 안내 텍스트를 노출
                
        - 스타일링
            
            
            | 컴포넌트 | 상세 |
            | --- | --- |
            | `reviewRating` | 별점 형태의 Star Rating UI로 표시, 읽기 전용 컴포넌트 |
            | `satisfactionCategories` | 선택된 카테고리를 태그 그룹 형태로 노출, 클릭 불가능한 정적 요소 |
            | `reviewDescription` | 일반 텍스트 블록 |
            | 레이아웃 | 각 영역은 border를 사용하지 않고 vertical spacing으로 구분  |

## **상태 관리 전략 (State Management Strategy)**

- **Global State (Zustand Stores)**
    - authStore
    
    ```tsx
    type AuthStore = {
    	isAuthenticated: boolean; // 인증 유무 
    	accessToken: string | null; // 우리 서비스 액세스 토큰  
    	setAuth: (token: string) => void;
    	clearAuth: () => void; 
    }
    ```
    
    인증 상태에 따라 `isAuthenticated`, `accessToken`이 설정된다. 
    
    인증 상태로 진입하는 시점의 액션은 `setAuth`, 비인증 상태로 되돌리는 시점의 액션은 `clearAuth` 함수를 실행한다.
    
    | 함수 | 상황 | 동작 |
    | --- | --- | --- |
    | setAuth(token) | 로그인 성공시 호출 | 1. accessToken 저장 2. isAuthenticated = true 갱신 |
    | clearAuth() | 로그아웃 / 회원 탈퇴 / 인증 무효시 호출 | 1. accessToken 제거 2. isAuthenticated = false 변경 |
- **Local State (React useState)**
    
    UI 상태는 모달의 열림 여부와 같이 화면 표현을 제어하기 위한 일시적인 상태가 포함된다.  → useState , useReducer 
    
- **Tanstack Query**
    - 서버로부터 조회한 데이터 중 여러 컴포넌트에서 공유되거나 사용자 인터렉션에 따라 재요청이 발생하는 데이터는 서버 상태로 분류하여 클라이언트에서 별도의 동기화 관리가 필요하다.
    - Tanstack Query를 사용해 staleTime과 gcTime을 설정하고 데이터 캐시 생명 주기를 제어한다.
    - 불필요한 중복 요청을 줄이고, mutation 이후 refetch를 통한 일관된 상태 동기화를 수행한다.

## **API 연동 (API Integration)**

- 호출할 백엔드 API 목록
    
    
    | api | 페이지 | 상세 |
    | --- | --- | --- |
    | **POST `/api/v1/users/oauth`** | `/login` | 카카오 OAuth 로그인 |
    | **PATCH `/api/v1/users/me/profile`**  | `/onboarding/basic` | 온보딩 페이지, 사용자 기본 정보 입력 |
    | **POST `/api/v1/users/me/characteristics`** | `/onboarding/characteristic` | 온보딩 페이지, 사용자 개인 특성 입력  |
    | **GET `/api/v1/users/me/basic-information`** | `/mypage` | 마이페이지 진입시, 사용자 기본 정보 조회 → 프로필 카드에 정보 노출  |
    | **PATCH `/api/v1/users/me/push-notification`** | `/mypage` | 마이페이지 액션 중 푸시 알림 상태 설정  |
    | **DELETE `/api/v1/users/me`** | `/mypage` | 마이페이지 액션 중 회원 탈퇴 액션 |
    | **GET `/api/v1/users/nickname/duplicate?nickname={nickname}`** | `/onboarding/basic`, `/mypage/editProfile` | 닉네임의 중복 검사: 온보딩 페이지 사용자 기본 정보 입력 / 마이페이지의 프로필 수정 과정에서   |
    | **GET `/api/v1/users/me/reviews?limit={limit}&lastReviewId={lastReviewId}`** | `/mypage/reviews` | 마이페이지에서 사용자 리뷰 전체 목록 조회  |
    | **GET `/api/v1/reviews/{reviewId}`** | `/mypage/reviews/{reviewId}` | 리뷰 전체 목록 중 특정 리뷰만 상세 조회 |- API 호출 처리
    - useQuery: GET 요청
    - useInfiniteQuery: 리뷰 목록 조회 시 무한 스크롤을 위한 GET 요청
    - useMutation: POST/PATCH/DELETE 요청을 위해 사용

## 라우팅

- 리뷰 상세 조회 시 reviewId를 기준으로 동적 라우팅
- 로그인 정보가 없는 경우 /login 페이지로 리다이렉트

## 폼 처리 및 유효성 검증

React Hook Form을 사용하여 폼 상태 관리 및 유효성 검증 로직 구현 

- 사용자 입력 내용에 대해서 useForm 훅을 최상단 사용
- 실시간 유효성 검사는 onChange 시점에 동작, 닉네임 중복 검사는 onBlur 시점에 동작
- 오류시 토스트 메시지 혹은 필드 아래 헬퍼 텍스트로 노출

백엔드 API 명세에 따른 필드별 유효성 규칙 적용

## 에러 처리 및 로딩 관리

- 에러 처리
    - 400 / 409 / 입력값의 유효성 검사를 통과하지 못하는 경우 / 사용자 액션 (mutation) 중 네트워크 오류
        - 서버에서 보내준 에러 메시지를 명시적으로 처리하고 클라이언트에 메시지 노출
        - 토스트 메시지를 노출하는 경우 : 파일 업로드, 사용자 액션 중 네트워크 오류
        - 헬퍼 텍스트를 노출하는 경우 : 텍스트 입력 필드가 존재
    - 서버 내부 오류 (5xx) / 데이터 조회 중 네트워크 오류
        - /app 폴더에 error.tsx를 정의하고 에러 발생 시 대체 ui를 표시
        - 새로 고침 버튼 제공
    - 401 (인증 오류)
        - 사용자 토큰이 만료됐거나 로그인이 안된 경우
        - /login 페이지로 리다이렉트
    - 403 (권한 오류)
        - 접근 권한이 없음을 안내
        - /main 또는 이전 페이지 이동
    - 404 (리소스 없음)
        - not-found.tsx : 존재하지 않는 리소스 안내
- 로딩 관리
    - 적용 기준: Next.js 앱라우터를 사용해 데이터를 프리페칭 이후에도 클라이언트에서 비동기 처리로 인해 UI 영역의 렌더링 지연이 발생할 가능성이 있는 경우
    - `/mypage/reviews`
        
        개요 : 초기 프리페칭 이후 사용자의 스크롤 이벤트에 따라 리뷰 아이템을 조회하는 비동기 처리가 발생
        
        구성 : `isFetchingNextPage` 값이 true 인 경우 리뷰 아이템 하단에 스켈레톤 컴포넌트를 노출하고 로딩이 끝나면 해당 요소를 다시 노출
        
    - `/mypage/reviews/{reviewId}`
        
        `RestaurantMapView` 컴포넌트에서 카카오 지도 api를 호출하고 대기하는 과정에서 로딩 ui 사용 
        
        구성: 지도 컴포넌트만 Suspense 처리 후 로딩 ui 적용
        

# **이외 고려사항들 (Other Considerations) (Optional)**

# **함께 논의하고 싶은 내용 (Open Questions) (Optional)**

# **용어 정의 (Glossary) (Optional)**