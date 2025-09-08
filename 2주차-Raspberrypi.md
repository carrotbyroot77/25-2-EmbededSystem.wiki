# 개요

## 라즈베리파이(Raspberry Pi)란?
- 영국의 라즈베리파이 재단에서 교육용으로 발표한 오픈소스 하드웨어 플랫폼
- 라즈베리(과일) + 파이썬(프로그래밍 언어_여기서는 pi) 
- 크기 작고, 성능 강력함
    - 주로 미니 pc 또는 임베디드 디바이스로 사용

## 모델 비교
- Raspberry Pi 3 B+, **Raspberry Pi 4 B**, Raspberry Pi CM4)
- 주요사양: Soc(그래픽카드가 들어있음), CPU, GPU, RAM, eMMC,GPIO, Ethernet,Wifi, Bluethooth, USB 등.
- 실습용으로는 메모리 8G 인 라즈베리파이 4 B 모델로 충분
- 4(오디오잭있다), 
    - 5(PCIe- 고속 전송 가능_컴퓨터 시스템에서 널리 사용되는 표준 인터페이스)
    - 5는 음성지원 없다(그래서 오디오 카드 따로 설치필요)
    - 전기 5V 5A

### RP1
- 라즈베리파이 5부터 도입된 자체 설계 I/O 컨트롤러 칩

### 핵심용어 Broadcom, Arm

### RTC
- Real Time Clock : 전원이 꺼져 있어도 시간이 유지됨 (라즈베리 5에 있다)