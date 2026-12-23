# PAK Native Plugin

PAK Native Plugin은 실제 기타를 연결해 플레이하는 리듬 게임을 위한 Unity 네이티브 오디오 플러그인입니다.

오디오 인터페이스로 들어온 기타 신호를 처리하고, 연주 시점과 음을 채보와 비교한 판정 이벤트를 Unity에 전달합니다. 연주 소리와 곡을 함께 출력하는 모니터링도 담당합니다.

## 주요 기능

- 오디오 장치와 ASIO 드라이버를 통한 기타 입력 및 출력
- 연주 시작 시점(onset)과 피치·코드를 이용한 채보 판정
- NAM 앰프 모델과 DSP를 적용한 기타 모니터링 및 곡 믹싱
- 기타 입력 이벤트를 이용한 클라이언트 조작
- 속도를 조절하는 연습과 올바른 입력을 기다리는 운지 연습

## 오디오 처리 흐름

```text
기타 → 오디오 인터페이스 → 오디오 드라이버 → 플러그인
                                              ├→ DSP·곡 믹싱 → 오디오 출력
                                              └→ 오디오 큐 → 판정 스레드
                                                               ↓
Unity ← 판정·기타 입력 이벤트 큐 ←─────────────────────────────┘
```

오디오 콜백은 입력 블록을 판정 스레드에 전달하면서 모니터링 출력을 처리합니다. 판정 스레드는 입력을 분석해 이벤트를 만들고, Unity는 이벤트를 폴링해 화면과 게임 상태에 반영합니다. 자세한 내용은 [오디오 처리 파이프라인](audio-pipeline.md)을 참고하세요.

## 개발 환경과 빌드

- Windows, CMake 3.20 이상, C++17 컴파일러 (NAM Core는 C++20 필요)
- vcpkg 의존성: RtAudio(ASIO 기능), ASIO SDK, aubio, mpg123, nlohmann-json
- Git 서브모듈: NeuralAmpModelerCore
- 기타 입력을 위한 오디오 인터페이스와 해당 드라이버

서브모듈을 받은 뒤 vcpkg 툴체인을 지정해 플러그인을 빌드합니다.

```powershell
git submodule update --init --recursive
cmake -S . -B build -DCMAKE_TOOLCHAIN_FILE="<vcpkg 경로>/scripts/buildsystems/vcpkg.cmake"
cmake --build build --config Release --target PAKNativePlugin
```

생성된 DLL을 Unity 프로젝트의 플러그인 경로에 배치하고 네이티브 함수를 연결합니다. 모델 경로, 장치 설정, 세션 시작 및 이벤트 폴링 방법은 [API 명세](NativePlugin%20API%20Specification.md)를 참고하세요.

## 문서

- [오디오 처리 파이프라인](audio-pipeline.md): 입력, 모니터링, 판정 구조와 설계 배경
- [Native Plugin API 명세](NativePlugin%20API%20Specification.md): 함수, 데이터 구조와 Unity 사용 예시
- [판정 안정성 실험 정리](JudgeStability/판정%20안정성%20실험%20정리.md): 판정 문제 분석과 실험 기록
