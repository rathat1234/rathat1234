# 안녕하세요, 임베디드 소프트웨어 개발자 나재우입니다. 👋

C/C++ 기반 임베디드 소프트웨어 개발자를 목표로 하고 있습니다.
MCU 주변장치 제어, 장치 간 통신, 실시간 데이터 처리와 하드웨어·소프트웨어 통합에 관심이 많습니다.

새로운 부품의 데이터시트와 통신 규격을 분석하고, 실제 하드웨어에서 발생하는 문제를 디버깅해 동작 가능한 시스템으로 완성하는 과정을 좋아합니다.

## 🛠 기술 스택

![C](https://img.shields.io/badge/C-A8B9CC?style=flat&logo=c&logoColor=black)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![STM32](https://img.shields.io/badge/STM32-03234B?style=flat&logo=stmicroelectronics&logoColor=white)
![ARM Cortex-M](https://img.shields.io/badge/ARM_Cortex--M-0091BD?style=flat&logo=arm&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat&logo=cmake&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

- **Embedded:** STM32F4, STM32 HAL, Bare-metal Super Loop
- **Peripheral:** GPIO, EXTI, PWM, Timer, Input Capture
- **Communication & Data Acquisition:** UART, I2C, ADC, DMA
- **Tools:** STM32CubeIDE, STM32CubeMX, CMake, Git/GitHub, Serial Debugging
- **Additional Experience:** Windows API, Multi-threading, SIMD SSE2, OpenCV, YOLO

## 🚀 대표 프로젝트

### [Dual-STM32 회전체 상태 모니터링 시스템](https://github.com/wooseokkim1992-byte/firmware_project)

> 두 대의 STM32F411을 연동하여 회전체의 진동·소음 이상을 감지하고, 위험 시 원격으로 모터를 정지하는 분산 임베디드 시스템

- Control·Operate STM32를 분리한 2-Node 모니터링 구조
- MPU6050 진동 데이터 전처리와 RMS·Peak 기반 상태 판정
- ADC-DMA 기반 소음 수집과 통계적 이상 감지
- OLED·LCD·RGB LED를 이용한 원격 상태 시각화
- DANGER 및 원격 E-STOP 명령을 Relay 차단 동작과 연동

#### 담당 영역

- 수업에서 다루지 않은 HC-05 Bluetooth 모듈의 AT Command 제어와 장치 간 Pairing 구현
- 양쪽 STM32의 UART-DMA 통신 인터페이스와 상태 데이터 송수신 로직 구현
- C 구조체 padding으로 수신 데이터가 변형되는 문제를 고정 길이 Byte Frame과 직접 Parsing 방식으로 해결
- 관제 노드의 Kill Switch 입력을 Control 노드의 Relay 차단 명령으로 전달
- Bluetooth·RGB 모듈의 하드웨어 통합 및 장치 구현 지원

**기술:** C · STM32 HAL · UART · DMA · I2C · ADC · GPIO · EXTI · CMake

[상세 README](https://github.com/wooseokkim1992-byte/firmware_project#readme) · [발표 자료](https://docs.google.com/presentation/d/1Spu_YAhn0_uRUU4AssLU5sAD3X2Ham988HaG6hLbSTw/edit?usp=sharing)

---

### [Software Rasterizer](https://github.com/rathat1234/SoftwareRenderer)

> GPU 없이 CPU만으로 3D 렌더링 파이프라인을 직접 구현

- MVP 행렬 변환, Z-buffer, 바리센트릭 래스터라이제이션
- 16코어 타일 분할 기반 멀티스레딩과 SIMD SSE2 최적화
- 멀티 머티리얼 시스템, PNG 텍스처 매핑과 Lambert 조명
- Shadow Mapping과 PBR Cook-Torrance BRDF 구현
- **SetPixel 대비 1,000배 이상 성능 향상** (0.3 → 300+ FPS)

---

### [Physics Demo](https://github.com/rathat1234/PhysicsDemo)

> GPU나 물리 엔진 없이 CPU만으로 2D 물리 시뮬레이션 구현

- 거리 기반 원형 충돌 감지와 법선 벡터 충돌 반응
- 중력, 에너지 감쇠와 바닥 마찰력 구현
- 겹침 해소 알고리즘을 적용한 안정적인 시뮬레이션

---

### [Pill Detection System](https://github.com/rathat1234/Pill-Detection-System)

> 직접 제작한 데이터셋과 GPU 학습을 이용한 실시간 객체 판별 시스템

- 객체 이미지 수집과 데이터 라벨링
- YOLO 기반 모델 학습
- OpenCV를 이용한 실시간 웹캠 입력 처리
- 전처리된 영상의 객체 탐지 결과를 원본 프레임에 시각화
