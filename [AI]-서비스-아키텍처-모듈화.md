작성일 : 2026년 1월 8일<br>
작성자 : [jerry.kim](https://github.com/KT20201224), [hayden.jeong](https://github.com/james0103)

---

## 목차
1. [서버 아키텍쳐 플로우차트](#1-서버-아키텍쳐-플로우차트)
2. [서버별 책임 및 기능](#2-서버별-책임-및-기능)
3. [서버별 구성 상세](#3-서버별-구성-상세)

---

## 1. 서버 아키텍쳐 플로우차트

```mermaid
flowchart LR
	A("회식 장소 추천 서버")
	B("개인 특성 분석 서버")
	C("영수증 검증 서버")
	
	BE("백엔드 서버")
	DB["mongoDB<br>(READ ONLY)"]@{ shape: cyl, label: "mongoDB" }
	
	subgraph AI[AI 서버]
		A
		B
		C
	end
	
	A <--> BE
	B <--> BE
	C <--> BE
	
	DB <--> A
	DB <--> B

```

---

## 2. 서버별 책임 및 기능

모듈 경로 | 역할 | 상세 기능 | 분리 근거
-- | -- | -- | --
api/{version}/recommendations | 회식 장소 추천 | • 회식 확정시 장소 추천(최대 50개)<br>• 참석자 데이터 기반 | • 비즈니스 로직 분리<br>• API 버전 관리 용이
api/{version}/classify | 개인 특성 분석 | • 서비스 사용자 데이터를 가입시 분석<br>• 추천 서비스의 고도화를 위한 사용자 DB 갱신(Update) | • 비즈니스 로직 분리<br>• 스케쥴링 관리 가능
api/{version}/validation-receipt | 영수증 검증 | • 영수증 사진과 실제 방문한 장소의 유효 매칭 검증<br>• 이미지 분류 | • 비즈니스 로직 분리<br>• 테스트 용이성 증대

---

## 3. 서버별 구성 상세

미정

---
## 4. 아키텍처
```text
project/
├── agents/          # Agent 정의
├── tools/           # 커스텀 도구들
├── prompts/         # 프롬프트 템플릿
├── chains/          # 재사용 가능한 체인
├── graph/           # LangGraph 워크플로우
├── state/           # 상태 관리
└── services/        # 비즈니스 로직
```