작성일 : 2026년 1월 26일<br>
수정일 : 2026년 1월 26일<br>
작성자 : [jerry.kim](https://github.com/KT20201224), [hayden.jeong](https://github.com/james0103)

> [!IMPORTANT]
> 2026/01/26 접속 정보<br>
> URL : mongodb://mongo:runSxWWhSVnpptvRFNyIiioHCLfDnDxK@turntable.proxy.rlwy.net:24389 (패스워드 포함)<br>
> 호스트 : mongodb.railway.internal<br>
> db 이름 : damo<br>
> collection 이름 : restaurants<br>

### 스키마 field 및 value 타입
```json
{
  "_id": "고유 아이디 값 (objectId)" 
  "address_name": "지번 주소 (str)"
  "category_group_name": "카테고리명 : 음식점 | 카페 2개 타입 (str)"
  "category_detail": "세부 카테고리 : 피자, 양식 등 (str)",
  "phone": "식당 전화번호 (str)",
  "place_name": "식당명 (str)",
  "place_url": "식당 주소 : 카카오맵 주소 (str)",
  "road_address_name": "도로명 주소 (str)",
  "x": "카카오맵에서의 x 값(str)",
  "y": "카카오맵에서의 y 값(str)"
  "review_count": "리뷰갯수 : 추후 업데이트 예정(int)",
  "review_ids": "리뷰 상세 내용 id : 추후 업데이트 예정(array)",
  "is_naver_available": "네이버 예약 사용 가능 여부(boolean)"
  "naver_url": "네이버 플레이스 주소(string)",
  "shop_url": "매장 고유 주소(string)",
  "business_hour": [
    {
      "day": "요일 (str)",
      "time": "시간 : 예시) 11:30 - 22:00 (Break 15:00 - 17:00) (str)",
      "last_order": "마지막 주문 시간 (str, nullable)"
    },
  ],
  "amenities": "편의시설(array[str])",
  "menu_count": "메뉴 총 갯수(int)",
  "menus": [
    {
      "title": "메뉴명(str)",
      "price": "가격(int)",
      "description": "메뉴 설명(str)"
      "image_url": "메뉴 이미지 URL(array[str])" 
    },
  ], 
  "restaurant_review_keywords": [
    {
      "keyword": "리뷰 키워드 문구(str)",
      "count": "키워드 갯수(int)"
    }
  ]
```
### 스키마 실제 예시
```json
{
  "address_name": "경기 성남시 분당구 판교동 601-1",
  "category_group_name": "음식점",
  "category_detail": "해물,생선",
  "phone": "031-8017-2170",
  "place_name": "지안이네집",
  "place_url": "http://place.map.kakao.com/533312501",
  "road_address_name": "경기 성남시 분당구 판교공원로2길 66",
  "x": "127.091112069366",
  "y": "37.390277885063",
  "review_count": 0,
  "review_ids": [],
  "is_naver_available": false,
  "naver_url": "https://pcmap.place.naver.com/restaurant/1988082062/home?bk_query=%EC%A7%80%EC%95%88%EC%9D%B4%EB%84%A4%EC%A7%91&entry=bmp&from=map&fromPanelNum=2&timestamp=202601230733&locale=ko&svcName=map_pcv5&searchText=%EC%A7%80%EC%95%88%EC%9D%B4%EB%84%A4%EC%A7%91",
  "shop_url": "",
  "business_hour": [
    {
      "day": "월",
      "time": "16:00 - 22:30"
    },
    {
      "day": "화",
      "time": "16:00 - 22:30"
    },
    {
      "day": "수",
      "time": "16:00 - 22:30"
    },
    {
      "day": "목",
      "time": "16:00 - 22:30"
    },
    {
      "day": "금",
      "time": "16:00 - 22:30"
    },
    {
      "day": "토",
      "time": "16:00 - 22:30"
    },
    {
      "day": "일",
      "time": "정기휴무 (매주 일요일)"
    }
  ],
  "amenities": [
    "홍어삼합 / 홍어회 (국내산) 大105,000원",
    "홍어삼합 / 홍어회 (국내산) 大",
    "홍어삼합 / 홍어회 (국내산) 中80,000원",
    "홍어삼합 / 홍어회 (국내산) 中",
    "홍어삼합 / 홍어회 (수입산 ) 中55,000원",
    "홍어삼합 / 홍어회 (수입산 ) 中",
    "홍어삼합 / 홍어회 (수입산) 대80,000원",
    "홍어삼합 / 홍어회 (수입산) 대"
  ],
  "menu_count": 16,
  "menus": [
    {
      "title": "홍어삼합 / 홍어회 (국내산) 大",
      "price": 105000,
      "description": "직접 삭힌 목포•신안산 홍어는,찰진 식감과 붉은색을 띤 홍어의 알싸하고 오묘한 맛이 특징",
      "image_url": [
        "https://search.pstatic.net/common/?autoRotate=true&quality=95&type=f320_320&src=https%3A%2F%2Fldb-phinf.pstatic.net%2F20251216_183%2F1765880765624quW3G_JPEG%2FIMG_9241.jpeg"
      ]
    },
    {
      "title": "홍어삼합 / 홍어회 (국내산) 中",
      "price": 80000,
      "description": "",
      "image_url": [
        "https://search.pstatic.net/common/?autoRotate=true&quality=95&type=f320_320&src=https%3A%2F%2Fldb-phinf.pstatic.net%2F20251216_160%2F1765880637022yNir5_JPEG%2FIMG_9240.jpeg"
      ]
    },
    {
      "title": "홍어삼합 / 홍어회 (수입산 ) 中",
      "price": 55000,
      "description": "",
      "image_url": [
        "https://search.pstatic.net/common/?autoRotate=true&quality=95&type=f320_320&src=https%3A%2F%2Fldb-phinf.pstatic.net%2F20251216_170%2F1765880304386NkQzY_JPEG%2FIMG_9239.jpeg"
      ]
    },
    {
      "title": "홍어삼합 / 홍어회 (수입산) 대",
      "price": 80000,
      "description": "",
      "image_url": [
        "https://search.pstatic.net/common/?autoRotate=true&quality=95&type=f320_320&src=https%3A%2F%2Fldb-phinf.pstatic.net%2F20251216_219%2F1765881845881akVbr_JPEG%2FIMG_9245.jpeg"
      ]
    },
    {
      "title": "홍어찜 칠레산",
      "price": 55000,
      "description": "",
      "image_url": [
        "https://search.pstatic.net/common/?autoRotate=true&quality=95&type=f320_320&src=https%3A%2F%2Fldb-phinf.pstatic.net%2F20251216_59%2F17658818563751LcOm_JPEG%2FIMG_9246.jpeg"
      ]
    },
    {
      "title": "홍어무침",
      "price": 50000,
      "description": "",
      "image_url": []
    },
    {
      "title": "홍어전 小",
      "price": 27000,
      "description": "",
      "image_url": []
    },
    {
      "title": "홍어전 大",
      "price": 40000,
      "description": "",
      "image_url": []
    },
    {
      "title": "홍어애탕 中",
      "price": 33000,
      "description": "",
      "image_url": [
        "https://search.pstatic.net/common/?autoRotate=true&quality=95&type=f320_320&src=https%3A%2F%2Fldb-phinf.pstatic.net%2F20251216_94%2F17658840115699s5Lk_JPEG%2FIMG_9248.jpeg"
      ]
    },
    {
      "title": "홍어애탕 大",
      "price": 43000,
      "description": "",
      "image_url": [
        "https://search.pstatic.net/common/?autoRotate=true&quality=95&type=f320_320&src=https%3A%2F%2Fldb-phinf.pstatic.net%2F20251216_222%2F1765884002055x9fB0_JPEG%2FIMG_9248.jpeg"
      ]
    },
    {
      "title": "갑오징어 회",
      "price": 39000,
      "description": "",
      "image_url": []
    },
    {
      "title": "갑오징어 무침",
      "price": 43000,
      "description": "",
      "image_url": []
    },
    {
      "title": "해물파전",
      "price": 20000,
      "description": "",
      "image_url": [
        "https://search.pstatic.net/common/?autoRotate=true&quality=95&type=f320_320&src=https%3A%2F%2Fldb-phinf.pstatic.net%2F20251216_286%2F1765881873464x0HG3_JPEG%2FIMG_9244.jpeg"
      ]
    },
    {
      "title": "동태전",
      "price": 29000,
      "description": "",
      "image_url": []
    },
    {
      "title": "스팸 계란말이",
      "price": 18000,
      "description": "",
      "image_url": []
    },
    {
      "title": "어리굴젓",
      "price": 10000,
      "description": "",
      "image_url": []
    }
  ],
  "restaurant_review_keywords": [
    {
      "keyword": "음식이 맛있어요",
      "count": 11
    },
    {
      "keyword": "재료가 신선해요",
      "count": 7
    },
    {
      "keyword": "친절해요",
      "count": 6
    },
    {
      "keyword": "매장이 청결해요",
      "count": 6
    },
    {
      "keyword": "특별한 메뉴가 있어요",
      "count": 4
    },
    {
      "keyword": "차분한 분위기예요",
      "count": 1
    },
    {
      "keyword": "인테리어가 멋져요",
      "count": 1
    },
    {
      "keyword": "반찬이 잘 나와요",
      "count": 1
    },
    {
      "keyword": "특별한 날 가기 좋아요",
      "count": 1
    },
    {
      "keyword": "건강한 맛이에요",
      "count": 1
    }
  ]
}
```

### 스키마 활용 예시
```python
from pymongo import MongoClient

# 설정
uri = "mongodb://mongo:runSxWWhSVnpptvRFNyIiioHCLfDnDxK@turntable.proxy.rlwy.net:24389"
db_name = "damo"
col_name = "restaurants"
folder_path = "data/processed_restaurants"  # JSON 파일들이 들어있는 폴더 경로

# 실행
target_restaurant = mongo.read_one({"category_group_name": "음식점"})
print(f"조회된 정보: {target_restaurant}")

```

