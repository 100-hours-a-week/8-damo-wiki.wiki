# 다모 AI Wiki
### [서비스 바로가기](여기에_서비스_URL_삽입)
[AI Repository](여기에_백엔드_레포_URL_삽입)

<br />

## 목차
> - [API 엔드포인트](#API-엔드포인트)
> - [AI 아키텍쳐](#AI-아키텍쳐)
> - [배포 환경](#배포-환경)
> - [평가 도구](#평가-도구)

<br />

## API 엔드포인트


엔드포인트명 | 설명 | 상세 
-- | -- | --
/api/v1/recom | 추천 | 식당을 추천해줄 때 호출하는 API
/api/v1/reasoning_desc | 추천 이유 | 추천된 식당과 그룹 개인 데이터를 기반으로 추천 포인트를 문장으로 전달하는 API
/api/v1/rank | 리뷰기반 랭킹 | 식당 리뷰를 기반으로 특정 그룹이나 인원에 대한 랭킹을 매겨주는 API
/api/v1/classify | 특이사항의 긍/부정 분류 및 키워드 추출 | 유저의 특이사항 입력사항을 분류할 수 있는 형태로 변형하는 API
/api/v1/analyze_groups | 그룹간 유사도 및 성향 분석 | 그룹들 간의 유사도를 예측해서 유사 그룹에 추천하는 방식을 고도화하는 API


<br />

## AI 아키텍쳐

- 전체 아키텍쳐(26.01.06)
```mermaid
graph LR
  A["추천<br>LLM"]
  B["추천이유<br>sLM(w finetuning)"]
  C["리뷰기반 랭킹<br>LLM"]
  D["특이사항 분류<br>sLM(w finetuning)"]
  E["그룹간 유사도<br>LLM(RAG)"]
  
  BE["백엔드 서버"]
  
  subgraph AISV["AI 서버"]
	  A
	  B
	  C
	  D
	  E
  end

  
  A <--"/recom"--> BE
  B <--"/reasoning_desc"--> BE
  C <--"/rank"--> BE
  D <--"/classify"--> BE
  E <--"/analyze_groups"--> BE
  
```

<br />

## 배포 환경

<br />

## 평가 도구

<br />