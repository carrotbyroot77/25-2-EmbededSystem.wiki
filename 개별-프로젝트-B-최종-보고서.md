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

* 미션은 웹 새로고침하면 Paper, Plastic, Metal 중에 하나로 랜덤하게 바뀝니다<br>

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

* 모바일에서 보이는 화면(영상)<br>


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

### 8.2 요약

* 센서-통신-대시보드-DB까지 **엔드투엔드 파이프라인이 완결**됨
* **게임 이벤**로 재구성하여 분리수거 참여 경험을 강화함

---

## 9. 문제 해결(트러블슈팅)

| 이슈         | 원인              | 해결                            |
| ---------- | --------------- | ----------------------------- |
| 이벤트 중복 트리거 | 무게가 유지될 때 반복 판정 | 상승 순간 1회 조건으로 제한              |
| 버튼이 반응 없음  | 배선/핀/풀업 설정 문제   | 테스트 코드로 0/1 확인 후 수정           |
| DB 저장 실패   | 경로/권한/노드 설정 문제  | DB 절대경로 고정, 노드 설정 점검          |
| 카메라 인식 실패  | 디바이스 점유/경로 불일치  | `/dev/video0` 확인 및 점유 프로세스 점검 |

#### 오류 로그/해결 전후 화면

* “보고서 점수” 목적이면 1장만 넣어도 충분히 설득력 있어

---

## 10. 결론(Conclusion)

### 10.1 성과

본 프로젝트는 라즈베리파이 기반 분리수거 장치에 대해 <strong>센서 입력(로드셀/버튼/카메라)</strong>을 **MQTT로 통합**하고, Node-RED에서 <strong>게임 룰(미션-정답-점수)</strong>을 처리하며, SQLite로 **이벤트를 기록**하고 Dashboard로 **실시간 시각화**하는 시스템을 구현하였다. 이를 통해 분리수거 과정을 단순 처리에서 **참여형 게임 경험**으로 전환하는 가능성을 확인하였다.

### 10.2 한계 및 개선 방향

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

1. 로드셀로 <strong>투입 이벤xm</strong>를 감지해 게임의 시작점을 자동화했다.
2. 버튼으로 팀을 선택하고, AI 분류 결과로 정답/오답 판정 및 점수화를 구현했다.
3. 모든 이벤트를 DB에 저장하고 대시보드로 실시간 시각화해 확장 가능한 구조로 완성했다.


