# 5주차 : Node-RED 설치 및 연습

## 📚 목차

* [1) 개요](#1-개요)
* [2) 실습 환경](#2-실습-환경)
* [3) 사전 준비 및 설치](#3-사전-준비-및-설치)

  * [3-1. Node-RED 설치/업데이트](#3-1-node-red-설치업데이트)
  * [3-2. 편집기/대시보드 접속](#3-2-편집기대시보드-접속)
  * [3-3. 대시보드 노드 설치](#3-3-대시보드-노드-설치)
* [4) 대시보드 탭/그룹 구성](#4-대시보드-탭그룹-구성)
* [5) 과제 1 — 실시간 날씨 표시기](#5-과제-1--실시간-날씨-표시기)

  * [5-1. 목표](#5-1-목표)
  * [5-2. 사용 노드](#5-2-사용-노드)
  * [5-3. 플로우 개요](#5-3-플로우-개요)
  * [5-4. 주요 설정](#5-4-주요-설정)
  * [5-5. 테스트](#5-5-테스트)
  * [5-6. 스크린샷](#5-6-스크린샷)
* [6) 과제 2 — 타이머 & 카운트다운 알림](#6-과제-2--타이머--카운트다운-알림)

  * [6-1. 목표](#6-1-목표)
  * [6-2. 사용 노드](#6-2-사용-노드)
  * [6-3. 플로우 개요](#6-3-플로우-개요)
  * [6-4. 주요 설정](#6-4-주요-설정)
  * [6-5. 확장형(선택)](#6-5-확장형선택)
  * [6-6. 스크린샷](#6-6-스크린샷)
* [7) 과제 3 — 대문자 변환 & 문자열 필터링](#7-과제-3--대문자-변환--문자열-필터링)

  * [7-1. 목표](#7-1-목표)
  * [7-2. 사용 노드](#7-2-사용-노드)
  * [7-3. 플로우 개요](#7-3-플로우-개요)
  * [7-4. 주요 설정/코드](#7-4-주요-설정코드)
  * [7-5. 확장 아이디어(선택)](#7-5-확장-아이디어선택)
  * [7-6. 스크린샷](#7-6-스크린샷)
* [8) 트러블슈팅 메모](#8-트러블슈팅-메모)
* [9) 느낀점](#9-후기-및-느낀점)


## 1) 개요

본 문서는 라즈베리 파이에서 **Node-RED**를 설치하고, **대시보드(node-red-dashboard)**를 활용해 다음 3가지 과제를 구현한 실습 기록이다.

* 과제 1: 웹 API를 활용한 **실시간 날씨 정보 표시기**
* 과제 2: **사용자 지정 타이머 및 카운트다운 알림** 시스템
* 과제 3: **텍스트 대문자 변환 + 문자열 필터링**

---

## 2) 실습 환경

* Hardware: Raspberry Pi 4B (RealVNC로 원격 접속)
* OS: Raspberry Pi OS
* Tools: Node-RED 4.x, node-red-dashboard, Chromium
* 네트워크: 동일 LAN, 브라우저 접속 `http://<Pi IP>:1880`, 대시보드 `http://<Pi IP>:1880/ui`

---

## 3) 사전 준비 및 설치

### 3-1. Node-RED 설치/업데이트

터미널:

```bash
bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)
sudo systemctl enable --now nodered.service
```

### 3-2. 편집기/대시보드 접속

* 편집기: `http://localhost:1880` (파이 자체) 또는 `http://<Pi IP>:1880`
* 대시보드: `http://<Pi IP>:1880/ui`

### 3-3. 대시보드 노드 설치

편집기 우상단 **≡ → Manage palette → Install** 에서 `node-red-dashboard` 설치

> 보안 메모: 외부 공개 예정이면 **≡ → Settings → adminAuth** 설정 또는 `node-red admin init`으로 계정 보호 권장.

---

## 4) 대시보드 탭/그룹 구성

* Tab: **Lab5**
* Group: **Task1**, **Task2**, **Task3**
  (각 과제 위젯은 해당 Group에 배치)

---

## 5) 과제 1 — 웹 API를 활용한 실시간 날씨 정보 표시기

### 5-1. 목표

도시명을 입력하면 OpenWeatherMap API를 호출하여 **온도/습도/상태**를 대시보드에 표시.

### 5-2. 사용 노드

`ui_text input`, `ui_button`, `change`, `function`(2개), `http request`, `ui_text`, (선택) `debug`

### 5-3. 플로우 개요

```
[ui_text input(도시)] → [change: flow.city 저장]
[ui_button(조회)] → [function: URL 생성] → [http request]
                                   → [function: JSON 파싱] → [ui_text(현재 날씨)]
```

### 5-4. 주요 설정

* **ui_text input**

  * Label: `도시 이름`, Send on: *when Enter pressed*, Placeholder: `Seoul,KR`
* **change**

  * set `flow.city` to `msg.payload`
* **function: 요청 URL 생성**

```js
const city = flow.get("city") || "Seoul,KR";
const API  = "여기에_본인_API_KEY"; // OWM My API keys에서 발급
const url  = `https://api.openweathermap.org/data/2.5/weather?q=${encodeURIComponent(city)}&appid=${API}&units=metric&lang=kr`;
msg.method = "GET";
msg.url = url;
return msg;
```

* **http request**: Method → *use msg.method*, Return → a parsed JSON
* **function: 파싱**

```js
const d = msg.payload;
if (!d || !d.main) { msg.payload = "조회 실패: 도시명을 확인하세요."; return msg; }
const temp = d.main.temp;
const hum  = d.main.humidity;
const desc = (d.weather && d.weather[0] && d.weather[0].description) || "";
msg.payload = `현재 온도: ${temp} °C, 습도: ${hum} %, 상태: ${desc}`;
return msg;
```

### 5-5. 테스트

* `/ui`에서 `Seoul,KR` 입력 → **조회** → 결과 문자열 표시 확인

### 5-6. 스크린샷

* 편집기 플로우: `images/task1_flow.png`
* 대시보드 결과: `images/task1_ui.png`

---

## 6) 과제 2 — 사용자 지정 타이머 및 카운트다운 알림

### 6-1. 목표

대시보드에서 **초**를 입력하고 **시작**을 누르면 지정 시간 후 알림이 뜬다. (확장: 1초 간격 남은 시간 표시/취소)

### 6-2. 사용 노드(기본형)

`ui_numeric`, `change`, `ui_button`, `function`, `trigger` 또는 `delay`, `ui_notification`

### 6-3. 플로우 개요(기본형)

```
[ui_numeric(초)] → [change: flow.seconds 저장]

[ui_button(시작)] → [function: msg.delay(ms)] → [trigger: wait msg.delay]
                                               → [ui_notification: "타이머 종료!"]
```

### 6-4. 주요 설정

* **change**: set `flow.seconds` to `msg.payload`
* **function: ms 계산**

```js
const s = Number(flow.get("seconds") || 5);
msg.delay = s * 1000;
return msg;
```

* **trigger(마감용)**

  * Send: `nothing`
  * then: `wait for` → **msg.delay** (**또는** 0ms + *override with msg.delay* 체크)
  * then send: `타이머 종료! 설정 시간 완료`
  * extend/loop 옵션 해제

### 6-5. 확장형(선택)

* 1초 간격 **trigger**로 틱을 발생시켜 `ui_text`에 `남은 시간: N초` 표시
* 취소 버튼(`ui_button`) → `msg.reset=true`를 두 trigger에 연결하여 종료

### 6-6. 스크린샷

* 편집기 플로우: `images/task2_flow.png`
* 알림 토스트: `images/task2_ui.png`

---

## 7) 과제 3 — 텍스트 대문자 변환 + 문자열 필터링

### 7-1. 목표

문장을 입력하면 **대문자**로 변환하고, 금지어(`ERROR`) 포함 여부에 따라 **Warning/Success**를 분기 출력.

### 7-2. 사용 노드(기본형)

`ui_text input`, `function`, `switch`, `ui_text`×2, (선택) `debug`

### 7-3. 플로우 개요

```
[ui_text input] → [function: 대문자 변환] → [switch: contains "ERROR"]
                                           ├─→ [ui_text: Warning]
                                           └─→ [ui_text: Success]
```

### 7-4. 주요 설정/코드

* **function: 대문자 변환**

```js
const text = String(msg.payload ?? "");
msg.payload = text.trim().toUpperCase();
return msg;
```

* **switch**

  * Property: `msg.payload`
  * Rule1: `contains` → (type: **string**) 값: `ERROR` → 출력1
  * Rule2: `otherwise` → 출력2
* **배선 주의**: function에서 **두 ui_text로 직접 연결 금지**(동시 업데이트 발생)

### 7-5. 확장 아이디어(선택)

* `flow.forbidden = ["ERROR","FAIL","BLOCK"]` 배열로 관리하고 대소문자 무시 검사
* 한쪽이 갱신되면 반대쪽은 `change(msg.payload="")`로 클리어

### 7-6. 스크린샷

* 플로우: `images/task3_flow.png`
* `/ui`에서 금지어 포함/미포함 각각 결과: `images/task3_ui_warn.png`, `images/task3_ui_ok.png`

---

## 8) 트러블슈팅 메모

* **대시보드가 안 보임(/ui)**: `node-red-dashboard` 설치 여부, ui_* 노드 배치, Deploy 후 새로고침
* **HTTP 401/Invalid API key(과제1)**: OWM **My API keys**에서 키 발급/활성화 확인, 도시명 `Seoul,KR` 형식
* **Trigger가 고정 시간으로만 동작(과제2)**: `msg.delay` 사용 또는 *override with msg.delay* 체크
* **Warning/Success 동시 표시(과제3)**: switch 전 노드가 두 ui_text에 직결돼 있는지 배선 확인
* **Group 미지정 빨간 삼각형**: 각 ui_* 노드의 Group을 `[Lab5] TaskX`로 설정

---
## 9) 후기 및 느낀점

* **노드 간 “데이터 흐름”과 “설정(속성)”이 결과를 완전히 바꾼다는 걸 체감했다.**

  * 예: Trigger에서 `msg.delay`를 숫자 칸에 직접 입력하려다 막혔는데, *override with msg.delay* 체크로 해결.
  * 예: Switch 분기 전에 UI Text 두 개에 직결해서 **동시 업데이트**가 발생한 문제를 배선 정리로 해결.

* **디버그 노드와 작은 단위 테스트가 시간을 크게 줄였다.**

  * `ui_text input → debug`로 입력 값이 올바르게 들어오는지 먼저 확인하고 다음 노드로 확장.

* **외부 API 연동 시, 키 보안과 실패 케이스 처리가 중요함을 배웠다.**

  * OpenWeatherMap에서 API Key 활성화 지연/오타/도시명 포맷(예: `Seoul,KR`)이 실패 원인이 될 수 있음.
  * 과제 스샷/코드 공유 시 **키 마스킹** 필수!

* **대시보드 UX를 조금만 손보면 실습품질이 확 달라졌다.**

  * Task2에서 *남은 시간 표시/취소 버튼*을 추가하니 데모 설명이 쉬워짐.
  * Task1에서 도시 입력을 드롭다운/자동완성으로 바꾸면 사용자 실수 감소.

* **문제 해결 과정에서 원인-결과를 분리해 사고하는 습관이 생겼다.**

  * “배선(연결)” 문제인지, “노드 속성” 문제인지, “데이터 값” 문제인지 단계별로 확인.

### 다음에 개선/확장하고 싶은 점

* Task1: 도시 목록 JSON을 읽어 **드롭다운** 제공, 날씨 아이콘과 배경 색상 연동
* Task2: **진행률 게이지**/**일시정지**/**다중 타이머** 관리
* Task3: 금지어를 **UI로 추가/삭제**할 수 있게 하고, **정규식** 기반 필터로 확장
