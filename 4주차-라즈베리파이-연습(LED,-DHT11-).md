# 목차
> 1. 4주차 이론 개요 <br>
> &nbsp;&nbsp;&nbsp;&nbsp; • 1-1 전기 전자 이론 <br>
> &nbsp;&nbsp;&nbsp;&nbsp; • 1-2 인터페이스 규격 <br>
> &nbsp;&nbsp;&nbsp;&nbsp; • 1-3 PCLe <br>
> 2. 실습 부품 정보 <br>
> 3. 실습 1 : LED <br>
> &nbsp;&nbsp;&nbsp;&nbsp; • 3-1 LED 실습 1_GPIO 라이브러리 사용 <br>
> &nbsp;&nbsp;&nbsp;&nbsp; • 3-2 LED 실습 2_Pull-up 저항 예시 <br>
> &nbsp;&nbsp;&nbsp;&nbsp; • 3-3 LED 실습 3_Pull-down 저항 예시 <br>
> 4. 실습 2: DHT 11 <br>

# 1️⃣ 4주차 이론 개요
<img width="389" height="129" alt="image" src="https://github.com/user-attach> ments/assets/f76fafb1-8d33-4413-bf3e-d00b9af30570" />


## 🔸 1-1. 라즈베리파이(Raspberry Pi)란?
- 영국의 라즈베리파이 재단에서 교육용으로 발표한 오픈소스 하드웨어 플랫폼
    - ' 보드하나 = 컴퓨터' 
    - 팜 computer, single board computer
- 라즈베리(과일) + 파이썬(프로그래밍 언어_여기서는 pi) 
    - Python Interpreter
- 크기 작고, 성능 강력함
    - 주로 미니 pc 또는 임베디드 디바이스로 사용
<br>

## 🔸 1-2. 모델 비교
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

## 🔸 1-3. 라즈베리파이 가격
- 1세대 모델 A와 1세대 모델 A+ 경우 3만원대, 그외의 모델은 4만원대
- 더 높은 버전은 약 8만원 가량<br>
<br>

## 🔸 1-4. 라즈베리파이 성능
1세대에서는 싱글 코어<br>
- 초기 모델들은 브로드컴의 BCM2835 단일 침 시스템
(ARM1176JZF-S 700 MHz) 싱글코어프로세서 + 비디오코어 IV VGA 와 512 메가 바이트 RAM 이 포함 <br>

저장 장치:HDD 나 SSD를 내장하고 있지 않음 <br>
대신, SD카드(B+, 2 B+ 모델은 Micro SD Card 사용) <br>

edge 디바이스는 우리에게 가장 가까운 모델이라고 함<br>
edge computing(중요한 이슈)

모델별 Ram 변화(소프트웨어 배열 크기, Edge AI등에 고려)
- 256 MB(모델 A와 A+, 구형 모델 B)
- 512 MB(라즈베리파이 1 B 와 B+)

### (1) 라즈베리 간소 VS 최고 사양
| 구분       | 간소 버전 (Raspberry Pi Zero / Zero 2 W) | 최고 사양 (Raspberry Pi 5)            |
| -------- | ------------------------------------ | --------------------------------- |
| 💰 가격    | 10\~20달러                             | 60\~80달러                          |
| 📏 크기    | 매우 작음 (USB 메모리 수준)                   | 신용카드 크기                           |
| ⚡ CPU    | Cortex-A53 (1GHz 이하)                 | Cortex-A76 (2.4GHz)               |
| 🧠 RAM   | 512MB \~ 1GB                         | 최대 8GB                            |
| 🔌 인터페이스 | 제한적 (Micro USB, Mini HDMI 등)         | USB 3.0, PCIe, 기가비트 LAN, 듀얼 4K 지원 |
| 🎯 용도    | IoT, 센서 제어, 간단한 로봇, 교육용              | 데스크탑, 서버, AI/ML 실습, 고성능 프로젝트      |
| ✅ 장점     | 초저가, 저전력, 초소형                        | 고성능, 다용도, 최신 인터페이스                |
<br>

- 라즈베리파이 Zero 2 W (간소 버전)
    - <img width="321" height="157" alt="image" src="https://github.com/user-attachments/assets/ba0b9181-cf9a-4ef5-98a7-adaa37dd8e4f" />

- 라즈베리파이 5 (최고 사양)
    - <img width="262" height="192" alt="image" src="https://github.com/user-attachments/assets/2b065700-1d27-449a-8af2-1ca2a96a51f4" /><br>
<br>

## 🔸 1-5. 성능라즈베리 IoT 사용 예(도어벨 sns로 사용)
네이버 클라우드 IoT Core(CES2020)
- Naver Cloud Platform
    - [순서1] Raspberry Pi에 버튼을 연결해서 누르는 이벤트 발생시, 클라우드 IoT Core로 메세지 전달
    - [순서2] 버튼 이벤트 처리 규칙에 다라 클라우드 함수의 액션 실행
    - [순서3] SENS(Simple Easy Notification Service) API

등등등<br>
<br>

---

# 2️⃣ Raspberry Pi 4 B 실습을 위한 개발 환경 구축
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

## 🔸 2-2. 운영체제(OS) 설치
1. [[Raspberry Pi Imager](https://www.raspberrypi.com/software/)](https://www.raspberrypi.com/software/) 설치 (노트북에).
2. microSD 카드를 꽂고 Imager 실행.
3. **OS 선택**:

   * 일반적으로 👉 `Raspberry Pi OS (32-bit, with desktop)` 또는 `Lite (GUI 없음, 가벼움)`
   * `Raspberry Pi OS(64-bit) 권장` 도 괜찮음
4. **저장장치 선택**: microSD 카드 지정.
5. ⚙️ (고급 설정 버튼, `Ctrl+Shift+X`) → 여기서 중요한 설정!

   * **호스트네임**: 예) `raspberrypi`
   * **Enable SSH** 체크 (비밀번호 인증 or 공개키 인증)
   * **Wi-Fi 설정**: SSID(와이파이 이름), 패스워드, 지역(예: GB(영국)) 입력
   * **기본 계정/비밀번호** 설정 (보안 주의)
6. 저장 후 microSD 카드에 굽기 → 완료되면 라즈베리에 꽂기.
<br>
<img width="852" height="602" alt="1  라즈베리파이 이메저 쓰기 사진" src="https://github.com/user-attachments/assets/cf4f957a-062e-4c04-8409-09d0a2d9f9d4" />


## 🔸 2-3. 라즈베리파이 전원 연결 및 네트워크 접속

https://github.com/user-attachments/assets/8f73df9b-e65c-4392-b2eb-65c0c287a909

* 전원 연결→ 라즈베리파이가 부팅되면 자동으로 설정한 Wi-Fi(또는 핫스팟)에 연결됨.
    * 전원 점등 시, 위의 영상과 같이 (1)빨간색등과 초록등 같이 켜져 있다가 (2)초록등이 간헐적 점멸하고 (3)나중에는 빨간색 등만 불이 켜져 있어야 함
* 노트북도 같은 네트워크(동일 Wi-Fi/핫스팟)에 연결해야 함.
<br>

## 🔸 2-4. 라즈베리파이 IP 주소 확인 (저는 공유기에 랜선 연결해서 wifi 로 진행했습니다)
![1000011288](https://github.com/user-attachments/assets/e643a40f-8ff0-40a4-953d-91177a57d104)

1. 라즈베리파이에 직접 확인:
```bash
   hostname -I
````

→ `192.168.x.x` 형태 출력

2. 공유기 관리자 페이지 → 연결된 기기 목록에서 `raspberrypi` 확인
  → 'DHCP서버설정'에서 '검색된 IP주소 정보'를 보면 현재 네트워크에 연결된 장치 목록 확인 가능

![1000011289](https://github.com/user-attachments/assets/ad0e69d5-b46a-41c3-b533-bfd34e370efa)


3. 노트북에서 확인 (Windows PowerShell):

```powershell
   arp -a
```
아니면<br>
```cmd
ipconfig
```

<br>

## 🔸 2-5. SSH 원격 접속

1. **PuTTY 실행**

   * Host Name → `라즈베리파이 IP 주소` (예: `192.168.0.14`)
   * Port → `22`
   * Connection type → `SSH`

<img width="301" height="269" alt="2  putty 창 사진" src="https://github.com/user-attachments/assets/47da4d7e-8de6-4ad5-85ef-9be6688b8e8e" />


2. 첫 연결 시 보안 경고창 → **Accept** 선택
<img width="341" height="205" alt="뭐지" src="https://github.com/user-attachments/assets/df2f1bb5-fd16-463e-a1fa-e8a6bb2b93d4" />

3. 로그인

   * Username: `pi`
   * Password: OS 설치 시 설정한 값 (기본은 `raspberry`)
<br>
<img width="413" height="261" alt="로그인 된 화면" src="https://github.com/user-attachments/assets/445ad96d-dbfe-48f0-8e42-09d50db7d477" />


## 🔸 2-6. config.txt 수정 (VNC용 해상도 강제)


최신 OS에서는 설정 파일이 `/boot/config.txt` → `/boot/firmware/config.txt`로 변경됨.
<img width="413" height="261" alt="sudo nano" src="https://github.com/user-attachments/assets/6facebae-f25a-48dd-85af-3cb779ca5e2b" />

1. 파일 열기

   ```bash
   sudo nano /boot/firmware/config.txt
   ```

2. 맨 아래 `[all]` 밑에 추가

   ```txt
   [all]
   hdmi_force_hotplug=1
   hdmi_group=2
   hdmi_mode=82
   ```

   * `hdmi_force_hotplug=1` : 모니터 없어도 HDMI 출력 강제
   * `hdmi_group=2` : DMT (PC 모니터 모드)
   * `hdmi_mode=82` : 1920x1080 @ 60Hz

<img width="413" height="261" alt="display 직접 지정" src="https://github.com/user-attachments/assets/a64c031e-2e8b-4c5a-b892-ff093ebdb2a1" />

3. 저장: `Ctrl + O` → Enter → `Ctrl + X`

4. 재부팅

   ```bash
   sudo reboot
   ```
<img width="413" height="261" alt="저장하고 종료" src="https://github.com/user-attachments/assets/476ce7c4-9533-4c51-83e5-81dd6d33b9a9" />


<br>


## 🔸 2-7. VNC 활성화

재부팅 후 SSH 접속 →

```bash
sudo raspi-config
```

1. `3. Interface Options → P3 VNC → Enable`
2. 해상도는 이미 config.txt에서 지정했으므로 그대로 사용
3. 재부팅
<img width="413" height="261" alt="vnc 옵션" src="https://github.com/user-attachments/assets/23c2e585-d927-4db3-a75b-75f4c25e1a97" />
<img width="413" height="261" alt="선택1" src="https://github.com/user-attachments/assets/0cb66a60-bdfd-48cf-aa8b-477a370ec354" />
<img width="413" height="261" alt="선택2" src="https://github.com/user-attachments/assets/f44a354c-2ac7-4a91-838f-f53fb1949577" />
<img width="413" height="261" alt="적용됨" src="https://github.com/user-attachments/assets/82f16e71-b900-4fd1-b3f8-9bc0a3321dca" />

<br>

## 🔸 2-8. VNC Viewer 접속
<img width="309" height="242" alt="vnc viewer 다운로드 완료" src="https://github.com/user-attachments/assets/906ab2bf-802b-4473-9eda-0f43ac56af00" />
VNC 다운로드 이후에,

<br>

1. [VNC Viewer](https://www.realvnc.com/en/connect/download/viewer/) 실행
2. Address → 라즈베리파이 IP 주소 입력 (예: `192.168.0.14`)
<img width="255" height="175" alt="경고창" src="https://github.com/user-attachments/assets/e1d90d07-aedd-4725-8411-1be7f66f9d9f" />
- 무시해도 된다.

3. Username / Password 입력

   * Username: `pi`
   * Password: 설정한 비밀번호
<img width="251" height="188" alt="vnc 팝업 창 로그인" src="https://github.com/user-attachments/assets/e786455b-4b8d-4764-84cf-48d07e57f1a2" />


4. 접속 성공 → 라즈베리파이 데스크톱 화면 확인 가능 🎉
<img width="875" height="511" alt="vnc 활성 화면" src="https://github.com/user-attachments/assets/1c64c752-2b2d-453d-8c2a-6c0c81c04e4a" />
<br>

---
# 3️⃣ 후기 및 느낀점

이번 실습에서는 모니터 없이 라즈베리파이 4B를 원격으로 접속하는 개발 환경을 구축하였다.  
특히 (1)IP 주소 확인과 (2) config.txt 수정 과정에서 시행착오가 있었고, (3)display 해상도 변경하는 과정을 통해 설정 파일 위치가 최신 os 버전이 과거의 버전과는 달라졌다는 점을 직접 확인할 수 있었다.  
환경 세팅이 어려웠어도 성공하고 나니, VNC Viewer를 통해 모니터 없이도 GUI 환경에 접속할 수 있다는 게 더 흥미롭고 재밌게 느껴졌다.
앞으로의 수업이 기대된다.