# SNAP-STT

**SNAP-STT**는 **주식회사 스냅파이 (SnapAI Inc.)**가 개발한, 외장 GPU나 클라우드 API 없이 일반 CPU와 온디바이스 환경에서 오프라인으로 실시간 동작하는 **한국어 전용 경량 음성인식(STT) Native 엔진**입니다.

경량 모델(`Base ~61M` · `Pro ~137M`)임에도 대형 모델급의 한국어 인식 정확도를 갖추었으며, **비자기회귀(Non-Autoregressive) 추론**으로 CPU만으로 매우 빠르게 동작합니다.  
덕분에 서버·PC·노트북·스마트폰(Android ARM64)은 물론 라즈베리파이 같은 소형 기기까지 겨냥할 수 있어, 한국어 온디바이스 음성인식 기술의 큰 도약을 실현합니다.

[English](README.md) | [한국어](README_KO.md) | [실시간 데모](https://demo-stt.snap.ai.kr) | [공식 웹사이트 (`snap.ai.kr`)](https://snap.ai.kr) | [기술 백서](docs/SNAP_STT_White_Paper_KO.md)

---

## 📢 새 소식 (What's New)

* **[2026.12.15] [SNAP-STT 실시간 웹 데모 공개 (`demo-stt.snap.ai.kr`)](https://demo-stt.snap.ai.kr)** — 브라우저에서 실시간 마이크 스트리밍, WAV 파일 업로드, `Base`/`Pro` 모델 선택 및 ITN 서식·문체 즉시 전환을 직접 체험할 수 있는 공식 웹 데모 사이트를 오픈했습니다.
* **[2026.12] [SNAP-STT v2.2.0 한국어 기술 백서 발행](docs/SNAP_STT_White_Paper_KO.md)** ([English](docs/SNAP_STT_White_Paper.md)) — 2-Tier 라인업(`Base` · `Pro`) 정식 공개 및 7대 코퍼스·방송·유튜브·실소음·8 kHz 전화망·모바일 ARM64 실기기 종합 벤치마크 수록.

---

## 🔗 주요 문서 및 데모 링크

### 🚀 SNAP-STT v2.2.0 (한국어)
* **[SNAP-STT 한국어 기술 백서](docs/SNAP_STT_White_Paper_KO.md)** ([English](docs/SNAP_STT_White_Paper.md)): 역방향 단계 분해 설계, 6개 모델 정량 벤치마크, 실시간 스트리밍, 소음·8 kHz 전화망 강건성, 모바일 ARM64 실기기 검증, ITN 및 SDK 구조
* **[SNAP-STT 실시간 웹 데모 (`https://demo-stt.snap.ai.kr`)](https://demo-stt.snap.ai.kr)**: 브라우저에서 실시간 마이크 스트리밍, WAV 파일 업로드 및 `Base`/`Pro` 모델 선택 즉시 체험
* **[SNAP-STT Android 데모 앱 다운로드 (`snap-ai-stt-demo-v2.2.0.apk`)](https://download.snap.ai.kr/snap-ai-stt-demo-v2.2.0.apk)**: Android(`arm64-v8a`) 스마트폰에서 네트워크 없이 완전 오프라인 실시간 온디바이스 음성인식을 직접 체험할 수 있습니다.
* **[SNAP G2P (TTS 전처리 엔진)](https://github.com/snap-libs/snap_voice)**: SNAP-STT의 역방향 학습 타깃을 공급하는 선행 한국어 텍스트 정규화(TN) · 발음 변환(G2P) 엔진

---

## 📌 SNAP-STT 주요 특징

* **경량 모델로 대형 모델급 한국어 정확도 달성 (2-Tier 순수 CPU)**:
  - **Base (~61M, `.spak` 205.1 MiB / 모바일 경량 142.5 MiB)** · **Pro (~137M, `.spak` 297.6 MiB / 모바일 경량 225.6 MiB)** 2개 체급을 단일 C++20 런타임으로 제공합니다.
  - GPU 없이 일반 CPU에서 실시간 이상으로 동작하며, 7대 한국어 검증 코퍼스(9,900문장)에서 **`Pro 3.93%` / `Base 4.47%`** (Norm CER)로 1.55B급 대형 다국어 기준 모델(`Whisper large-v3 6.49%`, GPU `FP16` 기준)보다 낮은 오류율을 기록합니다 *(상세 지표는 [기술 백서 2장](docs/SNAP_STT_White_Paper_KO.md#2-정량적-벤치마크-및-결과-해석) 참조)*.
* **실전 음향 환경 통합 지원**:
  - 일상 구어, 원거리 다자간 회의, 한영 혼용 발화, 방송·영상, 실환경 배경소음 및 협대역 `8 kHz` 전화망(16 kHz 리샘플링 입력)을 단일 모델 패키지로 지원합니다.
* **다양한 한국어 역정규화(ITN) 및 표기 서식 제어**:
  - **숫자·화폐·단위·기호·외래어**: 만/억 복합형·회계 콤마형, 고유수사 보존/숫자화, 국제 기호/국문 단위, 한글/영문 외래어 표기 선택
  - **문장부호·문체·자기수정 정리**: 자동 문장부호, 구어 조사·동음이의어 교정, 3단계 출력 문체(발화 원형/구어체 표준/공식 문어체), 선택형 **자기수정·재발화 자동 정리**(`SNAP_ITN_OPT_CLEAN_DISFLUENCY`)
  - 모든 옵션은 **음향 재추론 없이 즉시 전환**됩니다.
* **실시간 스트리밍 모드 & 11종 전문 도메인 사전**:
  - **실시간 스트리밍 모드**: 발화 중 중간 자막(Partial)을 저지연으로 출력하며, 한국어 종결·연결어미 등 자동 확정(Commit) 로직으로 장시간 연속 발화에서도 지연이 누적되지 않습니다.
  - **11종 전문 도메인 사전 & 사용자 단어장**: 인명·국내/해외 지명·기업·웹·의료·식음료·IT·스포츠·문화·금융/법률 11종 도메인 사전을 파일 재로딩 없이 실시간 ON/OFF 할 수 있으며, 사용자 단어장 등록도 지원합니다.
* **화자 분리 · 등록 지원**:
  - 별도 화자 인식 모델 적재 없이 공유 음향 인코더 위에서 실시간 화자 분리(Diarization)와 화자 사전 등록(Enrollment)을 함께 제공합니다 *(모바일 경량 팩 제외)*.
* **온디바이스·임베디드 하드웨어 확장성**:
  - 외부 AI 런타임 없는 자체 경량 C++20 런타임으로 모바일 ARM64 실기기 9종(Android 5기종[최신 플래그십~4 GB 보급형~2017년 구형] · iOS/iPadOS 4기종, 경량·풀기능 4종 `.spak v3` 총 `PSS 189.1~377.8 MiB`, 비암호화 `mmap` 시 `Private Dirty 44.1~59.6 MiB`) 구동을 실증했으며, 정식 iOS SDK 패키징과 1~2 GB 이상 메모리를 갖춘 라즈베리파이(Pi 4/5)·리눅스 기반 임베디드 보드(Portenta X8 · UNO Q 등)를 포함한 로봇·키오스크·스마트 토이·소형 가전으로 적용 범위를 순차 확장할 예정입니다.

---

## 🧩 Native SDK (온프레미스 · 모바일 · 임베디드)

외부 네트워크 통신 없는 온프레미스 서버·PC·모바일 앱은 물론, 로봇·키오스크·스마트 토이·소형 전자기기 등 다양한 온디바이스·임베디드 영역까지 폭넓게 활용할 수 있는 독립 실행형 C/C++ Native SDK를 제공합니다 *(임베디드 Linux ARM64 · iOS 등 지원 플랫폼 순차 확대 예정)*.

* **오프라인 환경**: 외부 API·네트워크 통신 없는 완전 로컬·온디바이스 구동 *(정식 상용 SDK 기준)*
* **지원 플랫폼**: Windows x64 (`snap_stt.dll`) · Linux x64 (`libsnap_stt.so`) · **Android `arm64-v8a`** (`libsnap_stt.so 2.99 MiB` + `libsnap_stt_jni.so 0.22 MiB` / AAR `1.44 MiB`, 외부 AI 런타임 `0 B`) *(iOS/iPadOS `arm64` 코어 엔진 실기기 검증 완료 · 정식 iOS SDK 및 Linux ARM64 순차 지원)*
* **인터페이스**: 단일 표준 C 헤더(`snap_stt_api.h`) 기반 — **C, C++, Rust, C#, Python (`ctypes`), Go, Java (JNI)** 직접 연동 *(상세 C 헤더 및 SDK 개발자 매뉴얼은 파트너사 별도 제공)*
* **단일 패키지 체급 교체**: 코드 수정 없이 `.spak` 파일 교체만으로 `Base` ↔ `Pro` 전환, 단일 엔진에 다수 스트리밍 세션 연결 시 가중치 공유

---

## 📜 라이선스

* **상용 라이선스 (Commercial License)**: **SNAP-STT** 코어 엔진, 모델 가중치(`.spak`) 및 정식 Native SDK는 독점 상용 소프트웨어([Proprietary · All Rights Reserved](LICENSE))이며, 상용 서비스 적용·배포에는 별도의 상용 라이선스 계약이 필요합니다.
* **평가판 라이선스 (Trial / Evaluation SDK)**: 기술 검증(PoC) 및 비상업적 테스트 목적의 평가판 SDK(`trial_sdk`)는 추후 발표 예정입니다.
* **문서 및 서드파티**: 본 저장소의 기술 백서·문서는 출처 표기 시 열람·인용할 수 있으며, SDK에 포함된 서드파티 오픈소스 구성요소(ONNX Runtime, Silero VAD 등)는 각 원저작자의 라이선스(MIT 등)를 따릅니다.
* **데이터 출처**: AI-Hub · 국립국어원 모두의 말뭉치
* **개발사 및 문의**: **주식회사 스냅파이 (SnapAI Inc.)** · [https://snap.ai.kr](https://snap.ai.kr) · [contact@snap.ai.kr](mailto:contact@snap.ai.kr)
