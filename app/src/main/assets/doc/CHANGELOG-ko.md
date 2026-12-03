******

### 릴리스 기록

******

# v1.0.6

###### 2026/12/03

* `개선` 플러그인 센터의 사용 설명을 시작하기, 스크립트에서 사용하기, 요구 사항의 세 부분으로 다시 작성함
* `개선` autojs6.com으로 연결되던 링크를 GitHub 주소로 변경함 (해당 도메인은 2027년 3월에 만료됨)

# v1.0.5

###### 2026/11/04

* `수정` AutoJs6가 일부 플러그인 변형을 활성화하지 못하는 문제
* `개선` Android 앱 정보 아이콘에 Icon Studio의 그림과 밝은 배경 및 어두운 배경을 사용하고 플러그인 센터의 투명 그림과 기존 런처 옵션을 유지

# v1.0.4

###### 2026/09/19

* `수정` 공유 빌드 플러그인 1.8.3을 통해 AGP 9.1의 SDK XML v4 파싱 경고 및 JVM 단위 테스트 조립 작업에서 APK 네이티브 라이브러리 정렬 검사가 잘못 실행되는 문제 해결
* `개선` compileSdk 와 targetSdk 를 37 (Android 17) 로 올리며, 플러그인 동작은 새 대상 버전의 영향을 받지 않음

# v1.0.3

###### 2026/09/13

* `수정` 플러그인 센터의 버전과 ABI 정보가 설치된 APK와 일치
* `수정` 인코딩된 이미지는 최대 64 MiB이며 파일 디스크립터와 파이프를 지원합니다
* `수정` 버전 날짜를 일관된 영어 형식으로 표시
* `개선` 다운로드 파일 생성 전에 릴리스 APK의 버전, 서명 및 전체 변형 구성을 검증
* `개선` 이미지는 최대 16777216픽셀, 원시 이미지 버퍼는 최대 64 MiB까지 지원
* `개선` 네이티브 ABI 패키징과 플러그인 메타데이터를 arm64-v8a, armeabi-v7a, x86, x86_64로 확장하고 범용 APK와 ABI별 APK를 일치시킴

# v1.0.2

###### 2026/09/12

* `수정` 16 KB 페이지 크기 기기에서 엔진 초기화 시 크래시(SIGSEGV)가 발생하던 문제 수정: 번들된 `libc++_shared.so`를 NDK r28.2 빌드로 교체하여 RELRO 세그먼트가 쓰기 가능한 데이터와 페이지를 공유하지 않도록 함 (arm64-v8a, armeabi-v7a)
* `수정` 큰 인식 모델을 로드할 때 `OutOfMemoryError`로 인해 빈 결과가 조용히 반환되던 문제 수정: 모델 자산을 앱 전용 저장소에 한 번만 복사하고 Java 힙으로 읽는 대신 ONNX Runtime이 메모리 매핑하도록 변경
* `수정` 일부 Gradle/AGP 조합에서 Kotlin 소스가 컴파일되지 않거나 `WakeActivity` 중복 정의로 빌드가 실패하는 문제
* `개선` OpenCV 4.8.0 네이티브 라이브러리를 NDK r28c (Clang 19.0.1) 재빌드 버전으로 동기화 (donor: AutoJs6-Plugin-OpenCV); 4개 ABI의 `libopencv_java4.so`는 16 KB `PT_LOAD` 정렬을 유지하며 provenance 매니페스트를 포함

# v1.0.1

###### 2026/09/11

* `개선` 64비트 네이티브 라이브러리의 16 KB 페이지 정렬을 빌드 시 검증, manifest 계약 검사 및 JSON 보고서 지원

# v1.0.0

###### 2026/09/01

* `기능` 플러그인 ID `paddle-ocr-pp-ocrv6-tiny`, `paddle-ocr-pp-ocrv6-small`, `paddle-ocr-pp-ocrv6-medium`, 엔진 `paddle-ocr`, 변형 `v6`의 Paddle OCR PP-OCRv6 플러그인 서비스를 추가
* `기능` 공유 OCR AIDL action `org.autojs.plugin.PADDLE_OCR`를 통한 호스트 검색 및 호출을 추가
* `기능` 인식 텍스트, 신뢰도, 줄 경계, 사각형 좌표, 검출/인식 시간을 반환하는 `recognizeText`와 `detect` 인터페이스를 추가
* `기능` Tiny, Small, Medium 모델 프로필을 추가하고 `small`을 Android 권장 기본값으로 설정
* `기능` 인코딩 이미지 입력과 원시 `ARGB_8888` 이미지 버퍼 입력 지원을 추가
* `기능` 공식 ONNX 다운로드와 `--source-dir`를 통한 로컬 Paddle 정적 모델 변환을 지원하는 PP-OCRv6 모델 자산 준비 스크립트를 추가
* `기능` 스페인어/프랑스어/러시아어/아랍어/일본어/한국어/영어/간체 중국어/홍콩 번체/대만 번체에 대한 플러그인 메타데이터와 사용 설명을 추가
* `기능` README와 CHANGELOG용 JSON 소스 파일 및 `.python/generate_markdown.py` 생성 흐름을 추가
* `기능` `arm64-v8a`, `armeabi-v7a` 및 `universal` APK를 위한 ABI 분할 APK 빌드를 추가
* `기능` Release APK 파일 이름에 버전, flavor, ABI 변형 및 release 아카이브 작업의 선택적 CRC32 다이제스트를 포함하도록 변경
* `수정` 일부 시스템에서 설치 후 플러그인 센터를 통해 플러그인을 활성화할 수 없는 문제
* `개선` README 레이아웃과 Gradle 플랫폼 버전 관리 방식을 통일
