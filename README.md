# SNAP-STT

**SNAP-STT** is a **Korean-dedicated, lightweight real-time speech recognition (STT) native engine** that runs offline on general-purpose CPUs and on-device hardware without discrete GPUs or cloud APIs.

Despite its compact scale (`Base ~61M` · `Pro ~137M`), it delivers large-model-class Korean recognition accuracy with **non-autoregressive inference** at high speed using CPU alone.  
This compact footprint extends beyond servers, PCs, laptops, and smartphones (Android ARM64) and is sized to target small embedded boards such as Raspberry Pi—marking a major leap forward for on-device Korean speech recognition.

[English](README.md) | [한국어](README_KO.md) | [Live Demo](https://demo-stt.snap.ai.kr) | [Official Website (`snap.ai.kr`)](https://snap.ai.kr) | [Technical White Paper](docs/SNAP_STT_White_Paper.md)

---

## 📢 What's New

* **[2026.12.15] [SNAP-STT Live Web Demo Launched (`demo-stt.snap.ai.kr`)](https://demo-stt.snap.ai.kr)** — Try live microphone streaming, WAV file upload, `Base` / `Pro` model selection, and instant ITN & style formatting controls directly in your browser.
* **[2026.12] [SNAP-STT v2.2.0 Technical White Paper Published](docs/SNAP_STT_White_Paper.md)** ([한국어](docs/SNAP_STT_White_Paper_KO.md)) — Official release of the 2-Tier lineup (`Base` & `Pro`) with full benchmarks across 7 Korean corpora, broadcast TV, YouTube, real-world noise, 8 kHz telephony, and mobile ARM64 hardware.

---

## 🔗 Key Documentation & Live Demos

### 🚀 SNAP-STT v2.2.0 (Korean)
* **[SNAP-STT Technical White Paper](docs/SNAP_STT_White_Paper.md)** ([한국어](docs/SNAP_STT_White_Paper_KO.md)): Reverse stepwise architecture, 6-model benchmarks, live streaming, noise / 8 kHz telephony robustness, mobile ARM64 on-device benchmarks, Korean ITN, and SDK design
* **[SNAP-STT Live Web Demo (`https://demo-stt.snap.ai.kr`)](https://demo-stt.snap.ai.kr)**: Interactive browser demo with live microphone streaming, WAV file upload, and `Base` / `Pro` model selection
* **[SNAP-STT Android Demo App Download (`snap-ai-stt-demo-v2.2.0.apk`)](https://download.snap.ai.kr/snap-ai-stt-demo-v2.2.0.apk)**: Try fully offline real-time on-device Korean speech recognition directly on an Android (`arm64-v8a`) smartphone without a network connection.
* **[SNAP G2P (TTS Frontend Engine)](https://github.com/snap-libs/snap_voice)**: Companion Korean Text Normalization (TN) & Grapheme-to-Phoneme (G2P) engine supplying SNAP-STT's reverse training targets

---

## 📌 SNAP-STT Key Features

* **Large-Model-Class Korean Accuracy in Compact Pure-CPU Tiers**:
  - Ships in two drop-in tiers—**Base (~61M, `.spak` 205.1 MiB / Mobile Lite 142.5 MiB)** and **Pro (~137M, `.spak` 297.6 MiB / Mobile Lite 225.6 MiB)**—on a unified C++20 native runtime.
  - Runs faster than real time on standard CPUs without GPUs, achieving **`3.93%` (Pro) / `4.47%` (Base)** Norm CER across 7 Korean validation corpora (9,900 utterances), recording lower error rates than the 1.55B-parameter multilingual baseline (`Whisper large-v3 6.49%`, GPU `FP16`) *(see [Section 2 of the White Paper](docs/SNAP_STT_White_Paper.md#2-quantitative-benchmark-and-interpretation) for full benchmarks)*.
* **All-Around Real-World Acoustic Coverage**:
  - Handles spontaneous dialogue, far-field multi-party meetings, Korean-English code-switching, broadcast/web video, ambient noise, and narrowband `8 kHz` telephony (16 kHz resampled input) in a single package.
* **Configurable Korean Inverse Text Normalization (ITN) & Self-Repair Cleanup**:
  - **Numbers, Currency, Units, Symbols & Loanwords**: Mixed Korean/accounting number formats, native counter preservation/digitization, symbol vs. Hangul units, and Hangul/English loanword preferences
  - **Punctuation, Output Style & Self-Repair Cleanup**: Auto punctuation, colloquial particle/homophone correction, 3 output styles (Verbatim / Colloquial / Formal), and optional **self-repair/disfluency cleanup** (`SNAP_ITN_OPT_CLEAN_DISFLUENCY`)
  - All formatting options switch **instantaneously without re-running acoustic inference**.
* **Live Streaming Mode & 11 Vertical Domain Lexicons**:
  - **Live Streaming Mode**: Streams low-latency interim captions (Partial) with automatic commit logic based on Korean sentence-final/connective endings and pauses, preventing latency buildup over long continuous sessions.
  - **11 Vertical Domain Lexicons & User Vocabulary**: Toggles 11 domain lexicons (persons, domestic/global locations, organizations, web, medical, food, IT, sports, culture, finance/law) ON/OFF at runtime without reloading files, alongside custom user vocabulary.
* **Speaker Diarization & Enrollment**:
  - Provides real-time speaker diarization and speaker enrollment directly on the shared acoustic encoder without loading a separate speaker model *(excluded in Mobile Lite packs)*.
* **On-Device & Embedded Hardware Reach**:
  - Real-hardware ARM64 execution is verified across 9 mobile devices—5 Android smartphones (flagships down to 4 GB budget and 2017 legacy hardware) and 4 iOS/iPadOS devices (`189.1–377.8 MiB` total `PSS` across all four Lite/Full `.spak v3` packs, or `44.1–59.6 MiB` `Private Dirty` under unencrypted `mmap`, via our standalone C++20 runtime with `0 B` external AI runtime)—paving the way for official iOS SDK packages and 1–2 GB+ RAM embedded Linux boards (Raspberry Pi 4/5, Arduino Portenta X8 / UNO Q, etc.) across robots, kiosks, smart toys, and compact consumer electronics.

---

## 🧩 Native SDK (On-Premise · Mobile · Embedded)

Standalone C/C++ Native SDK built not only for air-gapped on-premise servers, PCs, and mobile apps, but also across on-device and embedded hardware including robots, kiosks, smart toys, and compact consumer electronics *(expanding support to embedded Linux ARM64, iOS, and more)*.

* **Offline & On-Device**: Fully local on-device / on-premise execution with zero external API or network dependencies *(Commercial SDK)*
* **Supported Platforms**: Windows x64 (`snap_stt.dll`), Linux x64 (`libsnap_stt.so`), and **Android `arm64-v8a`** (`libsnap_stt.so 2.99 MiB` + `libsnap_stt_jni.so 0.22 MiB` / AAR `1.44 MiB`, `0 B` external AI runtime) *(iOS/iPadOS `arm64` core engine hardware-verified; official iOS SDK & Linux ARM64 releasing sequentially)*
* **Interface**: Single standard C header (`snap_stt_api.h`) — integrates directly into **C, C++, Rust, C#, Python (`ctypes`), Go, and Java (JNI)** *(full C header and SDK Developer Manual provided separately to SDK partners)*
* **Drop-In Tier Switching**: Switch between `Base` and `Pro` by swapping a single `.spak` file without code changes; multiple streaming sessions share neural weights on a single engine instance

---

## 📜 License

* **Commercial License**: The **SNAP-STT** core engine, model weights (`.spak`), and official Native SDK are proprietary commercial software ([Proprietary · All Rights Reserved](LICENSE)). Commercial deployment, production use, or redistribution requires a separate Commercial License Agreement.
* **Trial / Evaluation SDK**: Evaluation builds (`trial_sdk`) for Proof-of-Concept (PoC) and non-commercial testing will be announced in a future release.
* **Documentation & Third-Party Notices**: Technical white papers and documentation in this repository may be viewed and cited with attribution; third-party open-source components included in the SDK (such as ONNX Runtime and Silero VAD) are governed by their respective licenses (e.g., MIT License).
* **Data Attribution**: AI-Hub (NIA) · National Institute of Korean Language (NIKL) Modu Corpus (`데이터 출처: AI-Hub · 국립국어원 모두의 말뭉치`)
* **Publisher & Inquiries**: **SnapAI Inc. (주식회사 스냅파이)** · [https://snap.ai.kr](https://snap.ai.kr) · [contact@snap.ai.kr](mailto:contact@snap.ai.kr)
