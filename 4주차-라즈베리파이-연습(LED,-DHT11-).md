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
> &nbsp;&nbsp;&nbsp;&nbsp; ◆ 4-1. 센서 연결 및 데이터 출력 <br>
> &nbsp;&nbsp;&nbsp;&nbsp; ◆ (추가/정규과정 외 개인 실습)4-2. (확장 실습)데이터 실시간 그래프 출력 <br>
> 5. 후기 및 느낀점

<br>
<br>

---

# 1️⃣ 4주차 이론 개요
이번 주차에서는 라즈베리파이 4B와 센서를 활용하여 실습을 진행하였다.


## 🔸 1-1. 전기 전자 이론
* **전류, 전압, 저항**: 옴의 법칙 ( V = IR )
* **직류(DC), 교류(AC)**: DC는 일정한 방향, AC는 주기적으로 방향이 바뀜
* **파워**: ( P = VI ), 전력 소모 계산에 중요
* **소자 기본**: 다이오드(한쪽 방향만 전류), 트랜지스터(증폭/스위치), 캐패시터(충·방전), 인덕터(자기장 저장)

| 개념     | 설명                                               | 대표 공식/특징   |
| ------ | ------------------------------------------------ | ---------- |
| 전압 (V) | 전류를 흐르게 하는 전기적 압력                                | V = IR     |
| 전류 (I) | 전자의 흐름                                           | 단위: A(암페어) |
| 저항 (R) | 전류 흐름에 대한 방해                                     | 옴(Ω)       |
| 전력 (P) | 단위 시간당 소비되는 에너지                                  | P = VI     |
| 소자     | 다이오드(한쪽 방향), 트랜지스터(증폭/스위치), 캐패시터(충·방전), 인덕터(자기장) | 회로 기본 구성   |


<br>

## 🔸 1-2. 인터페이스 규격
* **정의**: 장치 간 통신을 표준화한 규칙
* **종류**:

  * 직렬 인터페이스: UART, I²C, SPI (속도 다르고 배선 수 다름)
  * 병렬 인터페이스: 여러 비트를 동시에 전송 (빠르지만 배선 많음)
  * 고속 인터페이스: USB, HDMI, SATA, Ethernet → 대용량 데이터 전송
* **특징**: 호환성과 안정성을 위해 규격화되어 있음

| 구분            | 예시                        | 특징                 |
| ------------- | ------------------------- | ------------------ |
| 직렬 (Serial)   | UART, I²C, SPI            | 배선 적음, 속도 다름       |
| 병렬 (Parallel) | 옛날 IDE, 메모리 버스            | 여러 비트 동시 전송, 배선 많음 |
| 고속 규격         | USB, HDMI, SATA, Ethernet | 대용량 데이터 처리         |
| 목적            | 장치 간 데이터 전송 표준화           | 호환성 ↑, 안정성 ↑       |


<br>

## 🔸 1-3. PCLe
* **정의**: PC의 메인보드와 그래픽카드, SSD, 네트워크 카드 같은 장치를 연결하는 고속 직렬 버스 규격
* **특징**:

  * Lane 단위 (x1, x4, x8, x16)로 확장 가능 → Lane 수가 많을수록 대역폭 ↑
  * **대역폭**: 세대별로 속도 향상 (예: PCIe 3.0 x16 ≈ 16GB/s, PCIe 5.0은 그 4배 수준)
  * 낮은 지연시간, 핫 플러그 지원
* **활용**: GPU, NVMe SSD, 고성능 네트워크 카드 연결에 필수

| 항목 | 설명                                                            |
| -- | ------------------------------------------------------------- |
| 정의 | PC 내부 고속 직렬 인터페이스 (Peripheral Component Interconnect Express) |
| 구조 | Lane 단위 (x1, x4, x8, x16) → 병렬 확장 가능                          |
| 속도 | 세대별로 대역폭 증가 (PCIe 3.0 x16 ≈ 16 GB/s, PCIe 5.0은 64 GB/s 수준)    |
| 특징 | 낮은 지연시간, 핫 플러그 지원                                             |
| 활용 | GPU, NVMe SSD, 고성능 네트워크 카드 등                                  |
<br>
<br>

---

# 2️⃣ 실습 부품 정보
## 🔸 2-1. 준비물 
1. 라즈베리파이 4 B 베이직 키트 내 구성품
<img width="257" height="196" alt="image" src="https://github.com/user-attachments/assets/608d44d5-a608-4791-b337-3b6bd30fdbe4" /><br>
* 라즈베리파이 4B 본체
* 전원 (USB-C 어댑터)
* 점프선
    - 암수
    - 수수
    - 암암
* DHT11 (온습도 센서)
* 브레드 보드
* LED 센서
* 저항
* 랜선<br>

2. raspberry pi imager 최신버전
3. putty 설치
4. VNC Viewer 설치
5. 인터넷 (공유기 Wi-Fi or 스마트폰 핫스팟)
6. 노트북 (Windows/Mac/Linux)
<br>
<br>

# 3️⃣ 실습 1 : LED

## 🔸 3-1. LED 실습 1_GPIO 라이브러리 사용
### LED 기본 동작 원리

* LED는 **양극(긴 다리, +)** 과 **음극(짧은 다리, -)** 으로 이루어진 발광 다이오드이다.
* 라즈베리파이의 **GPIO 핀**은 출력 모드로 설정하면 전압을 인가하여 LED를 켜고, LOW 신호로 꺼줄 수 있다.
* LED에 바로 전류를 공급하면 손상되므로 반드시 **저항(330Ω~1kΩ)** 을 직렬로 연결해야 한다.

### 1) LED 실습 1: GPIO 라이브러리 사용

#### 회로 연결

* **GPIO12 (물리 32번)** → LED 긴 다리(양극, +)
* LED 짧은 다리(음극, -) → 저항 → GND (물리 6번 등)

<img src="https://github.com/user-attachments/assets/e4785588-3d97-4c29-886a-fd45a04a611d" width="300" alt="회로도"/>

<img src="https://github.com/user-attachments/assets/b8fbbc37-5ab3-444d-b196-670bf24a2967" width="300" alt="회로도"/>


#### 코드

```python
from gpiozero import LED

led = LED(12)
print("LED control: 1=ON, 0=OFF, q=quit")

while True:
    s = input("Enter 0 or 1 (q to quit): ").strip().lower()
    if s == 'q':
        break
    if s == '1':
        led.on();  print('GPIO12 ON → LED 켜짐')
    elif s == '0':
        led.off(); print('GPIO12 OFF → LED 꺼짐')
    else:
        print("0 또는 1만 입력하세요.")
```

<img width="800" alt="1-1 코드 실행 화면 (대기)" src="https://github.com/user-attachments/assets/b99be70f-6f40-4d67-8d3c-ddb86ba77094" />



#### 실행 및 결과

```bash
python led_example1.py
```

* `1` 입력 → LED 켜짐
* `0` 입력 → LED 꺼짐
* `q` 입력 → 프로그램 종료

https://github.com/user-attachments/assets/44e72640-d497-4336-90d0-03fc60569134



👉 첫 번째 실습을 통해 라즈베리파이 GPIO의 출력 제어 기본기를 익힌다.<br>

<br>

## 🔸 3-2. LED 실습 2_Pull-up 저항 예시
#### 원리

* 버튼은 눌렸을 때만 회로가 닫히므로, 눌리지 않은 상태에서는 입력이 “떠버리는(floating)” 현상이 생긴다.
* 이 문제를 해결하기 위해 **내부 Pull-up 저항**을 활성화하면, 버튼이 눌리지 않았을 때 HIGH(1), 눌렸을 때 GND와 연결되어 LOW(0)가 입력된다.

#### 회로 연결
<img width="300" alt="실습 2 도식" src="https://github.com/user-attachments/assets/003acc78-c0c3-4b97-9112-43c9e10f5b16" />

* **버튼 한쪽** → GPIO20 (물리 38번)
* **버튼 다른쪽** → GND
* LED 긴 다리 → GPIO11 (물리 23번)
* LED 짧은 다리 → 저항 → GND

#### 코드

```python
from gpiozero import LED, Button
from signal import pause

led = LED(11)
button = Button(20, pull_up=True)

def led_on():
    led.on(); print("버튼 눌림 → LED ON")

def led_off():
    led.off(); print("버튼 해제 → LED OFF")

button.when_pressed = led_on
button.when_released = led_off

pause()
```
<img width="800" alt="vnc에서 실습1-2 코드 작성 화면" src="https://github.com/user-attachments/assets/da620391-547b-412c-b43b-152f09372afe" />

#### 결과

* 버튼을 누르면 → LED 켜짐
* 버튼을 놓으면 → LED 꺼짐

![20250928_171632](https://github.com/user-attachments/assets/3760fc57-8b1f-4b71-b3fd-e74507515f5f)


👉 Pull-up 저항 개념과 버튼 입력 처리를 이해할 수 있다.<br>
<br>

## 🔸 3-3. LED 실습 3_Pull-down 저항 예시

### 수정완료

#### 원리

스위치가 열렸을 때 입력 핀이 '0'을 유지하도록 하여 플로팅 상태를 방지한다. 

* Pull-down 저항은 버튼이 눌리지 않았을 때 GPIO가 GND에 연결되어 LOW(0), 버튼을 누르면 HIGH(1)을 읽는다.
* 이 방식은 “기본값 = 0, 버튼 누를 때 = 1” 로 동작한다.

#### 회로 연결

<img src="https://github.com/user-attachments/assets/5f82cc13-1cec-4f81-a58c-285a741bffb9" width="300" alt="회로도"/>
<img src="https://github.com/user-attachments/assets/b174ccb9-1890-4547-8ae4-c239de633b87" width="300" alt="회로도"/>

* **버튼 한쪽** → GPIO2 (물리 3번)
* **버튼 다른쪽** → 3.3V
* LED 긴 다리 → GPIO11 (물리 23번)
* LED 짧은 다리 → 저항 → GND

#### 회로 연결
![스크린샷 2024-09-30 235336](https://github.com/user-attachments/assets/01e286aa-1230-4a83-944c-602ea6e2d223)

#### 코드 작성
```
from gpiozero import LED
from gpiozero import Button
from time import sleep

led = LED(21) # LED 핀 OUTPUT 지정: GPIO 21
switch = Button(20) # 스위치 핀 INPUT 지정: GPIO 20
pulldown = LED(16) # 풀다운 핀 OUTPUT 지정: GPIO 16

# 무한반복
while True: 
    pulldown.off() # 풀다운 '0' 유지
    sleep(0.5) # 0.5초 딜레이

    if switch.is_pressed: # 버튼을 누르지 않을 시 LED OFF
        led.off()
        print("switch: off")
      else: # 버튼을 누르고 있을 때 LED ON
        led.on()
        print("switch: on")
```
> pulldown.off() 명령으로 GPIO 16번 핀을 '0'으로 유지한다. 이때 스위치가 눌리지 않은 상태에서 입력 핀이 항상 낮은 전압(0)을 읽게 된다. 스위치를 누르면 핀이 높은 상태(1)로 전환되며, LED가 켜진다. 

#### 결과 확인

* 버튼 누름 → LED ON
* 버튼 놓음 → LED OFF



스위치를 누르고 있으면 on, 누르지 않으면 off 되는 것을 확인할 수 있다.<br>
![실습3](https://github.com/user-attachments/assets/9beb684d-5cfd-4e2d-9f6b-66ba99b665ef)

<br>

---

# 4️⃣ 실습 2: DHT 11
### 동작 원리

* DHT11은 디지털 온습도 센서로, 하나의 데이터 핀을 통해 온도(℃)와 습도(%) 값을 제공한다.
* 라즈베리파이에서는 Adafruit의 CircuitPython 라이브러리를 이용해 쉽게 데이터를 읽을 수 있다.


## 🔸 4-1. DHT 실습
### 1) 기본 데이터 읽기

#### 회로 연결



<img src="https://github.com/user-attachments/assets/e3cb16e1-2435-499e-aec0-cee1803fa134" width="300" alt="회로도"/>

<img src="https://github.com/user-attachments/assets/9adab523-e312-4923-9104-96eed5a6cd3d" width="300" alt="회로도"/>

* DHT11 VCC → 3.3V
* DHT11 GND → GND
* DHT11 DATA → GPIO4 (물리 7번)


#### 코드

```python
import time
import board
import adafruit_dht

dhtDevice = adafruit_dht.DHT11(board.D4)

while True:
    try:
        temp_c = dhtDevice.temperature
        hum = dhtDevice.humidity
        if temp_c is not None and hum is not None:
            print(f"Temp: {temp_c:.1f} C, Humidity: {hum}%")
        time.sleep(2)
    except RuntimeError as e:
        print("읽기 오류:", e)
        time.sleep(2)
```
<img width="800" alt="실습2 (5)" src="https://github.com/user-attachments/assets/c81f06c4-924e-4103-a437-427f7c71eb81" />


#### VNC 안에서 터미널 python 및 필요 파일 설치하기
<img width="500" alt="실습2 (1)" src="https://github.com/user-attachments/assets/c62aa5a8-8ded-4ea6-a7c5-d0ef6c2ed04e" />
<br>

<img width="500" alt="실습2 (2)" src="https://github.com/user-attachments/assets/98c6f62a-6e19-4e44-a98a-95948c7b69bb" />
<br>

<img width="500" alt="실습2 (3)" src="https://github.com/user-attachments/assets/6dfd21ba-6db5-42f6-9ea3-251baf7ec95b" />

#### 결과

* 터미널에 2초마다 온도와 습도 값 출력
<img width="558" height="413" alt="실습2 (6)" src="https://github.com/user-attachments/assets/83f29a46-02bb-47c0-9455-396d7ca447ef" />


<br>

## 🔸 4-2. 추가 실습 (시각화)
### 2) 실시간 그래프 출력 (확장 실습)
몇가지 파이썬 라이브러리를 사용해보면 재밌을 것 같아서 추가로 시각화를 실습해보았습니다! 4주차 정규 실습과정 외의 범위이니 참고해주세요!


#### 추가 설치

```bash
sudo apt install libopenblas0 libatlas-base-dev -y
pip install "numpy==1.26.4"
pip install matplotlib
```

#### 코드

```python
import time
import board
import adafruit_dht
import matplotlib.pyplot as plt

dhtDevice = adafruit_dht.DHT11(board.D4)
temps, hums, times = [], [], []

plt.ion()
fig, ax = plt.subplots(2, 1, figsize=(8, 6))
start_time = time.time()

while True:
    try:
        t = dhtDevice.temperature
        h = dhtDevice.humidity
        if t is not None and h is not None:
            now = time.time() - start_time
            temps.append(t); hums.append(h); times.append(now)

            ax[0].cla(); ax[0].plot(times, temps, 'r-'); ax[0].set_title("Temperature (C)")
            ax[1].cla(); ax[1].plot(times, hums, 'b-'); ax[1].set_title("Humidity (%)")
            plt.pause(0.1)

            print(f"Temp: {t:.1f} C, Humidity: {h}%")
    except RuntimeError:
        time.sleep(2)
    except KeyboardInterrupt:
        break

```


#### 결과

* 터미널에 온습도 값이 출력되고, 동시에 matplotlib 창에서 그래프가 실시간으로 업데이트 된다.
<img width="800" alt="실습2 시각화" src="https://github.com/user-attachments/assets/11b2f2dc-c86f-4118-a8c9-2e561d1c4262" />


## 🛠 문제 해결 모음

* `ModuleNotFoundError: No module named 'board'`
  → 가상환경 활성화 후 실행:

  ```bash
  source ~/dht-env/bin/activate
  ```
* `libopenblas.so.0 not found`
  → 시스템 라이브러리 설치 필요:

  ```bash
  sudo apt install libopenblas0 libatlas-base-dev -y
  pip install "numpy==1.26.4"
  ```

<br>
<br>

---
# 5️⃣ 후기 및 느낀점
* LED 제어를 통해 GPIO 출력과 입력(Pull-up/Pull-down)을 이해했다.
* DHT11 센서를 이용해 온습도 데이터를 읽고, 그래프로 시각화하여 데이터 처리 확장성을 경험했다.
* 실습 과정에서 발생할 수 있는 환경 설정 문제와 해결 방법을 기록해두면, 추후 재현과 팀 공유에 유용하다.

