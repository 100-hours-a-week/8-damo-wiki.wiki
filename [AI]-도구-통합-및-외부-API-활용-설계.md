작성일 : 2026년 1월 13일<br>
작성자 : [jerry.kim](https://github.com/KT20201224), [hayden.jeong](https://github.com/james0103)

---
## 목차
1. [외부 도구 설명](#1-외부-도구-설명)
2. [도구 사용 시점](#2-도구-사용-시점)
3. [구현계획](#3-구현계획)
4. [예상효과](#4-예상효과)
5. [서비스 적용 방식](#5-서비스-적용-방식)
---

## 1. 외부 도구 설명

| 도구 | 사용 방식 | 호출 주소(예시) | 설명 | 인증 필요 여부 | 응답 형식 | 사용 확정 여부 |
|------|-----------|-----------|------|----------------|------------|------------|
| Kakao Map API | HTTP REST API | https://dapi.kakao.com/v2/local/search/address.${FORMAT} | 주소 좌표 호출 | 필요 | JSON | 사용 확정 |
| Clova OCR API | HTTP REST API | {GATEWAY}/v1/{DomainId}/{InvokeKey}/document/receipt | 영수증 OCR 처리시 사용 | 필요 | JSON | 검토 필요 |
| Google Vision API | HTTP REST API(라이브러리 지원) | - | 영수증 OCR 처리시 사용 | 필요 | JSON | 검토 필요 |
---

## 2. 도구 사용 시점

### 1) 맵 API
```mermaid
graph LR
  A["그룹 주소 확인"] --> B["MAP API 호출"] --> C["음식점 DB의 좌표와 비교"] --> D["조건 거리 측정<br>(반경 5km 이내만 리스트 업)"]
  

  style B fill:#FFFF00,color:#000000
```
- 식당 추천 전에 전체 DB를 그룹 위치를 기반으로 1차 필터링을 진행합니다.
- 필터링을 통해 이후 노드의 계산에 부하를 감소할 수 있습니다.
- 맵 API는 Agent 방식이 아닌 단순 로직으로 계산합니다. 다만 AI 파이프라인에서 중요한 필터링 방식이므로 확인을 위해 작성합니다.

### 2) OCR API
```mermaid
graph LR
  A(["영수증 업로드"]) --> B{"영수증 T/F 체크"}

  subgraph OCR
    C["영수증 내용 분석"] --> D{"음식점 검증<br>(실제 해당 음식점인가? 아닌가?)"}
  end

  B --True--> OCR
  B --False--> X1["재업로드 요청"] --> A
  D --True--> E(["리뷰 작성 진행"])
  D --False--> X1

  style OCR color:#000000,stroke:#90EE90,stroke-width:2px;
```
- 영수증 이미지의 내용을 OCR로 파악한 뒤, 진위 여부를 검사합니다.
- 경우에 따라 API 호출 방식이 아닌 로컬 방식(tesseract.js, WASM)의 경우를 검토를 고려중입니다.
---

## 3. 구현계획
### - 직접 호출 방식(REST API)
#### 맵 API

- 그룹의 위치는 DB에 저장되는 데이터가 아니기 때문에 Agent로써는 요청이 들어올때 마다 체크를 해야합니다.
- 체크할때 카카오맵 API를 사용하며 이는 데이터 수집시 동일 API를 사용할 예정이기 때문입니다.(단위 변환의 문제를 해결할 수 있음)
- 설계 예시(의사 코드)
```python
@map_call
@map_errors
def get_group_coordinate(address: str):
    """
    실제로는 LLM이 맵 API를 호출하는 과정
    """
    # 예: requests.get(f"https://dapi.kakao.com/v2/local/search/{address}")
    # 이후 필터링 절차 실행
```

### - 툴-콜링(Tool Calling)
- **특정 시점의 Agent 에서 Tool-Calling 방식으로 호출 및 사용**

#### OCR API

- 영수증의 진위 여부 및 실제 지출 내역을 확인하기 위해 사용합니다.
- 서비스의 리뷰 작성의 진위 여부는 어뷰징을 방지하는 역할도 겸하기 때문에 필수적인 부분이며, 이미 OCR의 경우 Naver와 구글의 API가 압도적인 성능을 보여주는 것으로 벤치마크 확인이 가능합니다.
- MVP 설계 및 실제 사용량을 측정하여 둘 중 하나의 API를 선택할 계획입니다.<br>

항목 | 네이버 CLOVA OCR | Google Cloud Vision OCR |
-- | -- | -- |
서비스 제공사 | Naver Cloud (NAVER) | Google Cloud |
사용 방식 | REST API (JSON) | REST API / Client Libraries |
인증/키 방식 | 클라우드 콘솔에서 API 키 생성 후 X-OCR-SECRET헤더 | API 키 또는 OAuth 2.0 |
요금 / 비용 | 유료 + Free Plan 가능, 월 100건/이후 35,000원 월 정액 | 무료 매월 첫 1000건 포함, 이후 요청당 과금 ($1.50/1,000 요청)(Google Cloud) |
FastAPI 통합 용이성 | 가능(REST API) | 가능(REST + 클라이언트 라이브러리) | 가능(REST API)
공개된 정확도 | 상용 OCR로 글로벌 챌린지 수상 등 기술력 강조(NAVER CLOUD PLATFORM) | 다양한 언어에서 안정적 성능, 손글씨/Document OCR 지원(Google Cloud Documentation) |
언어 지원 | 한국어/영어/일본어 등 지원(guide.ncloud-docs.com) | 100+ 언어 지원(자동 감지 가능)(Google Cloud Documentation) |
출력/응답 형식 | JSON 텍스트 결과 + 위치정보 등 | JSON 구조화 결과 |
추가 기능 | 템플릿 OCR, 도메인별 최적화 | 이미지 분석/라벨/얼굴 등 Vision 기능 포함 |
복잡 문서/표 처리 | 기본 OCR, 템플릿 기반 추가 | DOCUMENT_TEXT_DETECTION으로 문서 OCR |
지원 도구/SDK | 공식 REST Docs | REST + 여러 언어 SDK |
강점 | 한국어 친화적, 템플릿 기반 빠른 추출 가능 | 글로벌 언어/생태계 연계 강점 |

- 설계 예시(의사 코드)
```python
from google.cloud import vision

@ocr_call
@ocr_errors
def analyze_receipt_with_ocr(content_base64: str  # Base64로 인코딩된 이미지):
    """
    실제로는 LLM이 OCR API를 호출하는 과정
    """
    """
    # 예: 
    client = vision.ImageAnnotatorClient()

    # 이미지 읽기
    with open(file_path, "rb") as f:
        content = f.read()
    
    image = vision.Image(content=content)

    # OCR 요청
    response = client.text_detection(image=image)
    texts = response.text_annotations    
    """
```
---

## 4. 예상효과
1) 맵 API
- 실시간으로 MAP 위치 정보를 확인하여 음식점 필터링이 가능합니다. 이는 Agent가 다뤄야 할 음식점의 범위를 줄여줍니다.

2) OCR API
- OCR의 경우 영수증 진위 여부 파악을 위해 중요합니다.
- <u>단, 아래 경우에 따라 Agent보다는 로컬 모델을 구동하는 것을 고려하고 있습니다.</u><br>
-> OCR API와 성능 비교를 통해 트레이드 오프 계산시 이득일 경우<br>
-> 프론트엔드 멤버의 포트폴리오 경험에 대한 논의 후 적용 예정<br>

---

## 5. 서비스 적용 방식

TBA

