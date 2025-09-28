# 목차
> 1. 4주차 이론 개요 <br>
> &nbsp;&nbsp;&nbsp;&nbsp; ◆ 1-1. 전기 전자 이론 <br>
> &nbsp;&nbsp;&nbsp;&nbsp; ◆ 1-2. 인터페이스 규격 <br>
> &nbsp;&nbsp;&nbsp;&nbsp; ◆ 1-3. PCLe <br>
> 2. 실습 부품 정보 <br>
> 3. 실습 1 : LED <br>
> &nbsp;&nbsp;&nbsp;&nbsp; ◆ 3-1. LED 실습 1_GPIO 라이브러리 사용 <br>
> &nbsp;&nbsp;&nbsp;&nbsp; ◆ 3-2. LED 실습 2_Pull-up 저항 예시 <br>
> &nbsp;&nbsp;&nbsp;&nbsp; ◆ 3-3. LED 실습 3_Pull-down 저항 예시 <br>
> 4. 실습 2: DHT 11 <br>
> 5. 후기 및 느낀점

<br>
<br>

---

# 1️⃣ 4주차 이론 개요
<img width="389" height="129" alt="image" src="https://github.com/user-attach> ments/assets/f76fafb1-8d33-4413-bf3e-d00b9af30570" />


## 🔸 1-1. 전기 전자 이론

<br>

## 🔸 1-2. 인터페이스 규격
- Raspberry Pi 3 B+, **Raspberry Pi 4 B**, Raspberry Pi CM4)
- 주요사양: Soc(**System on Chip** 그래픽카드가 들어있음), CPU, GPU, RAM, eMMC,GPIO, Ethernet,Wifi, Bluethooth, USB 등.
- 실습용으로는 메모리 8G 인 라즈베리파이 4 B 모델로 충분
- 4(오디오잭있다), 
    - 5(PCIe- 고속 전송 가능_컴퓨터 시스템에서 널리 사용되는 표준 인터페이스)
    - 5는 음성지원 없다(그래서 오디오 카드 따로 설치필요)
    - 전기 5V 5A

### (1) 용어 설명1 : RP1
- 라즈베리파이 5부터 도입된 자체 설계 I/O 컨트롤러 칩
<br>

### (2) 용어 설명2 : RTC
- Real Time Clock : 전원이 꺼져 있어도 시간이 유지됨 (라즈베리 5에 있다)
<br>

### (3) 용어 설명3 : IoT
- IoT : Internet of Things, 사물인터넷
- 사물(Things)에 센서와 네트워크 기능을 붙여 인터넷에 연결하고, 데이터를 주고받아 스스로 동작하거나 원격 제어할 수 있게 하는 기술<br>

- **IoT 기본 구조**<br>
```text
[센서/디바이스] ─▶ [네트워크(Wi-Fi/5G 등)] ─▶ [서버/클라우드] ─▶ [사용자 앱/웹]
      ↑                                                              │
      └────────────────────────── 데이터/제어 신호 ──────────────────┘
```
- **예시**<br>

    - **스마트홈**: 조명, 냉장고, 에어컨 원격 제어
    - **헬스케어**: 스마트워치, 혈압/혈당 모니터
    - **스마트시티**: 교통 신호, 대기 오염 센서
    - **산업**: 공장 장비 상태 모니터링<br>
<br>

### (4) 핵심용어 Broadcom, Arm
📌 **Broadcom (브로드컴)**<br>

* **정체**: 미국에 본사를 둔 **반도체 및 인프라 소프트웨어 기업**.
* **주요 사업 분야**

  1. **반도체 솔루션** – 네트워킹 칩셋, 무선 통신 칩, 스토리지 컨트롤러, 브로드밴드 관련 칩 등.
  2. **소프트웨어** – 기업용 인프라 소프트웨어 (CA Technologies, Symantec 기업 보안 부문 등을 인수).
* **특징**

  * 원래는 휴대폰 Wi-Fi, Bluetooth 칩으로 유명했으나, 지금은 네트워크 장비, 서버, 데이터센터용 칩 등 **인프라 중심**으로 확장.
  * 대형 기업을 계속 **인수합병(M\&A)** 하면서 규모를 키워왔음.
  * 최근에는 **VMware 인수(2023년)** 로 클라우드 및 데이터센터 소프트웨어 시장에도 본격 진출.

👉 요점: **Broadcom = 반도체 + 기업용 소프트웨어를 아우르는 글로벌 대기업**<br>
<br>

📌 **Arm (암)**<br>

* **정체**: 영국에 본사를 둔 **반도체 설계 전문 회사 (IP 라이선스 기업)**.
* **특징적인 비즈니스 모델**

  * 직접 칩을 생산하지 않고, **CPU 아키텍처 설계도(IP)** 를 만들어 다른 반도체 회사에 **라이선스**를 판매.
  * 즉, Arm은 `설계도면`을 만들고, 실제 생산은 **삼성, TSMC, 퀄컴, 애플** 같은 회사들이 함.
* **대표 기술** 

  * **ARM 아키텍처 (RISC 기반)** → 저전력, 효율적인 구조 덕분에 스마트폰, 태블릿, IoT 기기 등 모바일 기기에서 사실상 표준이 됨.
  * 최근에는 성능이 강화되면서 **데이터센터·AI 칩, PC용 CPU** 시장에도 진출 (예: Apple M1/M2/M3 칩도 Arm 기반).

👉  **Arm = 칩을 직접 만들진 않지만, 전 세계 모바일·IoT·AI 칩의`설계도를 독점적으로 제공`하는 회사**<br>
<br>

### ▪️ Broadcom vs Arm 비교

| 구분    | Broadcom                 | Arm                       |
| ----- | ------------------------ | ------------------------- |
| 본사    | 미국                       | 영국                        |
| 사업 모델 | 직접 반도체 생산 + 소프트웨어 판매     | 반도체 설계(IP) 라이선스           |
| 강점    | 네트워크/데이터센터 칩, 소프트웨어 M\&A | 저전력 CPU 아키텍처, 모바일 지배력     |
| 최근 이슈 | VMware 인수 (클라우드 시장 확대)   | 나스닥 상장(2023), AI·서버 시장 확대 |
<br>

## 🔸 1-3. PCLe

<br>
<br>

---

# 2️⃣ 실습 부품 정보
## 🔸 2-1. 준비물 
1. 라즈베리파이 4 B 베이직 키트
<img width="257" height="196" alt="image" src="https://github.com/user-attachments/assets/608d44d5-a608-4791-b337-3b6bd30fdbe4" /><br>
* 라즈베리파이 4B 본체
* microSD 카드 (16GB 이상 권장) + 카드리더
* 전원 (USB-C 어댑터)
* 핀선
* 캠(usb 타입)
* 랜선<br>

2. raspberry pi imager 최신버전
3. putty 설치
4. VNC Viewer 설치
5. 인터넷 (공유기 Wi-Fi or 스마트폰 핫스팟)
6. 노트북 (Windows/Mac/Linux)
<br>
<br>

# 3️⃣ 실습 1 : LED
<img width="389" height="129" alt="image" src="https://github.com/user-attach> ments/assets/f76fafb1-8d33-4413-bf3e-d00b9af30570" />

## 🔸 3-1. LED 실습 1_GPIO 라이브러리 사용
<br>
## 🔸 3-2. LED 실습 2_Pull-up 저항 예시
<br>
## 🔸 3-3. LED 실습 3_Pull-down 저항 예시
<br>

<br>

---

# 4️⃣ 실습 2: DHT 11
<img width="389" height="129" alt="image" src="https://github.com/user-attach> ments/assets/f76fafb1-8d33-4413-bf3e-d00b9af30570" />


## 🔸 1-1. 전기 전자 이론
<br>
<br>

---
# 5️⃣ 후기 및 느낀점

이번 실습에서는 모니터 없이 라즈베리파이 4B를 원격으로 접속하는 개발 환경을 구축하였다.  
특히 (1)IP 주소 확인과 (2) config.txt 수정 과정에서 시행착오가 있었고, (3)display 해상도 변경하는 과정을 통해 설정 파일 위치가 최신 os 버전이 과거의 버전과는 달라졌다는 점을 직접 확인할 수 있었다.  
환경 세팅이 어려웠어도 성공하고 나니, VNC Viewer를 통해 모니터 없이도 GUI 환경에 접속할 수 있다는 게 더 흥미롭고 재밌게 느껴졌다.
앞으로의 수업이 기대된다.