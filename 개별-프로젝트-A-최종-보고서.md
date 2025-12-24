# 프로젝트 A(개별)

프로젝트명: **공부 자세 코치 (Smart Study Posture Coach)**<br>
<br>
하드웨어: **Raspberry Pi 4B + 초음파 센서(HC-SR04) + 푸시버튼 + 저항(전압 분배용) + 브레드보드**<br>
<br>
소프트웨어: **Python(RPi.GPIO) + Node-RED + Dashboard + OpenAI Chat API(HTTP request)**<br>
<br>
핵심 목표:<br>

* 초음파 센서 거리값을 읽어 **대시보드 게이지로 실시간 표시**
* 버튼으로 **공부 세션(ON/OFF) 토글**
* 세션 동안 쌓인 거리 로그를 기반으로 **ChatGPT 자세 코칭 메시지 출력**

> 프로젝트 A는 **2주차까지 진행**했고, **3주부터는 프로젝트B를 했다**(따라서 개선 아이디어만 정리)

---

## 최종 완성 결과물 미리보기

### 1) 버튼으로 세션 토글 + 정상 입력 확인

* **버튼 풀업 정상 작동 영상**

  * (영상) `15. 버튼 풀업 정상 작동.mp4`

https://github.com/user-attachments/assets/edd384e9-d061-4c8e-8858-5ed187c246ae



### 2) 모든 플로우 정상 동작 (통합 데모)

* **모든 플로우 정상 작동 영상**

  * (영상) `24. 모든 플로우 정상 작동 영상.mp4`

https://github.com/user-attachments/assets/baed9b6e-0685-4182-b4a9-aa40064b37ed




### 3) 대시보드 정상 출력(거리/상태/코칭)

* **대시보드 정상 출력 영상**

  * (영상) `31. 대시보드 정상 출력.mp4`


https://github.com/user-attachments/assets/e4ed2739-99ac-4d3f-8975-4bd602ace6c1



### 4) ChatGPT가 코칭해주는 결과 데모

* **ChatGPT 코칭 결과 데모 영상**

  * (영상) `버튼 동작으로 나오는 초음파 결과를 ChatGPT가 보고 조언해주기.mp4`


https://github.com/user-attachments/assets/c61ec452-767e-479e-8f0c-519d50ae229b



---

## 1) 주차별 진행 요약

> 이번 프로젝트는 **[센서 측정] → [Node-RED 연동] → [대시보드] → [세션 제어] → [로그] → [ChatGPT 코칭]** 순서로 단계적으로 확장했다.

---

### 1주차(10주차) — 초음파 측정 + Node-RED exec 연동 + 게이지 표시 + ChatGPT API 테스트

#### ✅ 진도

* 라즈베리파이 OS/Node-RED 환경 정리 및 실행 준비
* Python으로 초음파 센서 거리 측정 코드 테스트
* Node-RED에서 `exec`로 파이썬 실행 → 값 파싱 → **Gauge 표시**
* ChatGPT API 노드 구성 및 요청/응답 확인

#### 🔧 증빙 이미지(핵심만)

* OS 업그레이드
 
<img width="500" alt="1  os_ 업그레이드" src="https://github.com/user-attachments/assets/42611a06-01e4-4639-9cf5-43f5c773aa99" />


* Node-RED 부팅 시 자동 실행 설정 확인

<img width="500" alt="2  NodeRed부팅 시 자동 실행 설정  및 실행확인" src="https://github.com/user-attachments/assets/605e3dbd-adaa-437d-829f-d47792a0c89e" />


* Python 거리 측정 테스트 코드 / 실행 확인

<img width="500" alt="4  Python으로 간단 거리 측정 테스트 코드" src="https://github.com/user-attachments/assets/44f097a1-b907-47d2-b2c5-b03166fddfdb" />
<br>
<img width="500 alt="5  거리 테스트" src="https://github.com/user-attachments/assets/1dd263a3-ac1f-4afd-a71f-e7af231c86be" />


* Node-RED exec / inject / gauge 설정
<img width="500" alt="8  inject 노드 설정" src="https://github.com/user-attachments/assets/8b40f6d5-fdfb-44a5-9417-7500ba569167" />

<br>
<img width="500" alt="9  exec 노드 설정" src="https://github.com/user-attachments/assets/f4807080-e8a5-48d1-9b25-e76210a292fb" />

<br>
<img width="500" alt="9  exec 노드 설정" src="https://github.com/user-attachments/assets/4a4c6641-037c-4a28-b321-6232bc5f962e" />

<br>
<img width="500" alt="16  guage 노드 설정" src="https://github.com/user-attachments/assets/72410367-bc6b-4ca4-9e46-d9e6c336eb53" />

<br>
<img width="500" alt="18  대시보드 상에서 guage 동작 화면" src="https://github.com/user-attachments/assets/6ee0971f-9e9e-420b-8636-d3d8d0cc40a9" />


* ChatGPT 플로우 구성 및 HTTP request 설정
<img width="500" alt="20  chatgpt flow 노드 구성" src="https://github.com/user-attachments/assets/273556a7-89c7-4646-930d-8dc4c11a0d2d" />

<br>
<img width="500" alt="23  chatgpt api key" src="https://github.com/user-attachments/assets/b11eac78-a49c-47b3-bf39-291c0418d592" />

<br>
<img width="500" alt="25  http request 노드 설정" src="https://github.com/user-attachments/assets/1cdc645a-e421-4295-a955-cbe365148968" />

#### 🧩 디버깅(대표)

* 파이썬 코드 실행/출력 문제 발생 시 nano로 수정 후 재테스트
<br>
<img width="500" alt="11  정상 작동 확인" src="https://github.com/user-attachments/assets/d615d9ce-9ce3-4b5e-bfbb-0408440f4c53" />


---

### 2주차(11주차, 최종) — 버튼 세션 토글 + 로그 누적 + ChatGPT 코칭 출력(통합 완성)

#### ✅ 진도

* 초음파 센서 회로 안정화(전압 분배 포함)
* 버튼 입력(GPIO)로 **세션 ON/OFF 토글**
* 세션 ON일 때만 초음파 측정 동작하도록 `switch`로 제어
* 거리값을 `distanceLog`로 누적
* 세션 종료(END) 시에만 ChatGPT 요청 → **코칭 결과를 대시보드에 출력**
* 플로우 탭 분리 + link in/out 구조 정리(가독성 개선)

#### 🔧 증빙 이미지(핵심만)

* 초음파 회로(라즈베리파이 + 브레드보드)
<br>

![1  라즈베리파이와 브레드 보드로 초음파 연결 회로도](https://github.com/user-attachments/assets/dee51cf7-34ac-49cc-94fc-1f074559a95c)


* 버튼 설치/배선

![4  브레드 보드에 버튼 설치한 사진](https://github.com/user-attachments/assets/add8a282-f981-4ed9-8ad0-07c5229d0868)

<br>

![5  버튼에 파워 연결한 근접 사진](https://github.com/user-attachments/assets/b4254fae-8f01-4441-91ef-6d4a9d46f340)

<br>

![6  버튼에 파워 넣어주는 회로 다 연결한 사진](https://github.com/user-attachments/assets/0495ea4b-5404-4c69-993f-34fdb22e852f)



* rpi-gpio(in) 설정 및 디버깅 성공
<br>
<img width="500" alt="9  rpi-gpio in 노드 셋팅" src="https://github.com/user-attachments/assets/bb336240-5099-4f7d-9d13-f74c88837c32" />
<br>

<img width="500" alt="18  rpi-gpio in 디버깅 성공!" src="https://github.com/user-attachments/assets/f32c502f-3484-43f3-ba98-f121e5f98b66" />
<br>

* 세션 토글 로직(togglesession) + 세션 상태 표시
<br>
<img width="500" alt="19  function  toggleSession" src="https://github.com/user-attachments/assets/e209190e-954a-4cc5-aad9-6cbeec357617" />

<br>
<img width="500" alt="25  ON(공부 중)-OFF(대기)를 대시보드에 표시해 주는 구조" src="https://github.com/user-attachments/assets/923b0f74-bb89-474f-9dba-56efed2905c6" />


* 세션 ON일 때만 측정되도록 switch 적용
<br>
<img width="500" alt="21  switch 노드 추가" src="https://github.com/user-attachments/assets/f3fec9ad-9b70-43e7-a9bb-7557d111e4b7" />

<br>
<img width="500" alt="22  switch 노드 셋팅" src="https://github.com/user-attachments/assets/d0c0f58d-2a74-4a0e-8644-e2c91d70c85f" />


* 거리 로그 누적 + 세션 종료 시 ChatGPT로 연결
<br>
<img width="500" alt="31  탭 1에서 거리 로그를 function으로 쌓기" src="https://github.com/user-attachments/assets/79858bc6-21cc-44c5-9988-5ae0d42e2634" />
<br>

<img width="500" alt="24  ChatGPT 플로우를 Session_END 에 연결하는 플로우" src="https://github.com/user-attachments/assets/6f831bbf-4c90-407b-afbb-be1012405889" />
<br>

* ChatGPT 응답 파싱/요약(대시보드 가독성 개선)
<br>

<img width="500" alt="41  parseChatResponse function 코드 수정" src="https://github.com/user-attachments/assets/6464d541-0ec7-4524-867b-b078edb4c568" />
<br>

<img width="500" alt="43  chatgpt 조언 짧게 요약" src="https://github.com/user-attachments/assets/16add856-39ff-4c3e-8a17-df070be1dfdb" />
<br>

<img width="500" alt="45  지피티 조언" src="https://github.com/user-attachments/assets/f5a4ef06-0540-4011-91a8-04a776a7a36f" />


#### 🧩 디버깅(대표)

* GPIO 입력 문제 발생 → 터미널 테스트 / 점퍼 제거 / 회로 변경
 
<img width="500" alt="10  문제 발생- GPIO 노드 및 디버그 노드 작동안함" src="https://github.com/user-attachments/assets/7cbe53b1-d8ab-4cfa-82d2-1c2af6fbdb66" />
<br>

<img width="500" alt="11  터미널에서 GPIO 17 테스트 파일 만들기" src="https://github.com/user-attachments/assets/e07e726b-40c2-4e41-958a-558249ab69eb" />
<br>

<img width="500" alt="13  20e 와 j25 점퍼 제거 후 cmd에서 1나오는 것 확인" src="https://github.com/user-attachments/assets/1bc6e155-cfab-4838-a832-d49a925ae979" />

<br>

![14  버튼의 정상 작동을 위해 회로 변경](https://github.com/user-attachments/assets/be7ab6ec-9781-4088-a576-a27f1bcb0b96)


---

## 2) 최종 시스템 구조(요약)

* **센서(Python)**: 초음파 거리(cm) 측정
* **Node-RED**: 세션 토글 / 측정 실행(exec) / 로그 누적 / ChatGPT 호출 트리거
* **OpenAI Chat API**: distanceLog 요약 기반 코칭 문장 생성
* **Dashboard**: 거리 게이지 + 세션 상태 + 코칭 메시지 출력

---

## 3) 사용한 플로우(최종 캡처)

<br>

* 플로우1
  
<img width="500" alt="# 플로우1" src="https://github.com/user-attachments/assets/3447138d-a8f2-4f63-8fec-93acad4e6928" />


* 플로우2

<img width="500" alt="# 플로우2" src="https://github.com/user-attachments/assets/8465a3b2-baef-406d-a112-21afd06d820d" />

* 플로우3
<img width="500" alt="# 플로우3" src="https://github.com/user-attachments/assets/ca5e3e81-f8eb-498f-b32f-f01e5a0058da" />


