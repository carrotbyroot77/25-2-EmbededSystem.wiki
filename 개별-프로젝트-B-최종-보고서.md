# 프로젝트 B 최종 보고서

## 0. 표지(Template)

* 과목명: 임베디드 시스템
* 프로젝트명: 개별 프로젝트 B **게임형 스마트 분리수거 (AI Recycling Assistant)**
* 제출자: 백세희 202210019 컴퓨터공학
* 지도교수: 유대현 교수님
* 제출일: 2025년 12월 24일

---

## 1. 초록(Abstract)

본 프로젝트는 **라즈베리파이 기반 분리수거 장치**를 제작했다.


1. <strong>로드셀(HX711)</strong>로 투입 이벤트를 감지하고
2. <strong>버튼</strong>으로 팀(RED/BLUE)을 선택하며<br>
3. <strong>카메라 + TFLite</strong>로 분류 결과를 추론한 뒤,<br>
4. 미션과의 일치 여부에 따라 <strong>점수 룰</strong>을 적용하고<br>
5. <strong>SQLite</strong>를 DB로 이벤트 기록을 저장, <br>
6. <strong>Node-RED Dashboard</strong>로 실시간 시각화하는 게임형 시스템을 구현하였다. <br>


이를 통해 분리수거 행위를 **게임식 참여형 상호작용**으로 재구성하였다.

---

## 2. 서론(Introduction)

### 2.1 연구/개발 배경

분리수거는 규정이 존재함에도 불구하고 실제 환경에서는 **오분류·혼입**이 빈번하며, 사용자 입장에서는 분리수거는 '번거로운 일'로 인식되어 참여 동기가 약하다. 따라서 따라서 <strong>행동을 유도하는 장치(피드백·보상)</strong>가 필요하다.


### 2.2 목표

본 프로젝트의 목표는 다음과 같다.

* **투입 감지 자동화 :** 로드셀로 '쓰레기 투입 이벤트'를 안정적으로 감지
* **게임 요소 적용 :** 팀 선택(RED/BLUE) 및 점수 시스템으로 참여 유도
* **AI 분류 결합 :** 카메라 + TFLite로 분류 결과를 입력으로 활용
* **증빙/확장 기반 :** SQLite에 이벤트 로그 저장 및 대시보드 시각화

### 2.3 기대효과

* 실시간 피드백(점수/정답 여부)으로 참여 흥미 유발
* 로그 누적을 통한 통계·분석·모델 개선 등 확장 가능

---

## 3. 시스템 개요(System Overview)

### 3.1 전체 구성 요약

* 입력: 로드셀(무게), 버튼(팀), 카메라(이미지/분류결과)
* 처리: Python 센서/분류 처리 → MQTT 전달 → Node-RED에서 룰/상태/저장/표시
* 출력: Dashboard(실시간 점수/상태), SQLite(이벤트 기록)

### 3.2 시스템 전체 구성도

1. [MQTT Message/Data Flow <strong>(흐름도)</strong>] mermaid로 제작<br>
`센서 데이터가 어떤 토픽으로 publish되고, Node-RED가 이를 subscribe하여 DB 저장 및 Dashboard 갱신으로 이어지는 흐름을 요약한다`<br>

```mermaid
flowchart LR
  LC["Loadcell (HX711)"] --> PY1["Python: loadcell_mqtt.py"]
  BTN["Buttons RED/BLUE"] --> PY2["Python: buttons_mqtt.py"]
  CAM["USB Camera"] --> PY3["Python: camera + TFLite"]

  PY1 -->|"MQTT: projectB/loadcell"| MQ[(Mosquitto)]
  PY2 -->|"MQTT: projectB/buttons"| MQ
  PY3 -->|"MQTT: projectB/camera"| MQ

  MQ --> NR["Node-RED: Game Logic"]
  NR --> DB[(SQLite)]
  NR --> UI["Dashboard"]
```
<br>

2. [System Architecture <strong>(구성도)</strong>] Eraser로 제작<br>
`프로젝트B의 전체 컴포넌트와 역할(Edge/MQTT/Node-RED/DB/UI)을 한눈에 보여준다.`<br>
<img width="1200" alt="diagram-export-2025 -12 -24 -오후-8_22_41" src="https://github.com/user-attachments/assets/466428d1-03f5-4bf7-bc18-fb1dad2fbb63" />

<br>


3. Node-RED 플로우<br>
① 로드셀 무게를 Current Weight/Point로 변환해 대시보드에 표시하고, 버튼 MQTT로 현재 팀(RED/BLUE) 전환을 처리하는 입력·표시 플로우<br>
<img width="700" alt="플로우 1" src="https://github.com/user-attachments/assets/a5cb505c-7796-4c40-8a47-793c27d95cee" />

<br>
<br>
<br>

② 로드셀 MQTT 데이터를 받아 팀 점수 계산/이벤트 기록(Recent Events) 갱신하고, SQLite(DB) 저장까지 처리하는 메인 게임 로직 플로우<br>
<img width="700" alt="플로우2" src="https://github.com/user-attachments/assets/651665ad-088c-4205-968c-c5d3f42c0dcd" />

<br>
<br>


③ 카메라 MQTT 분류 결과를 받아 최신 분류값(Latest Class) 저장·표시하고, 미션/상태 텍스트 초기화·UI 제어를 담당하는 카메라/미션 플로우<br>
<img width="700" alt="플로우3" src="https://github.com/user-attachments/assets/6da34b25-6882-417e-a918-facd790deae9" />

---

## 4. 개발 환경 및 사용 기술(Development Environment)

### 4.1 하드웨어 구성

| 구성요소             | 역할            |
| ---------------- | ------------- |
| Raspberry Pi 4B  | 시스템 실행/통신/추론  |
| Loadcell + HX711 | 무게 측정 및 투입 감지 |
| RED/BLUE 버튼      | 팀 선택 입력       |
| USB 카메라          | 이미지 입력 및 분류   |

#### 하드웨어 배선/실물 사진
(1) Loadcell + HX711 장치 사진 <br> 
<img width="700" alt="image" src="https://github.com/user-attachments/assets/1f28950f-ad6d-4d93-a2a8-40ebc59e9afd" />

<br> 

(2) Raspberry Pi 4B, RED/BLUE 버튼, USB 카메라, Loadcell + HX711<br>
<img width="700" alt="image" src="https://github.com/user-attachments/assets/de0cb2e4-5983-4607-993f-2068c65b83c4" />



### 4.2 소프트웨어 구성

| 구성요소               | 역할                         |
| ------------------ | -------------------------- |
| Python             | 센서/버튼/카메라 처리, MQTT publish |
| Mosquitto(MQTT)    | 메시지 브로커(연결/구독/발행)          |
| Node-RED           | 게임 룰/상태 관리/DB 저장/대시보드      |
| SQLite             | 이벤트 로그 저장(증빙/분석용)          |
| tflite-runtime     | 경량 추론(TFLite 모델 실행)        |
| Node-RED Dashboard | 점수판/상태/UI 출력               |

---

## 5. 핵심 설계 및 구현(Design & Implementation)

## 5.1 투입 이벤트 감지(Loadcell Event Trigger)

### 5.1.1 설계 의도

무게는 계속 변동할 수 있으므로, `현재 무게 값` 만으로는 게임 이벤트를 정의하기 어렵다. 따라서 본 프로젝트에서는 **threshold 기반 이벤트 트리거**를 도입하여, 특정 무게 이상으로 올라가는 `순간`을 **1회 투입 이벤트**로 정의했다.

### 5.1.2 동작 논리

* `prevWeight < threshold` AND `currentWeight >= threshold` → **eventTriggered = true**
* 동일 물체가 올려진 상태에서 반복 트리거가 발생하지 않도록 **상승 순간 1회**로 제한

#### Debug 로그/대시보드에서 eventTriggered 확인 화면

* Node-RED debug 창, MQTT 메시지( JSON )가 찍히는 화면<br>

<img width="700" alt="19 플로우 + 디버그 화면" src="https://github.com/user-attachments/assets/40856564-5fa3-4cdc-87ad-62d68df5c846" />


---

## 5.2 팀 선택(Buttons → Current Team)

### 5.2.1 설계 의도

사용자가 분리수거 행위에 참여하도록 하기 위해,**개인 점수** 대신 **팀 기반 경쟁 구조**를 적용했다. 버튼 입력을 통해 현재 팀을 선택하고, 해당 팀의 점수에 반영되도록 구현했다.

### 5.2.2 구현 개요

* Python에서 버튼 입력 감지 → MQTT 발행
* Node-RED에서 수신 → `currentTeam` 상태 갱신 → Dashboard 표시

#### Current Team이 바뀌는 Dashboard 화면

* 팀별 버튼 누르기
1. BLUE/None/RED <br>
<img width="300" alt="22  팀 등장" src="https://github.com/user-attachments/assets/5dcea763-d067-454e-bef6-0b3cdbf8b8aa" />

<img width="300" alt="23  팀 노운" src="https://github.com/user-attachments/assets/7c11ef47-e80a-4725-91b1-51505ae63697" />

<img width="300" alt="팀 레드" src="https://github.com/user-attachments/assets/21354ce9-9c9c-4365-8714-0980e97864ef" />


---

## 5.3 AI 분류 연동(Camera + TFLite)

### 5.3.1 설계 의도

분리수거 게임의 핵심은 **정답/오답 판정**이며, 이를 위해 카메라 기반 분류 결과(라벨)를 입력으로 사용한다.

### 5.3.2 처리 흐름

* 카메라 입력 확보(`/dev/video0` 확인)
* TFLite 모델로 추론 → `label`, `confidence` 생성
* MQTT로 분류 결과 발행 → Node-RED에서 판정/점수 반영

#### 분류 결과가 Dashboard에 표시되는 화면

* **Latest Class: metal (0.xx** 같은 형태 <br>
<img width="200" alt="대시보드" src="https://github.com/user-attachments/assets/991554b3-873c-48ce-8f9b-7424294e82e3" />


---

## 5.4 게임 룰(미션-정답 판정-점수)

### 5.4.1 미션 기반 판정

* 게임 시작(또는 새로고침) 시 <strong>mission(예: paper/plastic/metal)</strong>을 설정<br>
* 투입 이벤트 발생 시 AI 분류 라벨과 mission을 비교하여 정답 여부 결정<br>

* 미션은 웹 새로고침하면 Paper, Plastic, Metal 중에 하나로 랜덤하게 바뀐다.<br>

https://github.com/user-attachments/assets/5bc66403-9e06-4774-a18c-a5ff7a9c1428

### 5.4.2 점수 반영(예시)

| 조건 | 처리               |
| -- | ---------------- |
| 정답 | +점수(예: +10)      |
| 오답 | -점수(예: -5) 또는 0점 |

> |무게값| / 10 == Point 점수

#### 정답/오답 팝업(Toast) 또는 이벤트 결과가 표시되는 화면

* 정답(OK) 시연 사진 + 오답(NG) 시연 사진<br>

①-1 Node-red 웹에서 확인한 <strong>정답(OK)/<strong>사진<br>
<img src="https://github.com/user-attachments/assets/4d088b2e-cb05-4b7d-8e11-99ad3f2511ac" width="700" /><br>


①-2 Node-red 웹에서 확인한 <strong>정답(OK)/<strong>사진<br>
<img src="https://github.com/user-attachments/assets/173fb5fb-064f-49f5-9d99-96f8057a7d67" width="700" /><br>


② 모바일에서 오답(NG) 확인한 사진<br>
<img src="https://github.com/user-attachments/assets/500c9a73-fe62-4247-903d-20ccdee27ec8" width="700" /><br>

### 5.4.3 Toast 팝업이란

**토스트(팝업) 알림에 사용된 핵심 노드**<br>

* **`ui_toast`** : `msg.payload`를 토스트(또는 OK/Cancel 다이얼로그)로 띄우는 노드. `msg.topic`이 있으면 제목으로 사용 가능.<br>
  *(참고: node-red-dashboard는 2024-06-27 이후 deprecated 안내가 있음)*


---

## 보통 토스트를 만들 때 함께 묶이는 구성 노드

| 역할        | 자주 쓰는 노드                               | 하는 일                                                     |
| --------- | -------------------------------------- | -------------------------------------------------------- |
| 이벤트 입력    | `mqtt in` / `inject`                   | (센서/버튼/카메라 등) 이벤트를 흐름으로 넣음                               |
| 조건 분기     | `switch`                               | 예: `eventTriggered==true`일 때만 토스트 발생                     |
| 메시지 조립    | `function` / `change`                  | 토스트에 띄울 문구를 `msg.payload`로 만들고, 필요하면 `msg.topic`(제목)도 설정 |
| 중복 방지/쿨다운 | `trigger` / `delay` / `rbe`            | 같은 알림이 연속으로 뜨는 것 방지(디바운스/쿨다운)                            |
| 출력(팝업)    | `ui_toast`(v1) / `ui-notification`(v2) | 최종적으로 화면에 토스트 팝업 표시 ([Unpkg][1])                         |

* **Toast Notification Flow**: <br>
MQTT로 수신된 이벤트를 Switch/Function으로 가공하여 `msg.payload`에 알림 문구를 만들고,<br> Dashboard의 `ui_toast`(v1) 또는 `ui-notification`(v2) 노드로 토스트 팝업을 표시한다.<br>
---

## 6. 데이터베이스 설계 및 저장(SQLite)

### 6.1 저장 목적

* `이벤트가 실제로 발생했고, 어떤 근거로 점수가 계산되었는지`를 남겨 **증빙성과 확장성** 확보
* 향후 통계(팀별 점수 추이, 오분류 비율 등)로 변환도 용이도록 설계

### 6.2 테이블 설계

```mermaid
erDiagram
  TRASH_EVENTS {
    datetime ts
    string team
    float weight_g
    string mission
    string label
    float confidence
    int is_correct
    int delta_score
  }
```

#### SQLite 테이블 조회 결과 화면

* DB 저장 테스트용 파일인 'trash_events'로 이벤트/로그 테이블에 무게 측정 값을 저장해서<br>
* 최근 10개 값이 결과가 보이게 함
>  `SELECT * FROM trash_events ORDER BY ts DESC LIMIT 10;` 
<img width="700" alt="trash" src="https://github.com/user-attachments/assets/07f59d29-1a23-4f76-bf07-d3eb7cac55ad" />

---

## 7. 대시보드 구성(Dashboard)

### 7.1 구성 의도

발표 및 실사용을 고려하여, 한 화면에서 다음을 즉시 확인 가능하도록 설계했다.

* 현재 팀 / 팀 점수
* 최신 분류 결과
* 최근 이벤트 기록(테이블 형태)

### 7.2 주요 UI 요소

| 요소             | 의미                    |
| -------------- | --------------------- |
| Current Team   | 버튼 입력으로 선택된 팀         |
| RED/BLUE Score | 팀별 누적 점수              |
| Latest Class   | 최신 분류 라벨 및 confidence |
| Recent Events  | 최근 투입 이벤트 로그          |

#### Dashboard 전체 화면(웹/모바일)

* 웹에서 보이는 화면<br>
<img width="700" alt="trash" src="https://github.com/user-attachments/assets/a36a362b-0c89-4ac6-abf5-05476156274e" />
<br>
<br>

* 모바일에서 보이는 화면(영상)


https://github.com/user-attachments/assets/297fcd19-6825-4331-8b81-40ffd942d164


---

## 8. 테스트 및 결과(Testing & Results)

### 8.1 기능별 테스트 항목

| 테스트 항목            | 기대 결과                  | 결과            |
| ----------------- | ---------------------- | ------------- |
| 로드셀 threshold 트리거 | 상승 순간 1회만 이벤트 발생       | 성공            |
| 버튼 입력             | 팀 상태가 정확히 전환           | 성공            |
| MQTT 전달           | Node-RED로 데이터 유실 없이 전달 | 성공            |
| AI 분류 표시          | 라벨/확률이 실시간 업데이트        | 성공(또는 조건부 성공) |
| DB 저장             | 이벤트 발생 시 1행 저장         | 성공            |
| 점수 룰              | 정답/오답에 따라 점수 반영        | 성공            |
<br>

> AI 분류 정확도가 모델/조명/각도에 따라 약간의 오차가 있었다.<br>
> 예: 밝은 조명, 배경 단색, 카메라 거리 30cm 등<br>
> 가장 잘 나오는 경우 : 배경 어두운 단색, 카메라와 거리 10~20cm, 피사체가 선명히 보일정도의 조명<br>

### 8.2 결과 영상 및 사진
1. 미션이 Metal(금속)이고, 금속 투입 시 'ok'<br>
① 영상<br>

https://github.com/user-attachments/assets/65aedcbc-a45b-439b-97fc-3b2de28f83ff


② 사진<br>
<img src="https://github.com/user-attachments/assets/887c2b94-313c-4c3b-87cc-309ae7a46df9" width="700" /><br>
<br>
<br>

### 2. 미션이 Metal(금속)이고, 플라스틱 투입 시 'NG'

① 영상<br>

https://github.com/user-attachments/assets/0c7b556a-b2a1-4138-b6d1-36f9aaa43762




② 사진<br>
<img src="https://github.com/user-attachments/assets/3ce1e089-b104-49eb-8562-9aacbcbe1eb7" width="700" /><br>

<br>
<br>

3. 모바일에서 확인한 영상 (http://192.168.0.14:1880/ui)


https://github.com/user-attachments/assets/297fcd19-6825-4331-8b81-40ffd942d164


### 8.3 요약

* 센서-통신-대시보드-DB까지 **엔드투엔드 파이프라인이 완결**됨
* **게임 이벤**로 재구성하여 분리수거 참여 경험을 강화함

---

## 9. 문제 해결(트러블슈팅)

### 0) Mosquitto(MQTT) 설치가 안 되거나 서비스가 실행되지 않음

* **증상**

  * `mosquitto: command not found`
  * `Failed to start mosquitto.service`
  * Node-RED에서 MQTT 연결 상태가 계속 disconnected
* **원인**

  * 패키지 미설치/저장소 갱신 안 됨
  * 서비스가 비활성화/중지 상태
  * 설정 파일 오류로 브로커가 부팅에 실패
* **해결**

  * 설치/업데이트:

    * `sudo apt update`
    * `sudo apt install -y mosquitto mosquitto-clients`
  * 서비스 상태 확인 및 실행:

    * `sudo systemctl status mosquitto`
    * `sudo systemctl start mosquitto`
    * `sudo systemctl enable mosquitto`
  * 브로커 동작 테스트(로컬 pub/sub):

    * 터미널1: `mosquitto_sub -t "test/topic"`
    * 터미널2: `mosquitto_pub -t "test/topic" -m "hello"`
* **재발 방지**

  * [ 설치 → 서비스 enable → pub/sub 테스트 → Node-RED 연결 ] 순서로 체크리스트화

### 0-1) MQTT는 설치됐는데 Node-RED/Python이 접속을 못 함 (Connection Refused)

* **증상**

  * `Connection refused`, `Not authorized`, `Socket error`
  * Node-RED MQTT 노드가 빨간색(연결 실패)
* **원인**

  * 브로커 주소/포트 오입력(기본 1883)
  * 브로커가 다른 IP에 떠 있는데 `localhost`로 잘못 연결
  * 방화벽/네트워크 문제, 혹은 인증 설정(사용자/비번) 불일치
* **해결**

  * 브로커 실행 여부 먼저 확인: `sudo systemctl status mosquitto`
  * 접속 정보 점검:

    * 같은 Pi 안에서면 `host=localhost`, `port=1883`
    * 다른 장치에서면 `host=<raspberrypi_ip>`, `port=1883`
  * 토픽 수신으로 네트워크 확인:

    * Pi에서 `mosquitto_sub -h <broker_ip> -t "projectB/#" -v`
* **재발 방지**

  * 브로커 IP를 고정(또는 hostname 사용)하고, Node-RED의 broker 설정을 프로젝트 문서에 명시

### 0-2) 토픽은 날아오는데 데이터가 섞이거나 중복 수신됨

* **증상**

  * 같은 이벤트가 여러 번 처리되거나, 다른 센서 값이 같은 흐름으로 들어옴
* **원인**

  * 토픽 네이밍이 모호하거나 와일드카드(`projectB/#`) 수신 뒤 분기 처리가 없음
  * retained 메시지/중복 publish로 인해 “이전 값”이 다시 들어옴
* **해결**

  * 토픽을 역할별로 명확히 분리 유지:

    * `projectB/loadcell`, `projectB/buttons`, `projectB/camera`
  * Node-RED에서 토픽 기준 스위치(switch) 노드로 분기
  * 필요 시 retained 옵션 사용 여부 점검(테스트 때는 retained 끄는 편이 안전)
* **재발 방지**

  * 토픽 설계 규칙을 보고서에 고정하고, Node-RED Flow에서 토픽별 처리 경로를 분리
### 1) `ModuleNotFoundError: No module named 'hx711'`

* **원인:** 시스템 파이썬과 venv 파이썬 환경이 달라 라이브러리가 다른 곳에 설치됨
* **해결:** 프로젝트에서 사용하는 파이썬(venv)을 고정하고 그 환경에 hx711 설치

  * 예: `~/venv_projectb/bin/python -m pip install hx711`
* **재발 방지:** 실행도 항상 `~/venv_projectb/bin/python script.py`로 통일

### 2) 영점 조절이 끝나지 않는 것처럼 보임 / 값이 불안정

* **원인:** HX711 초기 안정화 시간 필요, 배선/접지/노이즈 영향, 캘리브레이션 미완
* **해결:**

  * 초기화 직후 몇 회 값 버리고 median/average로 필터링
  * 센서 고정/배선 정리, 전원 안정화
  * 영점(Zero offset) 재측정 후 캘리브레이션 값 재설정
* **재발 방지:** 데모 전 `무게 0 상태 안정화 → 영점 확인` 절차 루틴화

### 3) `RuntimeWarning: This channel is already in use`

* **원인:** HX711 GPIO 채널이 중복 초기화되거나 이전 프로세스가 GPIO를 점유한 상태
* **해결:**

  * 실행 중인 파이썬 프로세스 종료 후 재시작
  * 필요 시 GPIO warnings off 또는 초기화 코드 정리
* **재발 방지:** 스크립트 중복 실행 방지(서비스/자동 실행 설정 시 특히 주의)

### 4) threshold 이벤트가 너무 자주/너무 늦게 트리거됨

* **원인:** 임계값이 환경에 맞지 않거나, 노이즈로 순간값이 튐
* **해결:**

  * threshold를 30g → 10g 등으로 조정(환경 맞춤 튜닝)
  * `연속 N회 이상 초과 시 이벤트` 같은 조건 추가
  * eventTriggered를 일정 시간 쿨다운 처리(중복 이벤트 방지)
* **재발 방지:** threshold 값과 필터링 규칙을 보고서에 `튜닝 파라미터`로 명시

### 5) Node-RED에서 데이터는 보이는데 DB 저장이 누락됨

* **원인:** SQL 쿼리/테이블명 불일치(`trash_events` 등), payload 필드 누락, 트리거 조건 미충족
* **해결:**

  * SQLite에 `.tables`, `.schema`로 테이블 존재 확인
  * Debug로 msg.payload 구조 확인 후 SQL 파라미터 매핑 수정
  * 이벤트 조건(임계값/팀선택 여부)을 먼저 만족시키도록 Flow 순서 점검
* **재발 방지:** DB 저장 직전 노드에 Debug(또는 status) 고정 배치

### 6) 구조도/위키에서 다이어그램(mermaid) 렌더링 오류

* **원인:** mermaid 문법 충돌(괄호/특수문자/라벨 처리)
* **해결:** 라벨을 따옴표로 감싸고, 노드 이름을 단순화하거나 diagrams.net/Eraser로 대체
* **재발 방지:** 아키텍처는 이미지(SVG), 흐름은 mermaid로 역할 분리

#### 예시 사진) 오류 로그/해결 전후 화면

* 라즈베리파이와 로드셀 및 SQlite 사용 중 문제 발생<br>
<img width="590" height="422" alt="11  문제발생" src="https://github.com/user-attachments/assets/1bb53b0b-a022-440c-b46f-aa854252c637" /><br>

* MQTT 도입으로 해결 <br>
<img width="602" height="743" alt="17  가짜 데이터로 잘 돌아가는지 확인함" src="https://github.com/user-attachments/assets/eedc6aad-c449-40b5-af07-5fb5226d4ca0" />



---
## 11. 주차별 진행 현황(Progress by Week)
| 주차  | 핵심 주제                     | 진행 내용(요약)                                                                                                                                            |
| --- | ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1주차 | 로드셀(HX711) 기초 세팅 & 계측 검증  | Raspberry Pi에서 HX711 배선 및 라이브러리 설치/동작 확인<br>무게값(raw) 읽기, 영점(Zero offset) 및 캘리브레이션 개념 정리<br> 쓰레기 투입 감지(임계값 아이디어 정의                                  |
| 2주차 | MQTT 기반 통신 구조 구성          | Mosquitto 브로커 설치 및 MQTT publish/subscribe 테스트<br>Python 센서 스크립트에서 무게값을 MQTT 토픽으로 전송하는 구조 확립<br>Node-RED에서 MQTT In 노드로 수신 후 Debug로 데이터 확인             |
| 3주차 | 버튼 팀 선택 + 점수 규칙(게임 로직) 설계 | RED/BLUE 버튼 입력을 MQTT로 송신하여 “현재 팀 상태(currentTeam)” 반영<br>임계값(threshold) 기반 이벤트 트리거(eventTriggered) 설계<br>무게 기반 점수(score) 계산 규칙 정리 및 Node-RED Flow로 통합 |
| 4주차 | SQLite DB 저장(로그) 기능 추가    | Node-RED에서 이벤트 발생 시 SQLite에 기록하는 흐름 구성<br>`trash_events`(또는 유사 테이블) 중심으로 기록 항목(팀/무게/점수/시간 등) 정의<br>DB 저장 결과를 Dashboard에 간단히 표시(누적 점수/최근 기록 등)        |
| 5주차 | 카메라 분류 연동 구상 및 테스트        | USB 카메라 입력 처리 및 분류 결과(class/confidence)를 MQTT로 전달하는 구조 시도<br>Node-RED에서 이미지 분류 결과를 게임 로직/DB 저장과 연결하는 방향 정리                                         |
| 6주차 | 통합 안정화 & 최종 동작 검증         | 카메라 센서 구동<br> Python 가상환경(venv) 정리, 실행 방식 표준화<br>센서→MQTT→Node-RED→DB/UI 전체 파이프라인 테스트 반복<br>임계값/영점/스코어 등 파라미터 조정으로 오작동 줄이고 데모 품질 개선                                 |



---

## 11. 결론(Conclusion)

### 11.1 성과

본 프로젝트는 라즈베리파이 기반 분리수거 장치에 대해 <strong>센서 입력(로드셀/버튼/카메라)</strong>을 **MQTT로 통합**하고, Node-RED에서 <strong>게임 룰(미션-정답-점수)</strong>을 처리하며, SQLite로 **이벤트를 기록**하고 Dashboard로 **실시간 시각화**하는 시스템을 구현하였다. 이를 통해 분리수거 과정을 단순 처리에서 **참여형 게임 경험**으로 전환하는 가능성을 확인하였다.

### 11.2 한계 및 개선 방향

* (한계) 조명/각도/배경에 따른 분류 성능 변화
* (개선) 데이터 수집 및 모델 고도화(전이학습), 분류 라벨 확대
* (확장) 초음파로 채움률 측정, 일일 리포트(자동 요약), 사용자/팀 랭킹 시스템 등

---

## 부록(Appendix)

### A. MQTT 토픽 정의

| 토픽                  | 내용                   |
| ------------------- | -------------------- |
| `projectB/loadcell` | 무게/이벤트 트리거/점수 관련 데이터 |
| `projectB/buttons`  | RED/BLUE 버튼 입력       |
| `projectB/camera`   | 라벨/확률 등 분류 결과        |

### B. 핵심

1. 로드셀로 <strong>투입 이벤트</strong>를 감지해 게임의 시작점을 자동화했다.
2. 버튼으로 팀을 선택하고, AI 분류 결과로 정답/오답 판정 및 점수화를 구현했다.
3. 모든 이벤트를 DB에 저장하고 대시보드로 실시간 시각화해 확장 가능한 구조로 완성했다.


