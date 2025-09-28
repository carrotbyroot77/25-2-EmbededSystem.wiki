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
> &nbsp;&nbsp;&nbsp;&nbsp; ◆ (추가)4-2. (확장 실습)데이터 실시간 그래프 출력 <br>
> 5. 후기 및 느낀점

<br>
<br>

---

# 1️⃣ 4주차 이론 개요
<img width="389" height="129" alt="image" src="https://github.com/user-attach> ments/assets/f76fafb1-8d33-4413-bf3e-d00b9af30570" />
이번 주차에서는 라즈베리파이 4B와 센서를 활용하여 실습을 진행하였다.


## 🔸 1-1. 전기 전자 이론

<br>

## 🔸 1-2. 인터페이스 규격

<br>

## 🔸 1-3. PCLe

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
<img width="1920" height="1030" alt="1-1 코드 실행 화면 (대기)" src="https://github.com/user-attachments/assets/c97b75ae-80e9-4666-86bc-a0835163fa6c" style="width:90%; height:90%;"/>

#### 실행 및 결과

```bash
python led_example1.py
```

* `1` 입력 → LED 켜짐
* `0` 입력 → LED 꺼짐
* `q` 입력 → 프로그램 종료

👉 첫 번째 실습을 통해 라즈베리파이 GPIO의 출력 제어 기본기를 익힌다.<br>

<br>

## 🔸 3-2. LED 실습 2_Pull-up 저항 예시
#### 원리

* 버튼은 눌렸을 때만 회로가 닫히므로, 눌리지 않은 상태에서는 입력이 “떠버리는(floating)” 현상이 생긴다.
* 이 문제를 해결하기 위해 **내부 Pull-up 저항**을 활성화하면, 버튼이 눌리지 않았을 때 HIGH(1), 눌렸을 때 GND와 연결되어 LOW(0)가 입력된다.

#### 회로 연결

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

#### 결과

* 버튼을 누르면 → LED 켜짐
* 버튼을 놓으면 → LED 꺼짐

👉 Pull-up 저항 개념과 버튼 입력 처리를 이해할 수 있다.<br>
<br>

## 🔸 3-3. LED 실습 3_Pull-down 저항 예시
#### 원리

* Pull-down 저항은 버튼이 눌리지 않았을 때 GPIO가 GND에 연결되어 LOW(0), 버튼을 누르면 HIGH(1)을 읽는다.
* 이 방식은 “기본값 = 0, 버튼 누를 때 = 1” 로 동작한다.

#### 회로 연결

* **버튼 한쪽** → GPIO2 (물리 3번)
* **버튼 다른쪽** → 3.3V
* LED 긴 다리 → GPIO11 (물리 23번)
* LED 짧은 다리 → 저항 → GND

#### 코드

```python
from gpiozero import LED, Button
from signal import pause

led = LED(11)
button = Button(2, pull_up=False)  # pull-down

def led_on():
    led.on(); print("버튼 눌림 → LED ON")

def led_off():
    led.off(); print("버튼 해제 → LED OFF")

button.when_pressed = led_on
button.when_released = led_off

pause()
```

#### 결과

* 버튼 누름 → LED ON
* 버튼 놓음 → LED OFF

👉 Pull-down 저항을 통해 입력을 안정적으로 처리하는 방법을 배운다.<br>

<br>

---

# 4️⃣ 실습 2: DHT 11
### 동작 원리

* DHT11은 디지털 온습도 센서로, 하나의 데이터 핀을 통해 온도(℃)와 습도(%) 값을 제공한다.
* 라즈베리파이에서는 Adafruit의 CircuitPython 라이브러리를 이용해 쉽게 데이터를 읽을 수 있다.


## 🔸 4-1. DHT 실습
### 1) 기본 데이터 읽기

#### 회로 연결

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

#### 결과

* 터미널에 2초마다 온도와 습도 값 출력

<br>

## 🔸 4-2. 추가 실습 (시각화) 
### 2) 실시간 그래프 출력 (확장 실습)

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

