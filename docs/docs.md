# MapleStory Worlds Creator - Complete Reference Guide

> **Purpose**: 이 문서는 메이플스토리 월드 크리에이터를 활용해 게임을 제작할 때 필요한 핵심 지식을 체계적으로 정리한 학습 자료입니다.
>
> **공식 문서**: https://maplestoryworlds-creators.nexon.com/ko/docs
>
> **API Reference**: https://maplestoryworlds-creators.nexon.com/ko/apiReference

---

## Table of Contents

1. [메이플스토리 월드 개요](#1-메이플스토리-월드-개요)
2. [개발 환경 (Maker)](#2-개발-환경-maker)
3. [핵심 개념: Entity-Component 시스템](#3-핵심-개념-entity-component-시스템)
4. [Lua 스크립트 기초](#4-lua-스크립트-기초)
5. [기본 이벤트 함수](#5-기본-이벤트-함수)
6. [서버-클라이언트 아키텍처](#6-서버-클라이언트-아키텍처)
7. [API Reference 구조](#7-api-reference-구조)
8. [맵 제작](#8-맵-제작)
9. [UI 시스템](#9-ui-시스템)
10. [아이템 및 인벤토리 시스템](#10-아이템-및-인벤토리-시스템)
11. [Behavior Tree (AI 시스템)](#11-behavior-tree-ai-시스템)
12. [데이터 저장 및 네트워크](#12-데이터-저장-및-네트워크)
13. [퍼블리싱 및 배포](#13-퍼블리싱-및-배포)
14. [자주 사용하는 코드 패턴](#14-자주-사용하는-코드-패턴)
15. [공식 문서 링크 모음](#15-공식-문서-링크-모음)

---

## 1. 메이플스토리 월드 개요

### 1.1 플랫폼 소개

메이플스토리 월드(MapleStory Worlds)는 넥슨이 2021년 쇼케이스에서 공개하고, 2022년 9월 1일 국내 정식 서비스를 시작한 **UCC 게임 제작 플랫폼**이다.

- **엔진**: Unity 기반
- **스크립트 언어**: Lua
- **타겟 플랫폼**: PC, 모바일(iOS, Android)
- **핵심 가치**: 누구나 메이플스토리 IP 리소스를 활용해 자신만의 게임을 만들고 배포할 수 있음

### 1.2 활용 가능한 리소스

| 카테고리 | 설명 |
|---------|------|
| 캐릭터 리소스 | 1000개 이상의 헤어, 성형, 의상, 장비 무료 제공 |
| IP 리소스 | 메이플스토리, 바람의 나라, 큐플레이, 듀랑고 등 넥슨 IP |
| 제한사항 | 메이플스토리는 5차 업데이트 이전 리소스만 사용 가능 |
| 외부 리소스 | 저작권 문제 없는 외부 리소스 가져오기 가능 |

### 1.3 플랫폼 아키텍처 개요

```mermaid
graph TB
    subgraph "메이플스토리 월드 플랫폼"
        A[Maker<br/>게임 제작 도구] --> B[월드<br/>제작된 게임]
        B --> C[플레이어<br/>게임 플레이]

        A --> D[Script Editor<br/>Lua 코드 작성]
        A --> E[UI Editor<br/>인터페이스 제작]
        A --> F[Map Editor<br/>맵 제작]
    end

    subgraph "기술 스택"
        G[Unity Engine] --> H[Lua Script Runtime]
        H --> I[MSW API Layer]
        I --> J[Components / Services / Events / Logics]
    end
```

---

## 2. 개발 환경 (Maker)

Maker는 메이플스토리 월드의 통합 게임 제작 도구이다.

### 2.1 Maker 주요 패널

```mermaid
graph LR
    subgraph "Maker 인터페이스"
        A[Workspace<br/>리소스 관리] --> B[Hierarchy<br/>엔티티 계층 구조]
        B --> C[Scene<br/>맵/UI/테스트 뷰]
        C --> D[Property<br/>컴포넌트 속성 편집]
    end
```

| 패널 | 설명 |
|------|------|
| **Workspace** | 폴더 형식의 리소스 관리 공간. DefaultPlayer, BaseEnvironment 등 기본 폴더 포함 |
| **Hierarchy** | 제작 중인 게임의 엔티티를 부모-자식 계층 구조로 표시하는 패널 |
| **Scene** | UI, 맵, 테스트 중인 월드 상태를 시각적으로 확인하는 뷰 |
| **Property** | 선택된 엔티티의 컴포넌트 프로퍼티를 확인/변경하는 에디터 |
| **Script Editor** | Lua 스크립트를 작성하는 코드 에디터 |

### 2.2 Workspace 기본 구조

```
Workspace/
├── DefaultPlayer/          -- 기본 플레이어 엔티티 (아바타)
├── BaseEnvironment/        -- 기본 환경 설정
├── Maps/                   -- 맵 엔티티들
│   ├── Map01/
│   └── Map02/
├── UI/                     -- UI 엔티티들
└── Scripts/                -- 스크립트 컴포넌트들
```

> **공식 문서**: [Workspace](https://maplestoryworlds-creators.nexon.com/ko/docs?postId=121)

---

## 3. 핵심 개념: Entity-Component 시스템

### 3.1 개념 구조

메이플스토리 월드는 **Entity-Component** 패턴을 사용한다. 이것은 게임 오브젝트(Entity)에 다양한 기능(Component)을 조합하는 방식이다.

```mermaid
graph TD
    subgraph "Entity-Component 모델"
        E[Entity<br/>게임 오브젝트] --> C1[SpriteRendererComponent<br/>시각적 렌더링]
        E --> C2[RigidbodyComponent<br/>물리 엔진]
        E --> C3[ScriptComponent<br/>Lua 스크립트]
        E --> C4[TransformComponent<br/>위치/회전/크기]
    end

    subgraph "Component 구성"
        C1 --> P1[Properties<br/>멤버 변수]
        C1 --> F1[Functions<br/>함수]
    end
```

### 3.2 핵심 용어 정의

| 용어 | 영문 | 설명 |
|------|------|------|
| 엔티티 | Entity | 게임 세계의 모든 오브젝트 (플레이어, 몬스터, 아이템 등) |
| 컴포넌트 | Component | 엔티티에 추가하는 기능 단위 (렌더링, 물리, 스크립트 등) |
| 프로퍼티 | Property | 컴포넌트의 멤버 변수. 엔티티마다 다른 값을 가짐 |
| 스크립트 | Script | Lua로 작성하는 게임 로직 코드 |

### 3.3 엔티티 접근 방식

엔티티 간에는 **계층 구조(부모-자식)**를 통해 서로 접근할 수 있다.

```lua
-- 자기 자신의 엔티티 참조
local myEntity = self.Entity

-- 부모 엔티티 접근
local parentEntity = self.Entity.Parent

-- 자식 엔티티 접근 (이름으로)
local childEntity = self.Entity:GetChildByName("ChildName")

-- 다른 컴포넌트 접근
local spriteComp = self.Entity.SpriteRendererComponent
```

### 3.4 컴포넌트 추가/삭제

- Maker의 Property 패널에서 드래그 앤 드롭으로 추가
- 스크립트에서 동적으로 추가/삭제 가능

> **공식 문서**:
> - [Entities, Components, and Properties](https://maplestoryworlds-creators.nexon.com/ko/docs?postId=54)
> - [Referring to Entities and Components](https://maplestoryworlds-creators.nexon.com/ko/docs?postId=164)
> - [Adding and Deleting Components](https://maplestoryworlds-creators.nexon.com/ko/docs?postId=58)
> - [Property](https://maplestoryworlds-creators.nexon.com/ko/docs?postId=205)

---

## 4. Lua 스크립트 기초

### 4.1 Lua 언어 특징

Lua는 포르투갈어로 "달"을 의미하는 경량 스크립트 언어이다.

| 특징 | 설명 |
|------|------|
| 패러다임 | 멀티 패러다임 (절차적, 객체지향, 함수형) |
| 타입 | 동적 타이핑 |
| 성능 | 빠르고 가벼움 |
| 이식성 | 표준 C 컴파일러가 있는 모든 플랫폼에서 동작 |

### 4.2 변수 선언

```lua
-- 지역 변수 (권장) - 같은 함수/구문 내에서만 접근 가능
local playerName = "Hero"
local playerHP = 100
local isAlive = true

-- 전역 변수 (비권장) - MSW에서는 전역 변수 사용을 권장하지 않음
globalVar = "avoid this"
```

> **중요**: 메이플스토리 월드에서는 **전역 변수 사용을 권장하지 않는다**. 항상 `local` 키워드를 사용하자.

### 4.3 기본 문법

```lua
-- 조건문
if playerHP > 0 then
    print("Player is alive")
elseif playerHP == 0 then
    print("Player is dead")
else
    print("Invalid HP")
end

-- 반복문
for i = 1, 10 do
    print(i)
end

-- while 반복
local count = 0
while count < 5 do
    count = count + 1
end

-- 테이블 (배열 + 딕셔너리)
local inventory = {}
inventory[1] = "Sword"
inventory["potion"] = 5

-- 함수 정의
local function calculateDamage(atk, def)
    return math.max(1, atk - def)
end
```

### 4.4 Lua 특이사항 (다른 언어와 차이점)

| 항목 | Lua | Java/Kotlin 비교 |
|------|-----|-------------------|
| 배열 인덱스 | **1부터 시작** | 0부터 시작 |
| nil | 값이 없음을 표현 | null |
| 문자열 연결 | `..` 연산자 | `+` 연산자 |
| 같지 않음 | `~=` | `!=` |
| 논리 연산자 | `and`, `or`, `not` | `&&`, `||`, `!` |
| 주석 | `--` (한줄), `--[[ ]]` (블록) | `//`, `/* */` |

> **공식 문서**:
> - [메이플스토리 월드 루아 기초](https://maplestoryworlds-creators.nexon.com/ko/docs/?postId=822)
> - [메이플스토리 월드 루아 구문](https://maplestoryworlds-creators.nexon.com/ko/docs?postId=944)

---

## 5. 기본 이벤트 함수

기본 이벤트 함수란 **직접 호출하지 않아도 특정 조건에서 자동으로 호출되는 함수**이다. Unity의 MonoBehaviour 라이프사이클과 유사하다.

### 5.1 라이프사이클 이벤트

```mermaid
graph TD
    A[OnBeginPlay] -->|"엔티티 생성 시 1회"| B[OnUpdate]
    B -->|"매 프레임"| B
    B --> C[OnEndPlay]
    C -->|"엔티티 파괴 시 1회"| D[종료]

    style A fill:#4CAF50,color:white
    style B fill:#2196F3,color:white
    style C fill:#f44336,color:white
```

```lua
-- 엔티티가 월드에 생성될 때 1회 호출
function OnBeginPlay()
    log("Game Started!")
end

-- 매 프레임마다 호출 (게임 루프)
-- dt: 이전 프레임과의 시간 차이 (delta time)
function OnUpdate(dt)
    -- 매 프레임 실행할 로직
end

-- 엔티티가 월드에서 제거될 때 1회 호출
function OnEndPlay()
    log("Game Ended!")
end
```

### 5.2 주요 이벤트 함수 목록

| 이벤트 함수 | 호출 시점 | 사용 예시 |
|------------|----------|----------|
| `OnBeginPlay()` | 엔티티 생성 시 | 초기화, 변수 설정 |
| `OnUpdate(dt)` | 매 프레임 | 이동, 타이머, 상태 체크 |
| `OnEndPlay()` | 엔티티 파괴 시 | 정리, 저장 |
| `OnMapEnter()` | 맵 진입 시 | 맵별 초기화 |
| `OnMapLeave()` | 맵 퇴장 시 | 맵별 정리 |
| `HandleCollisionBegin(collider)` | 충돌 시작 | 피격, 아이템 획득 |
| `HandleCollisionEnd(collider)` | 충돌 종료 | 영역 이탈 |

### 5.3 스크립트 컴포넌트 기본 구조

```lua
-- Property 정의 (컴포넌트의 설정 가능한 값)
Property:
    [SerializeField]
    number Speed = 5
    [SerializeField]
    string Name = "Player"

-- 초기화
function OnBeginPlay()
    self.Speed = 5
end

-- 매 프레임 업데이트
function OnUpdate(dt)
    -- 게임 로직
end
```

> **공식 문서**: [MSW 기본 이벤트 함수](https://maplestoryworlds-creators.nexon.com/ko/docs/?postId=163)

---

## 6. 서버-클라이언트 아키텍처

### 6.1 개념

메이플스토리 월드는 **서버-클라이언트 모델**을 사용한다.

```mermaid
graph TB
    subgraph "Server (서버)"
        S[서버 프로그램<br/>단일 컴퓨터]
        S --> SL[게임 핵심 로직<br/>데이터 처리<br/>동기화 관리]
    end

    subgraph "Clients (클라이언트들)"
        C1[클라이언트 A<br/>PC/모바일]
        C2[클라이언트 B<br/>PC/모바일]
        C3[클라이언트 C<br/>PC/모바일]
    end

    S <-->|"요청/응답"| C1
    S <-->|"요청/응답"| C2
    S <-->|"요청/응답"| C3

    C1 --> CL1[유저 입력 처리<br/>시각적 출력]
    C2 --> CL2[유저 입력 처리<br/>시각적 출력]
    C3 --> CL3[유저 입력 처리<br/>시각적 출력]
```

### 6.2 역할 분담

| 구분 | 역할 | 예시 |
|------|------|------|
| **서버** | 게임 핵심 로직, 데이터 관리, 동기화 | HP 계산, 아이템 드롭 판정, 랭킹 |
| **클라이언트** | 유저 입력 처리, 시각적 출력 | 키 입력, 화면 렌더링, 사운드 |

### 6.3 프로퍼티 동기화

프로퍼티에는 **서버-클라이언트 동기화 설정**이 있어, 값이 변경될 때 자동으로 양쪽에 반영될 수 있다.

```lua
-- 서버에서만 실행되는 함수
function ServerFunction()
    -- 서버 로직
end

-- 클라이언트에서만 실행되는 함수
function ClientFunction()
    -- 클라이언트 로직 (UI 업데이트 등)
end
```

> **공식 문서**: [서버와 클라이언트](https://maplestoryworlds-creators.nexon.com/ko/docs?postId=207)

---

## 7. API Reference 구조

메이플스토리 월드 API는 4가지 대분류로 구성된다.

### 7.1 전체 구조

```mermaid
graph TD
    API[MSW API Reference] --> COMP[Components<br/>컴포넌트]
    API --> EVT[Events<br/>이벤트]
    API --> SVC[Services<br/>서비스]
    API --> LOGIC[Logics<br/>로직]

    COMP --> COMP1[SpriteRendererComponent]
    COMP --> COMP2[RigidbodyComponent]
    COMP --> COMP3[NameTagComponent]
    COMP --> COMP4[ScriptComponent]
    COMP --> COMP5[... 더 많은 컴포넌트]

    SVC --> SVC1[EntityService]
    SVC --> SVC2[UserService]
    SVC --> SVC3[ItemService]
    SVC --> SVC4[DataStorageService]
    SVC --> SVC5[InputService]
    SVC --> SVC6[SoundService]
    SVC --> SVC7[RoomService]
    SVC --> SVC8[SpawnService]
    SVC --> SVC9[CameraService]
    SVC --> SVC10[... 더 많은 서비스]

    style COMP fill:#4CAF50,color:white
    style EVT fill:#FF9800,color:white
    style SVC fill:#2196F3,color:white
    style LOGIC fill:#9C27B0,color:white
```

### 7.2 Components (컴포넌트)

엔티티에 추가하여 사용하는 **기능 단위**. 프로퍼티와 함수를 가진다.

| 컴포넌트 | 설명 |
|---------|------|
| `SpriteRendererComponent` | 2D 스프라이트 렌더링 |
| `RigidbodyComponent` | 물리 시뮬레이션 (중력, 충돌) |
| `TransformComponent` | 위치, 회전, 크기 |
| `ScriptComponent` | Lua 스크립트 로직 |
| `NameTagComponent` | 이름표 표시 |
| `ColliderComponent` | 충돌 감지 영역 |

> **공식 문서**: [Components](https://maplestoryworlds-creators.nexon.com/ko/apiReference/Components)

### 7.3 Events (이벤트)

API에서 발생하는 이벤트. 프로퍼티를 가지며 **발생 공간(서버/클라이언트) 정보**를 제공한다.

### 7.4 Services (서비스)

시스템 제작과 관련된 **핵심 기능**을 제공한다.

| 서비스 | 설명 | 주요 용도 |
|--------|------|----------|
| `EntityService` | 엔티티 검색/관리 | 엔티티 찾기, 생성, 삭제 |
| `UserService` | 유저 엔티티 관리 | 접속 유저 정보 조회 |
| `ItemService` | 아이템 시스템 | 아이템 생성, 지급, 관리 |
| `DataStorageService` | 데이터 영구 저장 | 세이브 데이터, 랭킹 |
| `InputService` | 유저 입력 처리 | 키보드, 터치 입력 감지 |
| `SoundService` | 사운드 재생 | BGM, 효과음 |
| `RoomService` | 방/채널 관리 | 멀티플레이 방 관리 |
| `SpawnService` | 엔티티 스폰 | 몬스터, 아이템 생성 |
| `CameraService` | 카메라 제어 | 화면 이동, 줌 |
| `HttpService` | HTTP 통신 | 외부 API 호출 |
| `EditorService` | 에디터 기능 | Maker 연동 |
| `InstanceMapService` | 인스턴스 맵 관리 | 개별 던전 생성 |
| `MobileShareService` | 모바일 공유 | SNS 공유 기능 |
| `CollisionService` | 충돌 관리 | 충돌 레이어 설정 |

> **공식 문서**: [API Reference](https://maplestoryworlds-creators.nexon.com/ko/apiReference)

### 7.5 Logics (로직)

게임 로직 제작에 필요한 유틸리티. 프로퍼티와 함수를 가진다.

---

## 8. 맵 제작

### 8.1 맵 관리 방법

맵 관리에는 2가지 방법이 있다:

1. **Hierarchy 패널**: maps 하위 엔트리의 컨텍스트 메뉴에서 관리
2. **Map List 창**: Window > Map List 메뉴에서 관리

### 8.2 맵 레이어 구조

```mermaid
graph TB
    subgraph "맵 레이어 (Map Layer)"
        L1[Foreground Layer<br/>전경 레이어]
        L2[Object Layer<br/>오브젝트 레이어]
        L3[Background Layer<br/>배경 레이어]
    end

    L1 --> |"캐릭터 앞에 표시"| R[렌더링 결과]
    L2 --> |"캐릭터와 같은 레벨"| R
    L3 --> |"캐릭터 뒤에 표시"| R
```

맵 레이어를 활용하면 **입체감 있는 게임 화면**을 구현할 수 있다.

### 8.3 인스턴스 맵

플레이어별 또는 파티별 **독립된 맵**을 생성할 수 있다. 던전이나 개인 공간에 활용.

> **공식 문서**:
> - [Creating and Managing Maps](https://maplestoryworlds-creators.nexon.com/ko/docs?postId=61)
> - [Map Layer](https://maplestoryworlds-creators.nexon.com/ko/docs?postId=53)
> - [Creating Instance Map](https://maplestoryworlds-creators.nexon.com/ko/docs?postId=540)

---

## 9. UI 시스템

### 9.1 UI Editor

Maker의 UI Editor를 사용하여 게임 인터페이스를 제작한다. 캐릭터 이름, 스탯 창, 채팅 창 등을 구현할 수 있다.

### 9.2 UI 구성 방식

UI도 **엔티티-컴포넌트 구조**를 따른다. UI 엔티티를 만들고 UI 컴포넌트를 조합한다.

```mermaid
graph TD
    subgraph "UI Entity 구성"
        UIE[UI Entity] --> BTN[ButtonComponent<br/>버튼]
        UIE --> TXT[TextComponent<br/>텍스트]
        UIE --> IMG[ImageComponent<br/>이미지]
        UIE --> SCROLL[ScrollComponent<br/>스크롤]
        UIE --> INPUT[InputFieldComponent<br/>입력 필드]
    end
```

### 9.3 기본 UI 컴포넌트

| 컴포넌트 | 설명 |
|---------|------|
| `ButtonComponent` | 클릭 가능한 버튼 |
| `TextComponent` | 텍스트 표시 |
| `ImageComponent` | 이미지 표시 |
| `ScrollComponent` | 스크롤 가능 영역 |
| `InputFieldComponent` | 텍스트 입력 |

> **공식 문서**:
> - [UI Editor](https://maplestoryworlds-creators.nexon.com/ko/docs?postId=120)
> - [Creating UI](https://maplestoryworlds-creators.nexon.com/ko/docs?postId=64)
> - [Basic UI Components](https://maplestoryworlds-creators.nexon.com/ko/docs?postId=744)

---

## 10. 아이템 및 인벤토리 시스템

### 10.1 아이템 데이터 생성 흐름

```mermaid
graph LR
    A[아이템 데이터셋 생성] --> B[아이템 속성 정의]
    B --> C[인벤토리 UI 제작]
    C --> D[아이템 드롭 로직]
    D --> E[아이템 획득/사용 스크립트]
```

### 10.2 ItemService 활용

`ItemService`를 통해 아이템 생성, 지급, 제거 등을 처리한다.

```lua
-- 아이템 서비스 사용 예시
local itemService = _Service["ItemService"]

-- 아이템 지급
itemService:GiveItem(playerEntity, itemId, count)

-- 아이템 제거
itemService:RemoveItem(playerEntity, itemId, count)
```

### 10.3 몬스터 드롭 아이템과 인벤토리 UI

몬스터 처치 시 아이템이 드롭되고, 인벤토리 UI에서 관리하는 시스템을 구현할 수 있다.

> **공식 문서**:
> - [Creating Item Data](https://maplestoryworlds-creators.nexon.com/ko/docs/?postId=1112)
> - [Creating Monster Drop Items and Inventory UI](https://maplestoryworlds-creators.nexon.com/ko/docs/?postId=943)
> - [Writing an Inventory UI Script](https://maplestoryworlds-creators.nexon.com/ko/docs?postId=946)

---

## 11. Behavior Tree (AI 시스템)

### 11.1 개념

Behavior Tree는 **몬스터나 NPC의 AI 행동 패턴**을 시각적으로 설계하는 시스템이다.

```mermaid
graph TD
    ROOT[Root<br/>행동 트리 루트] --> SEL[Selector<br/>선택 노드]
    SEL --> SEQ1[Sequence<br/>공격 시퀀스]
    SEL --> SEQ2[Sequence<br/>순찰 시퀀스]

    SEQ1 --> COND1[조건: 플레이어 감지?]
    SEQ1 --> ACT1[행동: 추적]
    SEQ1 --> ACT2[행동: 공격]

    SEQ2 --> ACT3[행동: 이동]
    SEQ2 --> ACT4[행동: 대기]
```

### 11.2 노드 타입

| 노드 | 설명 |
|------|------|
| **Selector** | 자식 노드 중 하나가 성공할 때까지 순서대로 실행 (OR) |
| **Sequence** | 모든 자식 노드가 성공해야 성공 (AND) |
| **Condition** | 조건 판단 (플레이어 거리, HP 등) |
| **Action** | 실제 행동 수행 (이동, 공격, 대기) |

> **공식 문서**: [Creating Behavior Tree Nodes](https://maplestoryworlds-creators.nexon.com/ko/docs?postId=1155)

---

## 12. 데이터 저장 및 네트워크

### 12.1 DataStorageService

플레이어의 게임 데이터를 **영구적으로 저장**하는 서비스이다.

```lua
-- DataStorageService 사용 예시
local dataStorage = _Service["DataStorageService"]

-- 데이터 저장
dataStorage:SetData(userId, key, value, function(success)
    if success then
        log("Data saved!")
    end
end)

-- 데이터 불러오기
dataStorage:GetData(userId, key, function(success, value)
    if success then
        log("Loaded: " .. tostring(value))
    end
end)
```

### 12.2 월드 인스턴스 통신

서로 다른 월드 인스턴스(방/채널) 간의 데이터 통신이 가능하다.

> **공식 문서**:
> - [DataStorageService](https://maplestoryworlds-creators.nexon.com/ko/apiReference/Services/DataStorageService)
> - [월드 인스턴스 통신](https://maplestoryworlds-creators.nexon.com/ko/docs?postId=999)

---

## 13. 퍼블리싱 및 배포

### 13.1 배포 프로세스

```mermaid
graph LR
    A[게임 제작<br/>Maker] --> B[테스트<br/>플레이 테스트]
    B --> C[퍼블리시<br/>월드 업로드]
    C --> D[심사<br/>넥슨 검토]
    D --> E[공개<br/>플레이 가능]
```

### 13.2 크리에이터 지원 프로그램

| 프로그램 | 설명 |
|---------|------|
| **메월드 Partners** | 인기 월드 크리에이터 밀착 지원, 개발 최적화 등 |
| **메월드 Next** | 성장 가능성 있는 크리에이터 대상, 6개월 간 최대 4,000만 원 지원금 |

### 13.3 운영 정책 주의사항

- 월드 및 월드 내 콘텐츠 관리 책임은 **크리에이터**에게 있음
- 외부 저작권 리소스 사용 시 권리 확보 필요
- 스크립트 보안: 클라이언트 코드가 원본 상태로 배포됨 (보안 주의)

---

## 14. 자주 사용하는 코드 패턴

### 14.1 플레이어 이동

```lua
-- 플레이어를 특정 위치로 이동
function MovePlayerTo(entity, x, y)
    entity.TransformComponent.Position = Vector2(x, y)
end
```

### 14.2 EntityService로 엔티티 찾기

```lua
-- EntityService는 8가지 함수를 제공하여 엔티티를 검색한다
-- 월드 경로, 엔티티 ID, 모델 ID 등을 파라미터로 받음

local entityService = _Service["EntityService"]

-- 이름으로 엔티티 찾기
local monster = entityService:GetEntityByName("Monster01")

-- 모든 엔티티 검색 (태그 기반)
local allMonsters = entityService:GetEntitiesByTag("monster")
```

### 14.3 UserService로 유저 찾기

```lua
-- UserService를 사용하여 접속 유저의 엔티티를 가져옴
local userService = _Service["UserService"]

-- 현재 접속한 유저 엔티티 가져오기
local userEntity = userService:GetUserEntityByPlayer(player)
```

### 14.4 충돌 처리

```lua
-- 충돌 시작 이벤트 핸들러
function HandleCollisionBegin(collider)
    local other = collider.Entity

    -- 태그로 판별
    if other:HasTag("enemy") then
        -- 피격 로직
        TakeDamage(10)
    elseif other:HasTag("item") then
        -- 아이템 획득
        PickupItem(other)
    end
end
```

### 14.5 타이머 구현

```lua
local timer = 0
local interval = 3 -- 3초마다 실행

function OnUpdate(dt)
    timer = timer + dt
    if timer >= interval then
        timer = 0
        -- 3초마다 실행할 로직
        SpawnMonster()
    end
end
```

### 14.6 NPC 대화 상호작용

```lua
-- NPC 상호작용 이벤트
function HandleInteract(player)
    -- 대화 UI 표시
    ShowDialog(player, "Welcome to my shop!")
end
```

### 14.7 사운드 재생

```lua
local soundService = _Service["SoundService"]

-- BGM 재생
soundService:PlayBGM("bgm_town")

-- 효과음 재생
soundService:PlaySFX("sfx_hit")
```

### 14.8 카메라 제어

```lua
local cameraService = _Service["CameraService"]

-- 카메라를 특정 위치로 이동
cameraService:SetPosition(Vector2(100, 200))

-- 줌 레벨 설정
cameraService:SetZoom(1.5)
```

---

## 15. 공식 문서 링크 모음

### 시작하기 (Getting Started)

| 문서 | URL |
|------|-----|
| 제작 가이드 활용법 | https://maplestoryworlds-creators.nexon.com/ko/docs/?postId=472 |
| Workspace | https://maplestoryworlds-creators.nexon.com/ko/docs?postId=121 |
| 스크립트 에디터 오리엔테이션 | https://maplestoryworlds-creators.nexon.com/ko/docs/?postId=56 |
| 공동 제작 팁 | https://maplestoryworlds-creators.nexon.com/ko/docs?postId=766 |

### 핵심 개념 (Core Concepts)

| 문서 | URL |
|------|-----|
| 엔티티, 컴포넌트, 프로퍼티 | https://maplestoryworlds-creators.nexon.com/ko/docs?postId=54 |
| 엔티티와 컴포넌트 참조 | https://maplestoryworlds-creators.nexon.com/ko/docs?postId=164 |
| 컴포넌트 추가/삭제 | https://maplestoryworlds-creators.nexon.com/ko/docs?postId=58 |
| 프로퍼티 | https://maplestoryworlds-creators.nexon.com/ko/docs?postId=205 |
| 엔티티 이벤트 시스템 | https://maplestoryworlds-creators.nexon.com/ko/docs?postId=176 |
| 엔티티 상태 제어 | https://maplestoryworlds-creators.nexon.com/ko/docs?postId=686 |
| 서버와 클라이언트 | https://maplestoryworlds-creators.nexon.com/ko/docs?postId=207 |

### Lua 스크립트

| 문서 | URL |
|------|-----|
| 루아 기초 | https://maplestoryworlds-creators.nexon.com/ko/docs/?postId=822 |
| 루아 구문 | https://maplestoryworlds-creators.nexon.com/ko/docs?postId=944 |
| 기본 이벤트 함수 | https://maplestoryworlds-creators.nexon.com/ko/docs/?postId=163 |
| Lua Executor | https://maplestoryworlds-creators.nexon.com/ko/docs?postId=1196 |
| 루아 프로파일링 | https://maplestoryworlds-creators.nexon.com/ko/docs?postId=1046 |

### 맵 & UI

| 문서 | URL |
|------|-----|
| 맵 생성과 관리 | https://maplestoryworlds-creators.nexon.com/ko/docs?postId=61 |
| 맵 레이어 | https://maplestoryworlds-creators.nexon.com/ko/docs?postId=53 |
| 인스턴스 맵 | https://maplestoryworlds-creators.nexon.com/ko/docs?postId=540 |
| UI 에디터 | https://maplestoryworlds-creators.nexon.com/ko/docs?postId=120 |
| UI 만들기 | https://maplestoryworlds-creators.nexon.com/ko/docs?postId=64 |
| 기본 UI 컴포넌트 | https://maplestoryworlds-creators.nexon.com/ko/docs?postId=744 |

### 게임 시스템

| 문서 | URL |
|------|-----|
| 아이템 데이터 생성 | https://maplestoryworlds-creators.nexon.com/ko/docs/?postId=1112 |
| 몬스터 드롭 아이템과 인벤토리 UI | https://maplestoryworlds-creators.nexon.com/ko/docs/?postId=943 |
| 인벤토리 UI 스크립트 | https://maplestoryworlds-creators.nexon.com/ko/docs?postId=946 |
| Behavior Tree 노드 생성 | https://maplestoryworlds-creators.nexon.com/ko/docs?postId=1155 |
| Badge 서비스 | https://maplestoryworlds-creators.nexon.com/ko/docs?postId=664 |
| 월드 인스턴스 통신 | https://maplestoryworlds-creators.nexon.com/ko/docs?postId=999 |
| 리소스 찾기 | https://maplestoryworlds-creators.nexon.com/ko/docs?postId=211 |
| LocalWorkspace | https://maplestoryworlds-creators.nexon.com/ko/docs?postId=1165 |
| 제작 프로세스 가이드 | https://maplestoryworlds-creators.nexon.com/ko/docs?postId=683 |
| 응용 제작 가이드 | https://maplestoryworlds-creators.nexon.com/ko/docs?postId=51 |

### API Reference

| 문서 | URL |
|------|-----|
| API Reference 가이드라인 | https://maplestoryworlds-creators.nexon.com/ko/apiReference/How-to-use-API-Reference |
| Components 전체 | https://maplestoryworlds-creators.nexon.com/ko/apiReference/Components |
| EntityService | https://maplestoryworlds-creators.nexon.com/ko/apiReference/Services/EntityService |
| UserService | https://maplestoryworlds-creators.nexon.com/ko/apiReference/Services/UserService |
| ItemService | https://maplestoryworlds-creators.nexon.com/ko/apiReference/Services/ItemService |
| DataStorageService | https://maplestoryworlds-creators.nexon.com/ko/apiReference/Services/DataStorageService |
| InputService | https://maplestoryworlds-creators.nexon.com/ko/apiReference/Services/InputService |
| SoundService | https://maplestoryworlds-creators.nexon.com/ko/apiReference/Services/SoundService |
| RoomService | https://maplestoryworlds-creators.nexon.com/ko/apiReference/Services/RoomService |
| SpawnService | https://maplestoryworlds-creators.nexon.com/ko/apiReference/Services/SpawnService |
| EditorService | https://maplestoryworlds-creators.nexon.com/ko/apiReference/Services/EditorService |
| Entity | https://maplestoryworlds-creators.nexon.com/ko/apiReference/Misc/Entity |
| WorldInstanceInfo | https://maplestoryworlds-creators.nexon.com/ko/apiReference/Misc/WorldInstanceInfo |

### 커뮤니티 & 외부 자료

| 자료 | URL |
|------|-----|
| 크리에이터 포럼 | https://forum.nexon.com/maplestoryworlds-creators/ |
| 나무위키 - 메이플스토리 월드 | https://namu.wiki/w/메이플스토리%20월드 |
| 인프런 강의 (h662) | https://www.inflearn.com/en/course/maplestory-worlds-h662 |

---

## Appendix: 학습 로드맵

```mermaid
graph TD
    subgraph "Phase 1: 기초 (1~2주)"
        A1[Maker 인터페이스 익히기] --> A2[Entity-Component 개념 이해]
        A2 --> A3[Lua 기본 문법 학습]
        A3 --> A4[기본 이벤트 함수 실습]
    end

    subgraph "Phase 2: 핵심 기능 (2~3주)"
        B1[맵 제작 및 레이어 활용] --> B2[UI 시스템 구현]
        B2 --> B3[서버-클라이언트 이해]
        B3 --> B4[EntityService/UserService 활용]
    end

    subgraph "Phase 3: 게임 시스템 (3~4주)"
        C1[아이템/인벤토리 시스템] --> C2[몬스터 AI - Behavior Tree]
        C2 --> C3[데이터 저장 - DataStorageService]
        C3 --> C4[인스턴스 맵/멀티플레이]
    end

    subgraph "Phase 4: 완성 및 배포"
        D1[게임 테스트 및 최적화] --> D2[퍼블리싱]
        D2 --> D3[운영 및 업데이트]
    end

    A4 --> B1
    B4 --> C1
    C4 --> D1
```

---

> **Note**: 이 문서는 메이플스토리 월드 크리에이터 센터 공식 문서와 커뮤니티 자료를 기반으로 정리되었습니다.
> 크리에이터 센터의 문서는 지속적으로 업데이트되므로, 최신 정보는 항상 [공식 크리에이터 센터](https://maplestoryworlds-creators.nexon.com/ko/docs)를 참고하세요.
>
> **Last Updated**: 2026-03-14
