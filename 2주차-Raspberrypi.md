# 1️⃣ 개요: Raspberry Pi 디바이스와 IoT

## 🔸 1-1. 라즈베리파이(Raspberry Pi)란?
- 영국의 라즈베리파이 재단에서 교육용으로 발표한 오픈소스 하드웨어 플랫폼
    - ' 보드하나 = 컴퓨터' 
    - 팜 computer, single board computer
- 라즈베리(과일) + 파이썬(프로그래밍 언어_여기서는 pi) 
    - Python Interpreter
- 크기 작고, 성능 강력함
    - 주로 미니 pc 또는 임베디드 디바이스로 사용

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


### (2) 용어 설명2 : RTC
- Real Time Clock : 전원이 꺼져 있어도 시간이 유지됨 (라즈베리 5에 있다)

### (3) 핵심용어 Broadcom, Arm

## 🔸 1-3. 가격
- 1세대 모델 A와 1세대 모델 A+ 경우 3만원대, 그외의 모델은 4만원대
- 더 높은 버전은 약 8만원 가량

## 🔸 1-4. 성능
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
- 000 작성중

### (1) 라즈베리 간소 VS 최고 사양


## 🔸 1-5. 성능라즈베리 IoT 사용 예(도어벨 sns로 사용)
네이버 클라우드 IoT Core(CES2020)
- Naver Cloud Platform
    - [순서1] Raspberry Pi에 버튼을 연결해서 누르는 이벤트 발생시, 클라우드 IoT Core로 메세지 전달
    - [순서2] 버튼 이벤트 처리 규칙에 다라 클라우드 함수의 액션 실행
    - [순서3] SENS(Simple Easy Notification Service) API

등등등<br>

# 2️⃣ Raspberry Pi 4 B 실습을 위한 개발 환경 구축
