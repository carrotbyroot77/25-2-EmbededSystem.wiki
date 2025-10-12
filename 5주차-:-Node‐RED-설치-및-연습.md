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
  * [5-6. 결과](#5-6-결과)
* [6) 과제 2 — 타이머 & 카운트다운 알림](#6-과제-2--타이머--카운트다운-알림)

  * [6-1. 목표](#6-1-목표)
  * [6-2. 사용 노드](#6-2-사용-노드)
  * [6-3. 플로우 개요](#6-3-플로우-개요)
  * [6-4. 주요 설정](#6-4-주요-설정)
  * [6-5. 확장형(선택)](#6-5-확장형선택)
  * [6-6. 결과](#6-6-결과)
* [7) 과제 3 — 대문자 변환 & 문자열 필터링](#7-과제-3--대문자-변환--문자열-필터링)

  * [7-1. 목표](#7-1-목표)
  * [7-2. 사용 노드](#7-2-사용-노드)
  * [7-3. 플로우 개요](#7-3-플로우-개요)
  * [7-4. 주요 설정/코드](#7-4-주요-설정코드)
  * [7-5. 확장 아이디어(선택)](#7-5-확장-아이디어선택)
  * [7-6. 결과](#7-6-결과)
* [8) 트러블슈팅 메모](#8-트러블슈팅-메모)
* [9) DHT11](#10-DHT11)
* [10) 느낀점](#10-후기-및-느낀점)


## 1) 개요

본 문서는 라즈베리 파이에서 **Node-RED**를 설치하고, 대시보드(node-red-dashboard)를 활용해 다음 3가지 과제를 구현한 실습 기록이다.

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

라즈베리파이 내의 터미널:

```bash
bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)
sudo systemctl enable --now nodered.service
```
_설치중_
<img width="300" alt="라즈베리파이 안에서 nodered 설치" src="https://github.com/user-attachments/assets/578f02a3-7c65-43d9-84c0-8f6925e4248a" />

_설치완료_
<img width="300" alt="라즈베리파이 안에서 nodered 설치 완료" src="https://github.com/user-attachments/assets/14f37cc1-23a3-48bf-bf5f-f97d694c7f4d" />


### 3-2. 편집기/대시보드 접속

* 편집기: `http://localhost:1880` (파이 자체) 또는 `http://<Pi IP>:1880`
* 대시보드: `http://<Pi IP>:1880/ui`

<img width="300" alt="chromium 실행하기" src="https://github.com/user-attachments/assets/56b4fc8a-e0e0-4f81-b15b-30cd55efd1d5" />

<img width="300" alt="chromium 실행" src="https://github.com/user-attachments/assets/a27cbe8f-6158-4016-ab29-57830753a122" />

<img width="300" alt="chromium 으로 NodeRed 실행하기" src="https://github.com/user-attachments/assets/ff612199-4b65-4ad8-8d30-5acd8c4f929d" />


### 3-3. 대시보드 노드 설치

편집기 우상단 **≡ → Manage palette → Install** 에서 `node-red-dashboard` 설치

> 보안 메모: 외부 공개 예정이면 **≡ → Settings → adminAuth** 설정 또는 `node-red admin init`으로 계정 보호 권장.

<img width="300" alt="팔레트 관리" src="https://github.com/user-attachments/assets/739b542c-1844-4497-99d2-e2a5c46cb499" />

<img width="300" alt="노드레드 대시보드 설치" src="https://github.com/user-attachments/assets/af015f9a-e640-4daf-a60d-866353d7618f" />


<img width="300" alt="real vnc에서 인터넷으로 노드레드대시보드 띄우기" src="https://github.com/user-attachments/assets/d557b97a-b64a-417a-a20b-a7e6802c5239" />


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
<img width="500" alt="과제 1 플로우" src="https://github.com/user-attachments/assets/69036ed6-8bdd-4831-b09c-6abc3a12e869" />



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

### 5-6. 결과

* 대시보드 결과: 
<img width="400" alt="과제 1 화면" src="https://github.com/user-attachments/assets/0595ee74-f175-45f3-8c2e-9f9d90f229f1" />

<img width="400" alt="과제 1 화면 버튼 입력 결과" src="https://github.com/user-attachments/assets/f87cad6f-c739-4b66-827c-d58d2d21b9da" />


---

## 6) 과제 2 — 사용자 지정 타이머 및 카운트다운 알림

### 6-1. 목표

대시보드에서 초를 입력하고 시작을 누르면 지정 시간 후 알림이 뜬다. (확장: 1초 간격 남은 시간 표시/취소)

### 6-2. 사용 노드(기본형)

`ui_numeric`, `change`, `ui_button`, `function`, `trigger` 또는 `delay`, `ui_notification`

### 6-3. 플로우 개요(기본형)

```
[ui_numeric(초)] → [change: flow.seconds 저장]

[ui_button(시작)] → [function: msg.delay(ms)] → [trigger: wait msg.delay]
                                               → [ui_notification: "타이머 종료!"]
```
<img width="500" alt="플로우" src="https://github.com/user-attachments/assets/b72fee92-4161-468b-ac30-6f99bd20d483" />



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

### 6-6. 결과

* 알림 결과 사진
<img width="500" alt="완성사진" src="https://github.com/user-attachments/assets/750029a4-f6ac-43e5-8cd2-32d82dd921ff" />

![time out](https://github.com/user-attachments/assets/0b13c32c-85f6-4e34-983b-d55dff7f11d4)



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

<img width="500" alt="플로우" src="https://github.com/user-attachments/assets/3597d000-10a1-422e-9a1e-1075e6ce1ac3" />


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

### 7-6. 결과

* 결과
<img width="300" alt="시도1" src="https://github.com/user-attachments/assets/11b5452b-b96e-4fa7-af95-7ba048f32263" />

<img width="300" alt="시도2" src="https://github.com/user-attachments/assets/88ff2fe7-9a9a-4418-8949-e59a4cffc35f" />

<img width="300" alt="시도3" src="https://github.com/user-attachments/assets/607ff904-192d-4e57-9df2-b3ad36c764dc" />

![20251012_230611](https://github.com/user-attachments/assets/941a2ed0-43d8-4f4b-9b07-d9fd162a4d8b)


---

## 8) 트러블슈팅 메모

* **대시보드가 안 보임(/ui)**: `node-red-dashboard` 설치 여부, ui_* 노드 배치, Deploy 후 새로고침
* **HTTP 401/Invalid API key(과제1)**: OWM **My API keys**에서 키 발급/활성화 확인, 도시명 `Seoul,KR` 형식
* **Trigger가 고정 시간으로만 동작(과제2)**: `msg.delay` 사용 또는 *override with msg.delay* 체크
* **Warning/Success 동시 표시(과제3)**: switch 전 노드가 두 ui_text에 직결돼 있는지 배선 확인
* **Group 미지정 빨간 삼각형**: 각 ui_* 노드의 Group을 `[Lab5] TaskX`로 설정

---
## 9) DHT11
# DHT11 - 라즈베리파이 4 + Node-RED 

### 1. 개요

DHT11은 온도와 습도를 측정할 수 있는 센서로, 라즈베리 파이와 함께 사용하여 환경 모니터링을 수행할 수 있다. 이 실습에서는 Python을 사용하여 DHT11 센서로부터 온도와 습도 데이터를 읽어오는 방법을 학습하고 이를 Node-RED와 연동한다.

### 2. 필요 장비

- 라즈베리 파이
- DHT11 온습도 센서
- 점퍼 와이어
- Python 라이브러리: `adafruit_dht`, `board`

### 3. 회로 연결

1. DHT11 센서를 브레드보드에 연결합니다.
2. DHT11의 VCC 핀을 라즈베리 파이의 3.3V 핀에 연결합니다.
3. DHT11의 GND 핀을 라즈베리 파이의 GND 핀에 연결합니다.
4. DHT11의 DATA 핀을 라즈베리 파이의 GPIO 4번 핀(D4)에 연결합니다.

### 코드는 아래와 같다.

```python
import time
import board
import adafruit_dht

dhtDevice = adafruit_dht.DHT11(board.D4)

try:
    while True:
        # 온도 및 습도 값 읽기
        temperature_c = dhtDevice.temperature        
        temperature_f = temperature_c * (9 / 5) + 32    
        humidity = dhtDevice.humidity
        
        # 값 출력
        print(f"Temp: {temperature_f:.1f}°F / {temperature_c:.1f}°C    Humidity: {humidity}%")
        
        # 2초 대기
        time.sleep(2.0)
```
### 4. 결과화면
<img width="400" alt="1" src="https://github.com/user-attachments/assets/85c50cf8-a32f-45eb-8b8b-083c4a9177b8" />


오류를 제대로 알아보려고 코드를 최대한으로 간소화시켜 GPIO핀 위치도 바꿔가며 실행해보았으나 계속 온습도 센서를 인식하지 못하는 문제가 발생하였다.

센서 교체 후 결과화면이 제대로 뜬다. 손가락으로 감싸니 온도가 조금 올라갔다.(제대로 작동하는 듯하다.)
<img width="400" alt="2" src="https://github.com/user-attachments/assets/a039d6c4-2ec5-4068-ac90-0bf42c7e8090" />


## Node-RED

### 1. 개요

DHT11 센서를 통해 온도와 습도 데이터를 수집하고, Node-RED를 사용하여 실시간으로 시각화한다.

### 2. 필요 장비

- Raspberry Pi (모델 상관 없음)
- DHT11 센서
- 브레드보드 및 점퍼 와이어
- Node-RED 설치 (Raspberry Pi에 사전 설치되어 있어야 함)

### 3. 실습 진행 
1. dht sensor 노드를 설치해준다.
<img width="400" alt="3" src="https://github.com/user-attachments/assets/f41de086-60eb-445e-a424-89537dfd0f6b" />
<br>

2. rpi-dht22 노드와 타임스탬프를 상세설정해준다.
<img width="400" alt="4" src="https://github.com/user-attachments/assets/26fa3177-def5-4963-aa6f-41ca817a7472" />

<img width="403" alt="5" src="https://github.com/user-attachments/assets/24db8aef-4d0a-48cb-a2ec-90d8b4864aa4" />
<br>

3. 연결과정을 구성하고 배포시켜준다.
<img width="400" alt="6" src="https://github.com/user-attachments/assets/2deebcbd-09d8-4b0d-b7ea-65188a39b623" />
<br>

4. 대시보드에 접속하고 결과화면을 확인해준다.

-손으로 감쌌을 때 변화가 일어나는지도 확인해준다
<img width="400" alt="image" src="https://github.com/user-attachments/assets/8c1eeee2-a0a5-4310-ba7e-a34ecd45f1b4" /><br>

<br>

.(손으로 감싸니 온도와 습도 모두 증가하였다.)
<img width="400" alt="8" src="https://github.com/user-attachments/assets/3a80c495-c924-4c88-975d-8b2bac6e17ac" /><br>


---
## 10) 후기 및 느낀점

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
