# RA6E1 RC카 - 르네사스 보드 제어와 MCUboot 슬롯 교체

Renesas RA6E1 계열인 FPB-RA6E1 보드로 RC카를 제어하고, MCUboot 부트로더로 펌웨어 슬롯을 교체한 프로젝트입니다. SSAFY 임베디드 트랙 15기 1학기 관통 프로젝트에서 2인 팀으로 진행했으며, 출고 후 소프트웨어 업데이트로 기능이 바뀌는 SDV 개념을 RC카 규모로 구현하는 것이 주제였습니다. 팀의 최종 시연은 팀원이 구현한 Dual-Bank 방식 OTA로 진행해 이 저장소에는 포함하지 않았습니다.

## 담당 작업

1. 르네사스 보드 RC카 제어: 라즈베리파이의 파이썬 모터 제어를 RA6E1의 C 코드와 I2C 제어로 교체하고 무선 조종 체인을 연결
2. 부트로더 슬롯 교체: MCUboot 구성, 슬롯 크기 조정, 앱 점프 문제 해결, 디버거로 주입한 이미지의 교체 확인

## 기술 스택

- MCU: FPB-RA6E1, R7FA6E10F2CFP, Cortex-M33, 코드플래시 1MB
- 펌웨어: C, Renesas FSP 5.5.0, e2 studio, Non-TrustZone 기반 Flat 구성
- 부트로더: MCUboot, mbedTLS, ECDSA P-256 서명, Overwrite Only
- 모터 구동: PCA9685 Motor HAT, I2C 0x6f
- 무선 체인: PySide6, paho-mqtt, Mosquitto, Arduino 환경의 ESP32, SPI

## 작동 로직

### 1. RC카 제어

```mermaid
flowchart LR
    G["PC Qt GUI<br/>gateway/mainwindow.py"] -->|MQTT| B["Rpi5 MQTT 브로커<br/>Mosquitto 1883"]
    B -->|MQTT| E["ESP32<br/>gateway/esp32_gateway.ino"]
    E -->|SPI 1바이트| R["RA6E1 SPI 슬레이브<br/>app/src/hal_entry.c"]
    R -->|I2C| M["PCA9685 Motor HAT<br/>app/src/motorhat.c"]
```

- 조종 화면이 `RCCar/command` 토픽으로 `{"time":..,"cmd_string":"go","arg_string":100,"is_finish":1}` 형식의 JSON 명령을 발행합니다.
- ESP32가 명령을 SPI 1바이트로 변환해 전달하며, `start`와 `exit` 명령은 ESP32에서 폐기합니다.
- RA6E1은 10ms마다 SPI 수신 바이트를 확인하고, 마지막으로 받은 바이트에 해당하는 동작을 계속 실행합니다.

| 명령 | SPI 바이트 | RA6E1 동작 |
|:---:|:---:|:---|
| `go` | `w` | 전진하면서 좌우 조향을 흔드는 지그재그 |
| `back` | `x` | 후진 |
| `left` | `a` | 좌회전 |
| `right` | `d` | 우회전 |
| `mid` | `s` | 조향 중립 |
| `stop` | `f` | 정지 |

![조종 화면 버튼 조작에 따른 RC카 조향 시연](docs/images/demo_control.gif)

### 2. 부트로더 슬롯 교체

- 리셋 직후 부트로더가 먼저 실행됩니다. `bootloader/src/hal_entry.c`의 `hal_entry()`가 `mcuboot_quick_setup()`을 호출하고, 이 함수가 mbedTLS 초기화, `boot_go()`를 통한 이미지 서명 검증, `RM_MCUBOOT_PORT_BootApp()`을 통한 앱 점프를 차례로 수행합니다.
- `bootloader/configuration.xml` 기준 구성은 ECDSA P-256 서명, Overwrite Only 방식, Primary 슬롯 검증 사용, 부트로더 영역 64KB인 0x10000입니다. 슬롯 크기는 기본값 0x20000에서 480KB인 0x78000으로 변경했고, `bootloader/.bootloader_xml` 서명 명령의 `--slot-size 0x78000`과 맞췄습니다.
- `hal_entry()`에서 `mcuboot_quick_setup()` 호출이 빠져 있으면 부트로더가 앱으로 점프하지 못합니다. 해당 호출을 추가해 앱 점프 문제를 해결했습니다.
- 대기 슬롯에 유효한 이미지가 있으면 부트로더가 Primary 슬롯으로 덮어써 복사한 뒤 부팅합니다. 디버거로 대기 슬롯에 주입한 이미지로 v1.0 직진 동작에서 v1.5 지그재그 동작으로 교체되는 것을 확인했습니다.

| 영역 | 주소 | 크기 |
|------|------|------|
| Bootloader | 0x00000 ~ 0x10000 | 64KB |
| Primary Slot | 0x10000 ~ 0x88000 | 480KB |
| Secondary Slot | 0x88000 ~ 0x100000 | 480KB |

> 무선으로 새 이미지를 받는 단계는 앱이 실행 중인 코드플래시에서 같은 코드플래시에 직접 쓰는 도중 멈추는 문제로 중단했습니다.

## 폴더 역할

```
rccar-ota-mcuboot/
├── bootloader/   MCUboot 부트로더, Flash 0x00000 ~ 0x10000
│   ├── src/hal_entry.c       quick_setup 호출, 검증 후 앱 점프
│   ├── .bootloader_xml       이미지 서명 명령
│   ├── configuration.xml     FSP, MCUboot 구성
│   ├── ra_cfg, ra_gen        설정 헤더와 생성 코드
│   ├── script/fsp.ld         링커 스크립트
│   └── ra/                   Renesas FSP, MCUboot, mbedTLS 라이브러리
├── app/          부트로더가 실행하는 RC카 앱, Flash 0x10000 ~
│   ├── src/hal_entry.c       SPI 수신 후 동작 실행
│   ├── src/motorhat.c, .h    PCA9685 I2C 제어
│   └── configuration.xml, ra_cfg, ra_gen, script, ra
└── gateway/      무선 조종 체인
    ├── mainwindow.py         PySide6 조종 화면, MQTT 발행
    └── esp32_gateway.ino     MQTT 수신, SPI 변환
```

- `motorhat.c`와 `motorhat.h`의 PCA9685 레지스터 정의와 PWM 제어 API는 Adafruit Motor HAT 파이썬 라이브러리를 C로 옮긴 것이며, 헤더에 MIT 라이선스 표기를 두었습니다.
- 조종 화면의 화면 정의 파일인 `ui_form.py`는 포함하지 않았습니다.

## 하드웨어

- 구동: 뒷바퀴 DC 모터, 앞바퀴 서보 조향
- Motor HAT: I2C 0x6f, P400=SCL, P401=SDA
- 서보 채널 0: Left=300, Mid=380, Right=440
- DC 모터 핀: IN1=12, IN2=11, PWM=13

| ESP32 | Renesas | 역할 |
|-------|---------|------|
| GPIO5 | P402 | CS |
| GPIO18 | P102 | SCK |
| GPIO23 | P101 | MOSI |
| GPIO19 | P100 | MISO |
| GND | GND | 공통 GND |

## 실행

e2 studio 프로젝트 파일은 포함하지 않았습니다. 각 폴더의 `configuration.xml`로 FSP 프로젝트를 생성하고 `src`를 넣는 방식입니다.

1. 서명 키를 먼저 준비합니다. `root-ec-p256.pem` 파일은 `.gitignore`로 제외해 저장소에 포함하지 않았으므로, 부트로더 빌드 전에 직접 생성해 배치해야 합니다.
2. e2 studio에서 `bootloader/configuration.xml`로 `ra_mcuboot_rccar` 이름의 RA6E1 FSP 프로젝트를 만들고 `bootloader/src`를 넣어 빌드합니다. 빌드가 끝나면 `.sbd` 파일이 생성됩니다.
3. `app/configuration.xml`로 FSP 프로젝트를 만들고 `app/src`를 넣은 뒤, 2번에서 생성한 `.sbd` 파일을 연결해 빌드합니다. 결과물로 서명된 앱 이미지인 `.bin.signed` 파일이 생성됩니다.
4. 부트로더를 보드에 기록하고, 서명된 앱 이미지를 디버거로 0x10000 주소의 Primary 슬롯 또는 0x88000 주소의 Secondary 슬롯에 기록합니다.

조종 체인은 아래 순서로 실행합니다.

```bash
# 브로커: Rpi5 또는 PC, 포트 1883
sudo apt install mosquitto mosquitto-clients

# 조종 화면: PC
pip install PySide6 paho-mqtt pytz
python gateway/mainwindow.py

# ESP32: Arduino IDE, PubSubClient, ArduinoJson 필요
# esp32_gateway.ino 상단의 WiFi 정보를 수정한 뒤 업로드
```

`gateway/mainwindow.py`와 `gateway/esp32_gateway.ino`의 `YOUR_BROKER_IP`는 실제 브로커 IP로 바꿔야 합니다.
