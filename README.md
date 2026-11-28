# 나재우

C/C++로 임베디드 소프트웨어를 공부하고 있습니다. STM32로 센서 값을 읽고 보드끼리 데이터를 주고받는 펌웨어를 만들었습니다. 데이터시트를 읽고 보드에서 생긴 문제를 찾아 고치는 걸 좋아합니다.

교육과정 : 온디바이스 AI SW 개발 26.07.15 ~ 27.02.15

## 기술 스택

![C](https://img.shields.io/badge/C-A8B9CC?style=flat&logo=c&logoColor=black)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![STM32](https://img.shields.io/badge/STM32-03234B?style=flat&logo=stmicroelectronics&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)

- 펌웨어 · C/C++, STM32F4, STM32 HAL
- 주변장치와 통신 · GPIO, EXTI, 타이머, PWM, 입력 캡처, ADC, DMA, UART, I²C
- 개발 도구 · STM32CubeIDE, STM32CubeMX, CMake, Git
- 영상 처리 · Python, OpenCV, YOLO

## 대표 프로젝트

| 프로젝트 | 내용 | 기술 |
| --- | --- | --- |
| [Pill Detection System](https://github.com/rathat1234/Pill-Detection-System) | 웹캠으로 알약 종류를 구분하고 개수를 셉니다. 하루 복용량을 입력하면 며칠 분량이 남았는지 보여줍니다.<br>알약 이미지 라벨링과 모델 학습을 맡았고, 영상 전처리와 판별 코드를 작성했습니다. | Python, YOLO, OpenCV, PySide6 |
| [firmware_project](https://github.com/rathat1234/firmware_project) | STM32F411 두 대로 회전체의 진동과 소음을 감시하고 위험을 감지하면 모터를 멈춥니다.<br>HC-05 페어링과 UART-DMA 통신을 맡고 원격 정지 명령을 연결했습니다. 구조체 패딩 때문에 수신 데이터가 어긋나던 문제는 고정 길이 바이트 프레임으로 바꿔 해결했습니다. | C, STM32 HAL, UART, DMA, I²C, ADC |
| [IoTControl](https://github.com/rathat1234/IoTControl) | STM32와 Arduino에서 읽은 온습도 값을 Raspberry Pi 서버로 보냅니다. PC에서 측정값을 확인하고 STM32에 연결된 팬의 속도를 바꿀 수 있습니다.<br> 라즈베리파이 소켓 통신의 기본 구조를 잡고 Qt로 PC 앱 전반을 구현했습니다. | C/C++, Raspberry Pi, STM32, Arduino, Qt, TCP, Bluetooth |

## 실습 기록

- [dev-learning-log](https://github.com/rathat1234/dev-learning-log) — 리눅스 문자 디바이스 드라이버를 공부하며 정리한 노트와 C로 만든 원형 버퍼, 디바운싱 코드
- [led](https://github.com/rathat1234/led) — STM32 타이머로 LED를 제어하고 DHT11에서 읽은 온습도를 LCD에 표시하는 실습
- [C_basic](https://github.com/rathat1234/C_basic) — Windows에서 UART로 받은 명령을 처리하는 C 프로그램
- [SoftwareRenderer](https://github.com/rathat1234/SoftwareRenderer) — C++로 만든 CPU 렌더러. 화면을 타일로 나눠 여러 스레드에서 처리하고 픽셀 계산에는 SSE2를 썼습니다.
