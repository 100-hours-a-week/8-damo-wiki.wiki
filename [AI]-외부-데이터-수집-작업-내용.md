작성일 : 2026년 1월 20일<br>
작성자 : [jerry.kim](https://github.com/KT20201224), [hayden.jeong](https://github.com/james0103)

---
## 목차
1. [사용자 시나리오](#1-사용자-시나리오)
2. [프로그램 플로우](#2-프로그램-플로우)
3. [데이터 파이프라인](#3-데이터-파이프라인)
---

### 1. 사용자 시나리오
- 사용자가 직접 검색 범위를 지정할 경우
```mermaid
sequenceDiagram
    autoNumber
    User->>Program: 프로그램 실행
    Program->>User: 실행 조건 확인<br>1) 새 주소 입력 및 좌표 확인<br>2) 이전 주소로 스크래핑 시작 
    User->>Program: 실행 조건 입력
    loop 내부 동작
        Program-->Program: 수집 실행<br>*상세 흐름은 <br>하단 "3. 데이터 파이프라인"에서 확인 가능
    end
    Program->>User: 데이터 알림
```
- 특정 스케쥴(예. 매일 오전 6시)에 맞춘 작업 실행일 경우
```mermaid
sequenceDiagram
    autoNumber
    System->>Program: 프로그램 실행
    loop 내부 동작
        Program-->Program: 수집 실행<br>*상세 흐름은 <br>하단 "3. 데이터 파이프라인"에서 확인 가능
    end
    Program->>System: 완료 호출
    System->>System: 사용자 알림<br>(구현시 Discord 활용 예정)
```
---

### 2. 프로그램 플로우
- 문서 작성 중
```mermaid
stateDiagram-v2
    state if_state_1 <<choice>>
    state "프로그램 실행" as A
    state "지역 좌표 수집" as B1
    state "지역 좌표 저장" as B11
    state "이전 지역 로딩" as B2
    state "카카오 API 호출" as T1
    
    state if_state_2 <<choice>>
    state "로컬 데이터 저장" as TR11
    state "사용자 에러 로깅" as TR12

    state "네이버 수집 처리 요청" as TR21

    %카카오 API 호출 프로세스%
    [*] --> A
    A --> if_state_1
    if_state_1 --> B1: 처음 실행하거나<br>좌표를 변경하고 싶은 경우
    if_state_1 --> B2: 이전 데이터를 업데이트하고 싶은 경우
    B1 --> B11
    B11 --> T1
    B2 --> T1

    %호출 성공/실패 확인%
    T1 --> if_state_2
    if_state_2 --> TR11: 데이터 유효
    if_state_2 --> TR12: 데이터 오류

    %네이버 호출 프로세스%    
    TR11 --> TR21
    TR21 --> [*]

```
---

### 3. 데이터 파이프라인
```mermaid
flowchart LR
  A(["START"])
  B["카카오 데이터 수집"]
  C["카카오 데이터 직렬화(JSON)"]
  D["카카오 데이터 저장<br>(로컬)"]
  E["네이버 지도 검색<br>(카카오 데이터 기반)"]
  F["지도 데이터 수집"]
  G["지도 데이터 정제"]
  H["데이터 병합"]
  Z(["END"])

  A --> B --> C --> D --> E --> F --> G --> H --> Z
  
```