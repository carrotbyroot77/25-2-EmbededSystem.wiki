## 📚 목차

* [1) 개요](#1-개요)
* [2) 실습 환경](#2-실습-환경)
* [3) 사전 준비 및 설치](#3-사전-준비-및-설치)

  * [3-1. MariaDB 설치 및 초기 설정](#3-1-mariadb-설치-및-초기-설정)
  * [3-2. Node-RED / Dashboard / 기타 노드 설치](#3-2-node-red--dashboard--기타-노드-설치)
  * [3-3. USB 카메라 캡처 도구 설치(fswebcam)](#3-3-usb-카메라-캡처-도구-설치fswebcam)
* [4) 데이터베이스 구조](#4-데이터베이스-구조)

  * [4-1. raspi_user 계정과 권한](#4-1-raspi_user-계정과-권한)
  * [4-2. 센서 데이터 테이블 collect_data](#4-2-센서-데이터-테이블-collect_data)
  * [4-3. 카메라 캡처 테이블 cam_capture](#4-3-카메라-캡처-테이블-cam_capture)
* [5) 과제 A — DHT11 온습도 + MariaDB 연동](#5-과제-a--dht11-온습도--mariadb-연동)

  * [5-1. 목표](#5-1-목표)
  * [5-2. 사용 노드](#5-2-사용-노드)
  * [5-3. 플로우 개요](#5-3-플로우-개요)
  * [5-4. Function 노드 코드(INSERT)](#5-4-function-노드-코드insert)
  * [5-5. DB 확인](#5-5-db-확인)
  * [5-6. 결과 (성공 기준)](#5-6-결과-성공-기준)
* [6) 과제 B — 실시간 대시보드 시각화](#6-과제-b--실시간-대시보드-시각화)

  * [6-1. 목표](#6-1-목표)
  * [6-2. 사용 노드](#6-2-사용-노드)
  * [6-3. 게이지 / 차트 노드 설정](#6-3-게이지--차트-노드-설정)
  * [6-4. 대시보드 구성 결과](#6-4-대시보드-구성-결과)
* [7) 과제 C — USB 카메라 실시간 미리보기](#7-과제-c--usb-카메라-실시간-미리보기)

  * [7-1. 목표](#7-1-목표)
  * [7-2. 사용 노드](#7-2-사용-노드)
  * [7-3. 플로우 개요](#7-3-플로우-개요)
  * [7-4. 템플릿 노드 설정](#7-4-템플릿-노드-설정)
  * [7-5. 결과 (성공 기준)](#7-5-결과-성공-기준)
  * [7-6. image preview 관련 메모](#7-6-image-preview-관련-메모)
* [8) 전체 동작 흐름 요약](#8-전체-동작-흐름-요약)
* [9) 트러블슈팅 메모](#9-트러블슈팅-메모)
* [10) 후기 / 느낀 점 (7주차)](#10-후기--느낀-점-7주차)

## 1) 개요

라즈베리파이 4B에서

* DHT11 센서를 통해 온도/습도 데이터를 읽고,
* Node-RED를 이용해 해당 값을 MariaDB에 저장하고,
* Node-RED Dashboard에서 실시간으로 시각화(게이지/차트)하고,
* USB 카메라로 촬영한 장면을 Dashboard에서 실시간 미리보기로 띄우는
  IoT 모니터링 시스템을 구성했다.

이 실습은 “센서 → 처리 로직 → 데이터베이스 → 시각화”까지 한 번에 다루며, 이후 자동 경보/로그 시스템의 기반이 된다.

---

## 2) 실습 환경

* 하드웨어

  * Raspberry Pi 4 Model B
  * DHT11 온습도 센서 (GPIO 연결)
  * USB 웹캠 (lsusb 시 `Generic HD camera`로 인식)
* OS/소프트웨어

  * Raspberry Pi OS
  * Node-RED
  * node-red-dashboard
  * node-red-node-mysql (MariaDB 연동용)
  * node-red-contrib-dht-sensor (DHT11 읽기용)
  * node-red-contrib-usbcamera (USB 카메라 프레임 캡처용)
  * MariaDB 10.11.x (라즈베리파이에 설치)
* 접속 방식

  * VNC/RealVNC Viewer로 Pi에 원격 GUI 접속 후 Node-RED 편집
  * MariaDB는 라즈베리파이 터미널에서 CLI 접속
<br>
<br>

* DHT11 연결
<img src="https://github.com/user-attachments/assets/54e89408-ec55-442f-88e6-9b0ab64a0a1c" width="500">

```
VCC → 라즈베리파이 5V(핀2)
DATA → 라즈베리파이 GPIO4(핀7)
GND → 라즈베리파이 GND(핀6)
```
<img width="500" alt="GPIO" src="https://github.com/user-attachments/assets/603b2962-4cac-47e6-b219-b3c86fa4d40c" />


---

## 3) 사전 준비 및 설치

### 3-1. MariaDB 설치 및 초기 설정

```batch
sudo apt-get update
sudo apt-get install mariadb-server
sudo service mysql start
sudo service mysql status
```
<img width="500" alt="1  라즈베리파이 cmd에서 mariadb 설치" src="https://github.com/user-attachments/assets/ca905ded-ce72-47e3-96dc-e40548028418" />

<img width="500" alt="1  라즈베리파이 cmd에서 mysql 서비스 시작_q로 빠져나오기" src="https://github.com/user-attachments/assets/2e6b2853-60c4-4349-b569-7e2402d2e2b3" />

MariaDB CLI 접속:

```batch
sudo mariadb

//또는
sudo mysql -u root -p
```
<img width="500" alt="3  ﻿udo mysql –u root –p 입력해서 root 로 로그인_초기 비번 공란" src="https://github.com/user-attachments/assets/731300db-d559-4789-abb5-0ccec306e2ff" />
<br>
<br>


DB와 계정을 준비:

```sql
-- DB 생성
CREATE DATABASE raspi_dht11 CHARACTER SET utf8 COLLATE utf8_general_ci;

-- 사용자 계정 생성 (일반 사용자용)
CREATE USER 'raspi_user'@'%' IDENTIFIED BY '1q2w3e4r';

-- DB 사용 권한 부여
GRANT ALL PRIVILEGES ON raspi_dht11.* TO 'raspi_user'@'%';
FLUSH PRIVILEGES;
```
<img width="500" alt="5  권한 주기 및 적용 " src="https://github.com/user-attachments/assets/092a8762-2553-4c00-95f5-88ec8ac95e35" />
<br>
<br>

* 이제 일반 사용자로 로그인 가능:
<img width="500" alt="6  raspi_user 정상 작동화면" src="https://github.com/user-attachments/assets/06044e74-81e1-4775-911f-f0e617b34d9e" />

```batch
mysql -u raspi_user -p
(비밀번호: 1q2w3e4r)
```

* 준비 된 상태
<img width="500" alt="7  MariaDB rapi_dht11  이렇게 됨" src="https://github.com/user-attachments/assets/eb98f23b-e0d6-461d-b8ed-53144c88c340" />


### 3-2. Node-RED / Dashboard / 기타 노드 설치

Node-RED가 이미 Pi OS에 포함된 이미지일 수도 있지만, 기본적으로는:

```batch
node-red-start
```

로 실행 후 웹 브라우저에서 접속:

* 편집기(Flow 작성): `http://<라즈베리파이 IP>:1880/`
* Dashboard(시각화 화면): `http://<라즈베리파이 IP>:1880/ui`

Node-RED 편집기 오른쪽 상단 메뉴 → **팔레트 관리(Manage palette)** → 설치(Install) 탭에서 아래 노드들을 설치:

* `node-red-dashboard` : 게이지, 차트, 텍스트 등 UI 위젯
* `node-red-node-mysql` : MariaDB/MySQL에 INSERT / SELECT 하는 노드
* `node-red-contrib-dht-sensor` : DHT11 센서 읽기 노드 (`rpi-dht11` 노드로 나타남)
* `node-red-contrib-usbcamera` : USB 카메라 캡처 노드 (`usbcamera` 노드로 나타남)
* (필요 시) `node-red-node-base64` : 이미지 버퍼 → base64 문자열 변환

### 3-3. USB 카메라 캡처 도구 설치(fswebcam)

터미널에서 카메라 인식 확인:

```batch
lsusb
ls /dev/video*
```
<img width="500" alt="4  라즈베리파이가 USB 카메라를 잘 인식하는지 확인 (1) 디바이스 인식여부 및 (2) 비디오 장치 확인" src="https://github.com/user-attachments/assets/83e28eda-7274-49fe-b0b3-8c60eb912966" />


`/dev/video0` 등 장치가 보이면 정상.

사진 캡처용 CLI 도구:

```batch
sudo apt-get install fswebcam
mkdir -p /home/pi/capture
fswebcam -d /dev/video0 -r 640x480 --no-banner /home/pi/capture/test.jpg
```

<img width="500" alt="5  캡처 도구 설치 (fswebcam)" src="https://github.com/user-attachments/assets/6a762e8f-594b-49f5-a026-0671df76af2d" />


이건 Node-RED 외부에서 직접 찍는 백업 방식.
(실습 본편은 Node-RED `usbcamera` 노드로 캡처했기 때문에 fswebcam은 보조 용도.)

---

## 4) 데이터베이스 구조

### 4-1. raspi_user 계정과 권한

* 계정: `raspi_user`
* 비밀번호: `1q2w3e4r`
* DB명: `raspi_dht11`
* 권한: `GRANT ALL PRIVILEGES ON raspi_dht11.* TO 'raspi_user'@'%'`

root 계정과는 별도로, 실습/애플리케이션용 계정을 분리했다.
→ 보안/안정성 측면에서 root로 직접 쓰는 것보다 안전한 방식.

### 4-2. 센서 데이터 테이블 collect_data

센서 값 저장용 테이블:

```sql
USE raspi_dht11;

CREATE TABLE collect_data (
    sensor        VARCHAR(30)  NOT NULL,
    collect_time  DATETIME     NOT NULL,
    temp_c        FLOAT,
    temp_f        FLOAT,
    humidity      FLOAT
);
```
* 테이블 만들고 확인해보기
<img width="500" alt="8  테이블 만들고 확인하기" src="https://github.com/user-attachments/assets/db5aba60-2722-43be-a9ab-0cc7be59eb8d" />

예시 INSERT (Node-RED가 자동으로 수행하기 전 수동 테스트):

```sql
INSERT INTO collect_data
(sensor, collect_time, temp_c, temp_f, humidity)
VALUES
('DHT11', '2025-10-20 14:15:14', 27.4, 81.3, 52.0);

SELECT * FROM collect_data;
```

성공적으로 들어오면 예를 들어 이런 형태로 확인됨:

```text
+-----------+---------------------+--------+--------+----------+
| sensor    | collect_time        | temp_c | temp_f | humidity |
+-----------+---------------------+--------+--------+----------+
| rpi-dht11 | 2025-10-26 21:50:34 |   26.0 |   78.8 |     51.0 |
+-----------+---------------------+--------+--------+----------+
```

이 값은 실제 DHT11 센서에서 읽은 온도/습도 값을 Node-RED가 SQL INSERT 해서 쌓은 결과다.

* 리셋 상태는 이렇게
<img width="500" alt="9 DESCRIBE collect_data;" src="https://github.com/user-attachments/assets/0c947789-b126-4758-86d5-4eff899b939e" />
<img width="500" alt="10  센서에서 새 데이터 넣을 준비 완료 상태로 리셋" src="https://github.com/user-attachments/assets/913385a9-8273-4bc1-9063-61a186a0037d" />



### 4-3. 카메라 캡처 테이블 cam_capture (확장용)

확장 설계로, 캡처된 이미지의 메타데이터를 저장하기 위한 테이블을 설계했다.
(이미지는 Dashboard에서 실시간 표시하고, DB에는 촬영 시각과 파일 경로/노트만 적재 가능하게 준비.)

```sql
CREATE TABLE cam_capture (
    id            INT AUTO_INCREMENT PRIMARY KEY,
    capture_time  DATETIME     NOT NULL,
    filepath      VARCHAR(255) NOT NULL,
    note          VARCHAR(100)
);
```

이 구조를 쓰면:

* Node-RED에서 사진 캡처할 때 `/home/pi/capture/cam_YYYY-MM-DD_HH-mm-ss.jpg` 같은 파일을 만들고
* 그 경로 + 촬영 시간(`capture_time`)을 cam_capture에 INSERT 가능.

---

## 5) 과제 A — DHT11 온습도 + MariaDB 연동

### 5-1. 목표

* DHT11 센서에서 온도/습도 값을 주기적으로 읽는다.
* Node-RED Function 노드에서 INSERT용 SQL 쿼리를 만든다.
* MySQL(MariaDB) 노드로 raspi_dht11 DB에 데이터를 저장한다.

→ 즉 “라즈베리파이 = 센서 데이터 로거” 역할을 하게 만든다.

### 5-2. 사용 노드

* `inject` (타임스탬프 또는 주기적 트리거)
* `rpi-dht11` (DHT11 센서 읽기 노드)
* `function` (INSERT SQL 문자열 생성)
* `mysql` (node-red-node-mysql, raspi_user로 DB 접속)

* 노드 플로우 설계 전 추가 노드 설치
    * my sql
    * dht11 sensor
<img width="500" alt="11  node-red-node-mysql 설치" src="https://github.com/user-attachments/assets/c30961d3-46df-4374-b42b-1a9cea7592a3" />

<img width="500" alt="12  node-red-contrib-dht-sensor 설치" src="https://github.com/user-attachments/assets/369d0dc5-3396-47ca-91d4-dd469635b5d2" />


### 5-3. 플로우 개요
<img width="500" alt="12  (2) 노드 플로우" src="https://github.com/user-attachments/assets/9324a57d-0e72-4ca2-922b-1a2b52f4fe1b" />


흐름은 이런 구조였다:

```text
[inject] → [rpi-dht11] → [function: build INSERT] → [mysql DB node]
                                       ↓
                                     (debug)
```

* inject: 수동 버튼 클릭 또는 “3초마다” 반복 트리거
* rpi-dht11: GPIO에서 온도(섭씨), 습도 값을 읽어서 msg.payload, msg.humidity 등으로 전달
* function: SQL INSERT 쿼리와 values를 msg.topic / msg.payload 형태로 세팅
* mysql: raspi_user / raspi_dht11 DB로 INSERT 실행


1. inject 노드 설정 <br>
<img width="500" alt="13  timestamp 셋팅" src="https://github.com/user-attachments/assets/04cf7f90-9535-46b1-9e0d-bf2921d76316" />

1. DHT11 노드 설정 <br>
<img width="500" alt="14  DHT11 센서 노드 셋팅" src="https://github.com/user-attachments/assets/421c6c32-a7cd-41c6-83bf-5f3f233bc8bf" />

1. mysql 노드 설정(2) <br>
<img width="500" alt="15  DB 노드 세팅" src="https://github.com/user-attachments/assets/48f39726-f8a9-45af-89fb-7fd0ecc8436b" />

1. mysql 노드 설정(2) <br>
<img width="500" alt="16  DB 노드" src="https://github.com/user-attachments/assets/cdd589d1-793f-47b6-bbfc-206777b33adc" />

### 5-4. Function 노드 코드(INSERT)

<img width="500" alt="17  funtion 노드 설정" src="https://github.com/user-attachments/assets/52095c58-d983-40c8-84db-d7c9f1e0d0b7" />


아래는 우리가 실제로 사용했던 형태(개념적으로 정리):

```javascript
// 센서 이름
var sensor = msg.topic;  // inject나 DHT 노드에서 "DHT11", "rpi-dht11" 등으로 넣을 수 있음

// 로컬 시간 문자열 만들기 (YYYY-MM-DD HH:MM:SS)
var timezoneOffset = new Date().getTimezoneOffset() * 60000;
var localDate = new Date(Date.now() - timezoneOffset);
var timeStr = localDate.toISOString().slice(0, 19).replace('T', ' ');

// 측정값
var temp_c = msg.payload;          // DHT11 온도(섭씨)
var temp_f = temp_c * (9/5) + 32;  // 화씨 변환
var humid  = msg.humidity;         // 습도(%)

// MySQL 노드 규격에 맞게 payload / topic 구성
msg.payload = [sensor, timeStr, temp_c, temp_f, humid];

msg.topic =
  "INSERT INTO collect_data (`sensor`,`collect_time`,`temp_c`,`temp_f`,`humidity`) " +
  "VALUES (?,?,?,?,?)";

return msg;
```

이렇게 하면 MySQL 노드 쪽에서 `msg.topic`을 쿼리로, `msg.payload`를 VALUES 바인딩으로 사용해 INSERT를 수행한다.

### 5-5. DB 확인

라즈베리파이 터미널에서:

```batch
mysql -u raspi_user -p
USE raspi_dht11;
SELECT * FROM collect_data ORDER BY collect_time DESC;
```

아래 구조 처럼 값이 계속 쌓이면 성공.

```text
| rpi-dht11 | 2025-10-26 21:50:34 | 26.0 | 78.8 | 51 |
```

* 결과 사진
<img width="500" alt="20  cmd 창에서 확인한 DB 셋 결과" src="https://github.com/user-attachments/assets/a1d49b77-6d7a-4a0c-8ce5-de5a5dc83a18" />


* 반복 없이 한번만 실행하면 이렇게 나옴
<img width="588" height="222" alt="18  inject 한번 실행 후 cmd 확인" src="https://github.com/user-attachments/assets/5ae5e127-165f-4519-af47-96a801fb8bda" />



### 5-6. 결과 (성공 기준)

* Node-RED에서 inject 노드 버튼 한 번 누를 때마다 DB에 행이 새로 추가된다.
* collect_data 테이블에 해당 행이 즉시 보인다.
* 온도(℃)와 습도(%)가 실제 환경 변화에 따라 바뀌는 값으로 기록된다.

### 추가

* 최근 값부터 보이는 코드
<img width="500" alt="21  최근 값부터 위에 보이는 코드" src="https://github.com/user-attachments/assets/28ce3f28-7d11-4cff-83e4-93f417cc9746" />

* 테이블 비우는 코드
<img width="500" alt="22  테이블 비우는 코드" src="https://github.com/user-attachments/assets/73b2c758-397a-404c-ae37-c8e215407090" />

* 특정 칼럼만 보고 싶을 때 사용하는 코드

<img width="500" alt="23  특정 컬럼만 보고 싶을 때" src="https://github.com/user-attachments/assets/355cb324-6a9b-4619-a1c3-9399a3bfc8ae" />

---

## 6) 과제 B — 실시간 대시보드 시각화

* 플로우 사진
<img width="500" alt="24  시각화 플로우" src="https://github.com/user-attachments/assets/ee6e98c6-99f3-4ca7-a69c-b9d5733782ad" />


### 6-1. 목표

* 현재 온도/습도 수치를 게이지(계기판)로 표시
* 온도 변화를 시간축(line chart)으로 표시
* 텍스트로 현재 값 표시
* Dashboard(/ui)에서 바로 모니터링 가능하게 만들기

**지금 상태를 한눈에 보는 모니터링 화면**을 만든다.

### 6-2. 사용 노드

* `inject`
* `rpi-dht11`
* `function` (게이지/차트용으로 payload 정리)
* `ui_gauge` (습도 게이지, 온도 게이지)
* `ui_chart` (온도 변화 라인 차트)
* `ui_text` (현재 온도/습도 텍스트)

### 6-3. 게이지 / 차트 노드 설정

예시:

* `ui_gauge` (Humidity %)

  * Label: `Humidity (%)`
  * Range: 0 ~ 100
  * Value format: `{{value}} %`
  * Group: `now` 같은 대시보드 그룹

* `ui_gauge` (Temperature (°C))

  * Label: `Temperature (°C)`
  * Range: 0 ~ 50 (또는 15 ~ 35로 좁혀도 됨)
  * Value format: `{{value}} °C`

* `ui_chart` (온도 변화)

  * Type: Line chart
  * X-axis: time 기반 (최근 1시간 등)
  * Y-axis: 0 ~ 50 (또는 적절한 범위)
  * msg.topic = `"Temp (°C)"`, msg.payload = 현재 온도 숫자

우리는 DHT11 노드 출력에서 선을 여러 갈래로 뽑아서:

* 한 갈래는 게이지용 function → ui_gauge
* 한 갈래는 차트용 function → ui_chart
* 한 갈래는 DB INSERT function → mysql
  이렇게 병렬로 흘려줬다.

### 6-4. 대시보드 구성 결과

Dashboard(/ui)에 실제로 이런 형태로 나타났다:

<img width="500" alt="차트 대시보드 시각화" src="https://github.com/user-attachments/assets/a2d80c5e-8c69-4ee7-8be2-bf0686093402" />


* 습도 게이지 (예: 51%)
* 현재 온도 게이지 (예: 26°C)
* 라인 차트(온도 vs 시간)
* 텍스트 노드(`now temp / now humid` 식으로 현재값 표시)

이 페이지를 실시간 모니터링 페이지로 사용할 수 있다.
주기 주입(inject 노드 repeat을 3초/5초 등)으로 설정하면 자동으로 업데이트된다.

---

## 7) 과제 C — USB 카메라 실시간 미리보기
<img src="https://github.com/user-attachments/assets/7ea507a2-3be3-4f10-bc36-7b885d158f3b" width="500">



### 7-1. 목표

#### 피사체
* 영화 `드래곤 길들이기`의 드래곤 인형(가방에 다는 키링)
<img src="https://github.com/user-attachments/assets/fa65f729-7b42-4baa-86ea-a90e55c729d2" width="600">



* 라즈베리파이에 연결된 USB 카메라에서 프레임을 캡처한다.
* Node-RED Dashboard에 그 이미지를 즉시 표시한다. (웹 브라우저에서 바로 확인)
* 궁극적으로 “환경 상태를 시각적으로 확인 가능한 모니터링 화면”을 만든다.

### 7-2. 사용 노드

* inject (한 번 누를 때마다 새 프레임 요청)
<img width="500" alt="7  타임스탬프 노드" src="https://github.com/user-attachments/assets/2b34c83b-8eff-45f2-be9c-69eb7f6fb796" />
<br>
<br>


* usbcamera (node-red-contrib-usbcamera)
  * File Mode: **Buffer**
  * Resolution: 640x480
  * 출력: msg.payload = 이미지 버퍼(JPEG)
<img width="500" alt="8  usb 카메라 노드" src="https://github.com/user-attachments/assets/1cce329f-220a-42a4-a744-977aab530044" />
<br>
<br>


* base64 (이미지 버퍼 → base64 문자열)
<img width="500" alt="9  base64 노드" src="https://github.com/user-attachments/assets/7cc3d225-5433-4701-b180-efb9078d11d1" />
<br>
<br>


* template (일반 template; Mustache)
<img width="500" alt="10  템플릿 펑션 노드" src="https://github.com/user-attachments/assets/9331c9fa-284e-41e5-b9fb-c9da4bc9839c" />

  * base64 문자열을 `<img src="data:image/jpeg;base64,...">` 형태의 HTML로 감싸는 역할
<br>
<br>


* ui_template (Dashboard용 template)
  * 그 HTML을 실제 대시보드 화면에 렌더링
<img width="500" alt="11  템플릿 대시보드 노드" src="https://github.com/user-attachments/assets/9f104e70-211f-49b2-946b-8bef10f5500b" />
<br>
<br>

* (참고용) `image preview` 노드
  * 일부 버전에서는 버퍼/경로를 미리보여 주지만, 우리 환경에서는 버퍼 타입 차이로 미리보기가 안 떴음
  * 대신 Dashboard에서 정상 표시됨
<img width="500" alt="12 이미지 프리뷰 노드" src="https://github.com/user-attachments/assets/5faf11b0-1d4b-4f92-a6d7-e07f311213a7" />
<br>

### 7-3. 플로우 개요

<img width="500" alt="508807275-c1b3e3fd-e5e1-4100-a2ca-88082cf7cf8f" src="https://github.com/user-attachments/assets/7fa449c3-6482-45df-a6f6-337648252b91" />



최종 플로우(카메라 쪽)는 이런 식으로 구성했다:

```text
[inject] → [usbcamera(Buffer)] → [base64] → [template(주황)] → [ui_template(파랑)]
                                   ↘
                                   [image preview]   (미리보기 노드, 환경에 따라 표시 여부 다름)
```

* inject: 사진 촬영을 수동으로 트리거
* usbcamera: `/dev/video0`에서 프레임 캡처
* base64: 버퍼 → base64 문자열(`/9j/4AAQSkZJRg...`)
* template(주황): base64 문자열을 `<img>` 태그 HTML로 감싸서 msg.payload를 HTML 문자열로 만든다
* ui_template(파랑): msg.payload에 담긴 그 HTML을 Dashboard 그룹에 출력
* Dashboard(/ui)에서 즉시 새 이미지 확인 가능

### 7-4. 템플릿 노드 설정

**(1) 주황 template 노드 (일반 template, Mustache 템플릿)**
<img width="500" alt="10  템플릿 펑션 노드" src="https://github.com/user-attachments/assets/8e917675-b41a-40e4-b908-7856a71ea2d5" />


* Property: `msg.payload`
* Format: `Mustache template`
* Output as: `Plain text`
* Template 내용:

```html
<div style="text-align:center;">
    <img src="data:image/jpeg;base64,{{payload}}"
         style="max-width:100%; height:auto; border:1px solid #ccc;" />
</div>
```

설명:

* `{{payload}}` 위치에 base64 인코딩된 JPEG 바이트 문자열이 들어간다.
* 결과적으로 msg.payload는 `<div><img ...></div>` 형태의 HTML 문자열이 된다.

**(2) 파란 template 노드 (ui_template / dashboard 위젯)**

<img width="500" alt="11  템플릿 대시보드 노드" src="https://github.com/user-attachments/assets/ba0c7985-9b37-403e-b603-4d417aec305c" />


* Template type: `Widget in group`
* Group: 대시보드에서 보이는 그룹(예: `[image] Group1 → now`)
* Size: 예: 6 x 6
* Template 내용:

```html
<div ng-bind-html="msg.payload"></div>
```

설명:

* Dashboard는 Angular 기반이라 `ng-bind-html`로 msg.payload 안의 HTML을 실제로 렌더할 수 있다.
* 결과적으로 Dashboard(/ui)에서 실시간 카메라 이미지가 표시된다.

### 7-5. 결과 (성공 기준)

* 영화 `드래곤 길들이기`의 드래곤 피규어 인형이 보인다
<img width="800" alt="13  리시 사진" src="https://github.com/user-attachments/assets/6c87433c-da5d-4865-b7ee-87eacbeeb92c" />


### 7-6. image preview 관련 메모

* `image preview` 노드는 교수님 영상 화면에서는 실시간 썸네일처럼 보였지만,
* 내 환경에서는 `usbcamera`를 Buffer 모드로 쓰고 base64 변환까지 거치면서 타입이 바뀌었다.
* 해당 버전의 preview 노드는 앞선 노드가 보내는 형태(Buffer or data URL)를 자동으로 표시하지 못해 빈 상태로 남았다.

---

## 8) 전체 동작 흐름 요약

최종 시스템 흐름은 다음과 같다.

1. **센서 측정 (DHT11)**
   Node-RED의 `rpi-dht11` 노드가 온도/습도 데이터를 읽는다.

2. **DB 적재 (MariaDB)**
   Function 노드에서 SQL INSERT를 만들고
   MySQL 노드로 `raspi_dht11.collect_data` 테이블에 저장한다.

3. **실시간 시각화 (대시보드)**

   * ui_gauge / ui_text / ui_chart로 현재 값과 추이를 계속 보여줌
   * inject 노드로 주기적(예: 3초 간격) 트리깅 가능

4. **카메라 미리보기**

   * usbcamera 노드에서 프레임 캡처
   * base64 인코딩 후 HTML `<img>`로 감싼 뒤 ui_template으로 전달
   * Dashboard에 실시간 장면을 표시

전체적으로 라즈베리파이는
**(1) 데이터 수집, (2) 가공, (3) 저장, (4) 시각화**까지 모두 수행하는 미니 IoT 관제 시스템 역할을 하게 된다.

---

## 9) 트러블슈팅 메모

* **MariaDB 접근 오류**

  * 외부/Node-RED 클라이언트가 root로 접속하려고 하면 인증 방식 차이 에러가 날 수 있다.
    → root 대신 `raspi_user` 계정을 만들어 비번 주고, 그 계정으로 Node-RED MySQL 노드를 연결한다.
    → `GRANT ALL PRIVILEGES ON raspi_dht11.* TO 'raspi_user'@'%'; FLUSH PRIVILEGES;`
* **대시보드에서 탭이 안 보임 / “Tab is inactive in Dashboard”**

  * ui_gauge / ui_template 같은 위젯이 비활성화된 탭/그룹에 묶여 있으면 /ui에 안 뜬다.
    → Node-RED 오른쪽 Dashboard 탭에서 해당 Tab과 Group을 “Active/Visible”로 설정해야 한다.
* **차트 안 그려질 때**

  * ui_chart는 msg.payload가 순수 숫자여야 y값으로 그릴 수 있다.
  * msg.topic은 시리즈 이름(예: `"Temp (°C)"`)으로 넣어주면 범례에 표시된다.
* **카메라 이미지가 깨진 아이콘으로 뜰 때**

  * `<img src="data:image/jpeg;base64, ...">` 형태의 data URL이 아니거나
  * base64 대신 단순 파일 경로(`/home/pi/...jpg`)만 넣은 경우.
  * usbcamera 노드를 Buffer 모드로 바꾸고 base64 노드에서 인코딩한 문자열을 사용하면 해결된다.
* **image preview 노드가 빈 화면일 때**

  * 노드마다 기대하는 입력 형태가 다르다.
  * Buffer 모드/경로 모드 차이로 인해, Dashboard에서는 정상 표시되는데 preview에서는 비어 있을 수 있다.
  * 보고/시연용으로는 Dashboard 캡처 화면을 사용하면 충분하다.

---

## 10) 후기 / 느낀 점 (7주차)

* 실제 DB에 적재하고 그걸 즉시 UI까지 띄우는 흐름을 처음부터 끝까지 직접 구성했다.
* 특히 MariaDB 사용자 계정(`raspi_user`)을 따로 만들고 권한을 부여하는 과정에서 “운영 계정과 관리자 계정을 분리해야 한다”는 기본 보안 개념을 체감했다.
* Node-RED Dashboard를 통해 게이지/차트/텍스트/이미지까지 한 화면에 모아서, 라즈베리파이를 작은 관제 서버처럼 쓸 수 있다는 걸 확인했다.
* USB 카메라 이미지를 실시간으로 base64 인코딩 → `<img>` data URL → ui_template으로 렌더링하는 흐름을 직접 만들면서, “센서 데이터(수치)”와 “시각 정보(사진)”를 동시에 모니터링할 수 있는 수준까지 올라왔다.
* 전체적으로 이 실습은 단순한 하드웨어 튜토리얼이 아니라, **IoT 데이터 수집-저장-시각화 파이프라인의 미니버전**을 손으로 구현해 본 경험이었다.
  이후에는 특정 임계치(예: 온도 > 30°C)에서 자동으로 사진을 찍고 DB에 이벤트 로그를 남기는 경보 시스템까지 확장 가능할 것 같다.
