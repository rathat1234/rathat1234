# 안녕하세요, 나재우입니다. 👋

게임 엔진 프로그래머를 목표로 하고 있습니다.  
C++과 렌더링 파이프라인에 관심이 많습니다.

## 🛠 기술 스택

![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![Windows API](https://img.shields.io/badge/Windows_API-0078D6?style=flat&logo=windows&logoColor=white)
![SIMD](https://img.shields.io/badge/SIMD-SSE2%2FAVX2-green?style=flat)

## 🚀 대표 프로젝트

### [Software Rasterizer](https://github.com/rathat1234/SoftwareRenderer)
> GPU 없이 CPU만으로 3D 렌더링 파이프라인을 직접 구현

- MVP 행렬 변환, Z-buffer, 바리센트릭 래스터라이제이션
- 멀티스레드 16코어 타일 분할 + SIMD SSE2 최적화
- 멀티 머티리얼 시스템, PNG 텍스처 매핑, 람버트 조명
- Shadow Mapping, PBR Cook-Torrance BRDF 구현
- **SetPixel 대비 1,000배 이상 성능 향상** (0.3 → 300+ FPS)

### [Physics Demo](https://github.com/rathat1234/PhysicsDemo)
> GPU나 물리 엔진 없이 CPU만으로 2D 물리 시뮬레이션 직접 구현

- 원형 충돌 감지 (거리 기반) + 법선 벡터 충돌 반응
- 중력, 에너지 감쇠, 바닥 마찰력 구현
- 겹침 해소 알고리즘으로 안정적인 시뮬레이션

### [Pill-Detection-System](https://github.com/rathat1234/Pill-Detection-System)
> 데이터 셋을 만들어 GPU 를 이용하여 학습 및 객체 판별 직접 구현

- YOLO 를 이용하여 이미지 라벨링 및 데이터 학습
- OPENCV 를 사용하여 웹캠을 사용해서 객체 탐지 진행
- 이미지 그레이 스케일 후 YOLO 판정 후 판정 결과를 원본에 덮어씌움
