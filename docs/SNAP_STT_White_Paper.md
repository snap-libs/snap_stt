# SNAP-STT Korean Technical White Paper

> **Korean-Dedicated Real-Time On-Device & CPU Speech Recognition Technical White Paper**  
> *Non-Autoregressive STT Combining a Conformer Acoustic Encoder, Lightweight SLM Context Verification, and Rule-Based Post-Processing*

**Published by**: SnapAI Inc. | **Contact**: [contact@snap.ai.kr](mailto:contact@snap.ai.kr)  
**Published**: December 2026 | **Target Models**: **SNAP-STT Base** & **SNAP-STT Pro** *(v2.2.0 · SDK v2.2.0)*  

[English](SNAP_STT_White_Paper.md) | [한국어](SNAP_STT_White_Paper_KO.md) | [Jump to Benchmark Results](#2-quantitative-benchmark-and-interpretation) | [Noise & 8 kHz Robustness](#26-real-world-noise-db-spl--snr-and-8-khz-telephony-robustness) | [Mobile ARM64 Evaluation](#27-mobile-on-device-real-hardware-evaluation-android--ios-arm64)

---

## 📑 Table of Contents

1. [Overview](#1-overview)
   - 1.1. Motivation and 2-Tier Model Lineup
   - 1.2. Reverse Stepwise Decomposition Powered by SNAP G2P
2. [Quantitative Benchmark and Interpretation](#2-quantitative-benchmark-and-interpretation)
   - 2.1. Experimental Design and 7 Evaluation Corpora
   - 2.2. Overall Accuracy and Pure CPU Performance (9,900 Utterances; Whisper on GPU)
   - 2.3. Per-Corpus Accuracy Breakdown
   - 2.4. Live Streaming Responsiveness and Channel Density
   - 2.5. Broadcast TV (1,200) & Unseen YouTube Video (200) Evaluation
   - 2.6. Real-World Noise (dB SPL · SNR) and 8 kHz Telephony Robustness
   - 2.7. Mobile On-Device Real-Hardware Evaluation (Android · iOS ARM64)
   - 2.8. Result Interpretation and Known Limitations
3. [Korean Inverse Text Normalization (ITN) and Formatting Controls](#3-korean-inverse-text-normalization-itn-and-formatting-controls)
4. [Efficient C/C++ Native SDK and Package Design](#4-efficient-cc-native-sdk-and-package-design)
5. [Summary and Future Direction](#5-summary-and-future-direction)

---

## 1. Overview

### 1.1. Motivation and 2-Tier Model Lineup

**SNAP-STT** is a **Korean-dedicated lightweight speech recognition (STT) engine** built for real-time execution on general-purpose CPUs and on-device hardware without discrete GPUs.  
Both models use a **non-autoregressive Conformer acoustic encoder** trained from scratch on **~16,000 hours (11M+ utterances) of purified multi-domain Korean speech** spanning spontaneous dialogue, multi-party meetings, lectures, code-switching, broadcast media, ambient noise, and 8 kHz telephony *(all evaluation splits are strictly isolated from training data)*. While focused squarely on Korean, SNAP-STT also recognizes **English words, initialisms, and loanwords spoken within Korean utterances (code-switching)** via Korean phonetics, outputting either Hangul loanwords or English spellings.

Built on a single unified C++20 native runtime, SNAP-STT offers a **2-Tier lineup** tailored to different footprint and accuracy budgets:

| Model | Neural<br>Scale | Package<br>(`.spak`) | Runtime Memory<br>(x64 ORT Delta / ARM64 Total PSS<sup>*</sup>) | Recommended Deployment |
| :--- | :---: | :---: | :---: | :--- |
| **SNAP-STT Base**<br>(`v2.2.0`) | ~61M | 205.1 MiB<br>*(Mobile Lite 142.5)* | x64 +275.9 MiB *(WS +293.9)*<br>ARM64 PSS **189.1–258.8 MiB** *(Dirty 164.8–187.4)* | High-density multi-channel x64 CPU servers<br>Mobile ARM64 & low-RAM edge devices |
| **SNAP-STT Pro**<br>(`v2.2.0`) | ~137M | 297.6 MiB<br>*(Mobile Lite 225.6)* | x64 +381.4 MiB *(WS +424.5)*<br>ARM64 PSS **273.5–377.8 MiB** *(Dirty 249.3–303.2)* | x64 servers · PCs · Mobile ARM64 smartphones<br>High-accuracy transcription (noise & 8 kHz telephony) |

*(x64 ORT figures reflect net per-instance memory deltas on Windows/Linux x64 ONNX Runtime builds, with pure dynamic INT8 neural weights totaling `71.4 MiB` for Base and `164.1 MiB` for Pro. <sup>*</sup>ARM64 figures reflect our standalone lightweight C++20 runtime [`0 B` external AI runtime] running production encrypted `.spak v3` packages; in unencrypted OS `mmap` deployments, non-reclaimable ARM64 `Private Dirty` drops to `44.1–59.6 MiB` — see [Section 2.2](#22-overall-accuracy-and-pure-cpu-performance-9900-utterances-whisper-on-gpu) and [Section 2.7](#27-mobile-on-device-real-hardware-evaluation-android--ios-arm64).)*

---

### 1.2. Reverse Stepwise Decomposition Powered by SNAP G2P

Most modern speech recognition models pack dozens of languages into a single monolithic end-to-end network for broad coverage. In dedicated Korean services, however, this forces CPU and on-device deployments to pay memory and compute costs for unused languages.

Instead of relying on a single massive network, SNAP-STT works with our previously developed Korean TTS preprocessing engine **[SNAP G2P](https://github.com/snap-libs/snap_voice)** to decompose speech recognition into lower-complexity reverse stages:

* **TTS Preprocessing (Forward)**: `"16"` → `"십육"` (Normalization, TN) → `"심뉵"` (Pronunciation, G2P) → `ㅅㅣㅁㄴㅠㄱ` (Phonemes)
* **Speech Recognition (Reverse)**: Audio → `ㅅㅣㅁㄴㅠㄱ` (Phonemes) → `"심뉵"` (Pronunciation Sequence) → `"십육"` (Normalized Hangul) → SLM Context Check → `"16"` (Formatted Output, ITN)

Acoustic, pronunciation, orthographic, and contextual stages are handled by compact neural modules, while final Inverse Text Normalization (ITN) is implemented in deterministic pure C++—unifying **neural models and a native C++ library** into a single engine.

<p align="center">
  <img src="images/snap_stt_task_decomposition_en.svg" width="780" />
</p>

Whereas large end-to-end models rely on massive parameter capacity to learn acoustic variation and spelling exceptions implicitly at once, compact models face a tight parameter budget. To achieve strong generalization within a compact footprint, SNAP-STT places a **pronunciation (G2P) layer** at an intermediate stage of the **Conformer acoustic encoder** so that each stage focuses on a distinct role:

* **Lower Encoder Layers (Phoneme Normalization & Phonetic Context)**: Performs phoneme-level (`ㅅㅣㅁㄴㅠㄱ`) acoustic normalization and targets the actual spoken pronunciation sequence (`심뉵`), absorbing ambient noise, microphone/channel distortions, and speaker variability to form clean phonetic context.
* **Upper Encoder Layers (Pronunciation → Orthography Conversion)**: Builds on that phonetic context to focus on **`pronunciation sequence → Hangul orthography` (`십육`) conversion rules**, achieving strong generalization within a compact parameter budget.
* **SLM Context Verification & Deterministic ITN Post-Processing**: Verifies contextual accuracy with a lightweight language model (SLM), then converts numbers, units, symbols, and loanwords (`16`, `%`, `AI`, etc.) according to user domain lexicons and display options without acoustic re-inference.

Accurate speech-transcript data is essential for training speech recognition models, and staging pronunciation as an intermediate target additionally requires large-scale, accurate Korean pronunciation sequences covering not only all training utterances but also text corpora for downstream context verification and lexicons—spanning phonological rules, numerals, and loanwords. SNAP-STT meets this prerequisite by generating consistent pronunciation sequences across multi-domain Korean text with **SNAP G2P**.

Furthermore, this pronunciation-sequence design is not limited to training—it also serves as an **anchor throughout inference**. Because inference searches for a grammatically and orthographically valid transcript while staying within a bounded phonetic distance of the spoken pronunciation sequence, the engine suppresses off-phonetic substitutions and hallucinations that drift from the original audio while retaining compact model size and configurable output formatting.

---

## 2. Quantitative Benchmark and Interpretation

> **Benchmark Overview**:  
> **Comparisons against four representative public baselines (Sections 2.2–2.5)** cover 7 Korean validation corpora (**9,900 unseen utterances / 14.87 hours**), broadcast TV video (**1,200 clips**), and unseen YouTube videos (**200 clips**) under identical scoring rules (both SNAP-STT tiers and the three lightweight public models ran on isolated pure CPU `INT8`, while the GPU-oriented large-scale reference `Whisper large-v3` was evaluated for accuracy on GPU `FP16`). **Section 2.6** provides an in-depth tier-to-tier robustness evaluation of `SNAP-STT Base` and `Pro` across real-world noise, controlled `SNR`, and 8 kHz telephony sets (**10,673 specialized evaluations** including multi-condition repeats of shared utterances; **21,973 cumulative evaluations + 250 non-speech clips** overall). Finally, **Section 2.7** presents real-hardware mobile ARM64 evaluations across **9 physical devices** (5 Android smartphones spanning 2026 flagship, mid-range, 4 GB budget, and 2017 legacy ARMv8.0-A hardware, plus 4 Apple iOS/iPadOS devices, pure CPU) powered by our standalone lightweight C++20 runtime—covering 3,000-utterance accuracy transfer, live streaming, a 60-minute unplugged screen-off background soak test, and cross-platform multi-generation scaling.

* **6 Evaluated Models (2 SNAP-STT Tiers + 4 Representative Public Baselines)**:
  1. **SNAP-STT Pro (`v2.2.0`)**: Higher-accuracy CPU & on-device tier *(SDK `v2.2.0`, specs in Section 1.1)*
  2. **SNAP-STT Base (`v2.2.0`)**: Lightweight tier for edge devices and high-density CPU servers *(SDK `v2.2.0`, specs in Section 1.1)*
  3. **Moonshine-Tiny-KO**: Compact Korean autoregressive encoder-decoder model (`UsefulSensors/moonshine-tiny-ko`, INT8 quantized checkpoint `2026-02-27`, `ONNX Runtime v1.30.0` — direct execution with corrected attention masks fixing ≥ 9.28s truncation in the default wrapper)
  4. **SenseVoice-Small**: 5-language (zh/en/ja/ko/yue) non-autoregressive SAN-M CTC model (`FunAudioLLM/SenseVoiceSmall`, INT8 checkpoint `2024-07-17`, `sherpa-onnx v1.13.5`)
  5. **sherpa-onnx Zipformer**: KsponSpeech-trained causal streaming RNN-T model (`k2-fsa/sherpa-onnx-streaming-zipformer-korean-2024-06-16`, INT8, `sherpa-onnx v1.13.5`)
  6. **Whisper large-v3**: OpenAI's large-scale multilingual accuracy reference model (`openai/whisper-large-v3` / `Systran/faster-whisper-large-v3`, `faster-whisper v1.2.1` · `CTranslate2 v4.7.1`, NVIDIA RTX 3090 `CUDA FP16`, `beam_size=5`, `condition_on_previous_text=False`)

---

### 2.1. Experimental Design and 7 Evaluation Corpora

None of the 9,900 evaluation utterances were used in training any component of the pipeline.  
Because raw public Korean corpora contain non-speech/dual-transcription/masking markup and occasional labeling errors, we performed **model-independent pre-evaluation cleanup of markup symbols and obvious mislabels/corrupted clips** beforehand. SNAP-STT and all public baselines were evaluated on the **same purified splits and scorer**, using the **default general lexicon with all 11 specialized domain lexicons (Section 4) and custom user words disabled**. All x64 CPU evaluations (Sections 2.2, 2.4, and 2.5) ran on `Intel Core i7-13700KF` (no GPU, `INT8`), while the `Whisper` accuracy baselines ran on `NVIDIA GeForce RTX 3090` (`CUDA FP16`).

| # | Evaluation Corpus | Utts | Dur. | Chars | Domain & Acoustic Characteristics |
| :---: | :--- | :---: | :---: | :---: | :--- |
| 1 | **KsponSpeech**<br>eval_clean | 3,000 | 2.64h | 48,029 | Full official clean spontaneous<br>Korean dialogue test set |
| 2 | **KsponSpeech**<br>eval_other | 1,000 | 1.28h | 23,156 | Challenging spontaneous dialogue<br>(1,000 of official 3,000) |
| 3 | **7 Speaking Styles**<br>(Val) | 1,400 | 2.37h | 39,526 | 200 each across 7 styles (kind, broadcast,<br>read, story, monologue, anime, dialogue) |
| 4 | **Close-Talk Studio**<br>(Val) | 1,000 | 1.67h | 17,888 | Close-talk studio<br>conversational speech |
| 5 | **Multi-Party Meeting**<br>(Val) | 1,000 | 1.98h | 40,384 | Far-field room reverberation &<br>multi-speaker turn-taking |
| 6 | **15-Domain Code-Sw.**<br>(Val) | 1,500 | 3.62h | 37,614 | 100 each across 15 industries<br>(IT, finance, medical, legal, etc.) |
| 7 | **Conversational Speech**<br>(Holdout) | 1,000 | 1.31h | 22,506 | Pre-isolated conversational<br>validation holdout excluded from training |
| **Total** | **All 7 Corpora** | **9,900** | **14.87h** | **229,103** | Spontaneous/Meeting (6,000)<br>Studio/Styles (2,400) · Code-Sw. (1,500) |

After stripping whitespace and punctuation, all outputs are scored by an identical Levenshtein minimum edit-distance ($S + D + I$) **Micro CER** evaluator:

$$\text{Micro CER (\%)} = \frac{\sum (S + D + I)}{\sum N_{\text{ref}}} \times 100$$

* **Norm CER (Surface-Normalized CER — Primary Metric)**: Treats **English ↔ Hangul loanword spellings (`YouTube` ↔ `유튜브`) and numbers/symbols ↔ Hangul words (`35,000원` ↔ `삼만오천원`) as equivalent** to compare models fairly across fixed formatting habits (phonetic spellings, wrong homophones, and misspellings remain counted as errors).
* **Orth CER (Raw Orthographic CER — Secondary Metric)**: Direct edit-distance error rate against raw reference transcripts without normalization.
* **Auxiliary Metrics**: Substitution/Deletion/Insertion (**S / D / I**), zero-error utterance rate (**Perfect Match**), recall across 1,276 tagged named entities in the 15-Domain set (**Entity Hit**), real-time speed factor (**RTFx = Audio Duration / Inference Time**, higher is faster), and median per-utterance latency (**P50**).

---

### 2.2. Overall Accuracy and Pure CPU Performance (9,900 Utterances; Whisper on GPU)

#### ① Overall Accuracy Comparison (9,900 Utterances / 14.87 Hours)

| Metric | **SNAP-STT<br>Pro** | **SNAP-STT<br>Base** | Moonshine<br>Tiny-KO | SenseVoice<br>Small | sherpa-onnx<br>Zipformer | Whisper<br>large-v3 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Neural Scale** | ~137M | ~61M | **~27M** | ~234M | ~78M | 1,550M |
| **Overall Norm CER** | **3.93%** | 4.47% | 8.79% | 9.39% | 28.15% | 6.49% |
| **7-Corpus Macro CER** | **3.90%** | 4.45% | 8.63% | 9.34% | 28.19% | 6.32% |
| **Overall Orth CER** | **4.52%** | 5.07% | 9.46% | 9.72% | 28.55% | 6.93% |
| **Substitution (S)** | **2.51%** | 2.93% | 5.64% | 4.23% | 6.88% | 2.72% |
| **Deletion (D)** | **0.77%** | 0.85% | 1.69% | 4.14% | 20.53% | 3.30% |
| **Insertion (I)** | 0.64% | 0.69% | 1.47% | 1.02% | 0.74% | **0.48%** |
| **Perfect Match (Norm)** | **59.59%** | 56.62% | 39.67% | 31.97% | 26.20% | 50.82% |
| **Entity Hit (1,276)** | **87.93%** | 85.74% | 73.67% | 72.88% | 15.13% | 85.34% |

*(Note: The five lightweight models ran on pure CPU `INT8`, while the `Whisper` family ran on GPU `FP16`. Smaller Whisper tiers omitted for table readability recorded Overall Norm CERs of 6.94% [large-v3-turbo], 7.92% [medium], 9.68% [small], 14.18% [base], and 19.09% [tiny] on the same 9,900 utterances. **SNAP-STT Pro** records a lower Substitution error rate [S = 2.51%] than Whisper large-v3 [2.72%], cutting Overall Norm CER by 39.4% relative to Whisper large-v3.)*

#### ② Pure CPU Speed, Latency, and Memory (5 Lightweight Models, Intel i7-13700KF · No GPU · INT8 · Isolated)

| Metric | **SNAP-STT<br>Pro** | **SNAP-STT<br>Base** | Moonshine<br>Tiny-KO | SenseVoice<br>Small | sherpa-onnx<br>Zipformer |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Disk Size** | 297.6 MiB | 205.1 MiB | **68.8 MiB** | 226.4 MiB | 126.3 MiB |
| **Runtime RAM Delta<br>(ORT)** | +381.4 MiB<br>*(WS +424.5)* | +275.9 MiB<br>*(WS +293.9)* | +278.7 MiB | +348.3 MiB | **+190.2 MiB** |
| **CPU 1T RTFx *(Probe)*** | 25.9x | **50.6x** | 33.4x | 5.4x | 19.5x |
| **CPU 1T P50 *(Probe)*** | 152.3 ms | **83.7 ms** | 159.9 ms | 1,024.9 ms | 266.8 ms |
| **CPU 8T RTFx** | 79.0x<br>*(Probe 64.9x)* | **133.6x**<br>*(Probe 103.4x)* | 45.1x | 29.0x | 25.1x |
| **CPU 8T P50 *(Probe)*** | 58.5 ms | **36.8 ms** | 108.2 ms | 150.3 ms | 220.2 ms |

*(Note: Because `Whisper large-v3` is a 1.55B large-scale model designed for GPU deployment, pure-CPU speed and memory comparisons are not practically meaningful; it is omitted from this CPU performance table and included strictly as a GPU `FP16` accuracy reference in Tables ①, 2.3, and 2.5.)*

* **Speed & Memory Measurement Notes**:
  - **Throughput & Measurement Scope**: All five models in this table were benchmarked on the identical **isolated 50-utterance probe (284.6 s, mean 5.69 s/utt)** for 1T/8T speeds and P50 latencies; SNAP-STT's headline 8T figures (`Base 133.6x` in 400.8 s; `Pro 79.0x` in 677.3 s) come from **full-suite 9,900-utterance runs** (4T probe: `Base 98.9x / P50 41.4 ms`; `Pro 51.1x / P50 79.7 ms`).
  - **Runtime Memory & Weight Composition**: All five models in this table report net Private RAM delta per running engine instance (`Base +160.7 → +275.9 MiB`; `Pro +284.2 → +381.4 MiB`), with Working Set (Clean RSS) deltas of `Base +181.3 → +293.9 MiB` and `Pro +287.4 → +424.5 MiB`. Pure dynamic INT8 neural weights (`Base 71.4 MiB` / `Pro 164.1 MiB`) span the acoustic encoder, context SLM, and auxiliary heads combined; under dynamic INT8, matrix multiplications are quantized to INT8 (1 byte) while convolutions, normalizations, biases, and lightweight classification heads remain FP32 (4 bytes). Current x64 server builds include general-purpose ONNX Runtime execution arenas and graph overhead; on-device memory with our standalone lightweight C++20 runtime is evaluated separately in [Section 2.7](#27-mobile-on-device-real-hardware-evaluation-android--ios-arm64).

---

### 2.3. Per-Corpus Accuracy Breakdown

Per-corpus **Norm CER** across all six models:

| Corpus *(Utts)* | **SNAP-STT<br>Pro** | **SNAP-STT<br>Base** | Moonshine<br>Tiny-KO | SenseVoice<br>Small | sherpa-onnx<br>Zipformer | Whisper<br>large-v3 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Kspon eval_clean** *(3,000)* | **5.89%** | 6.34% | 13.37% | 13.11% | 8.56% | 11.27% |
| **Kspon eval_other** *(1,000)* | **6.48%** | 7.12% | 12.79% | 13.76% | 8.83% | 11.26% |
| **7 Speaking Styles** *(1,400)* | 1.66% | 2.17% | 4.01% | 4.44% | 11.25% | **1.15%** |
| **Close-Talk Studio** *(1,000)* | 1.33% | 1.76% | 5.37% | 4.44% | 40.10% | **0.89%** |
| **Multi-Party Meeting** *(1,000)* | **4.50%** | 5.24% | 9.57% | 10.85% | 37.81% | 8.04% |
| **15-Domain Code-Sw.** *(1,500)* | **1.81%** | 2.20% | 6.09% | 5.73% | 72.94% | 2.54% |
| **Conversational Holdout** *(1,000)* | **5.65%** | 6.35% | 9.21% | 13.07% | 17.83% | 9.06% |
| **7-Corpus Macro** | **3.90%** | 4.45% | 8.63% | 9.34% | 28.19% | 6.32% |
| **Overall Micro** | **3.93%** | 4.47% | 8.79% | 9.39% | 28.15% | 6.49% |

* **Domain Trends**:
  - Across the **5 spontaneous, far-field meeting, and code-switching corpora (7,500 utterances)**, both tiers lead every public baseline (e.g., Multi-Party Meeting `Base 5.24% / Pro 4.50%`, 15-Domain Code-Switch `Base 2.20% / Pro 1.81%` with `85.74% / 87.93%` Entity Hit).
  - On clean close-talk scripted speech (Studio `Base 1.76% / Pro 1.33%` [Pro 84.20% Perfect Match], 7 Styles `Base 2.17% / Pro 1.66%` — Pro Kind `0.50%`, Broadcast `0.93%`, Read `1.28%` to Dialogue `3.06%`), `Whisper large-v3` (`0.89%–1.15%`) leads, while SNAP-STT records 1–2% Norm CER at roughly **1/11 to 1/25 the parameter scale**.
  - *Note on `sherpa-onnx Zipformer` outliers*: High error rates on 15-Domain Code-Switch (`72.94%`), Studio (`40.10%`), and overall Deletion (`20.53%`) reflect identical-pipeline measurements where this single-corpus close-talk 16 kHz (`KsponSpeech`) public model exhibits blank collapse on out-of-domain code-switched or high-frequency-attenuated audio.

---

### 2.4. Live Streaming Responsiveness and Channel Density

Streaming characteristics measured on 160 ms live audio chunks (50-utterance probe):

* **First-Caption & Finalization Latency**: Both `Base` and `Pro` share the same audio-based first-caption latency (**First-Partial P50 320 ms**, 2.5× faster than sherpa-onnx at 800 ms), with 8T active chunk compute latency (`Base` P50 14.7 ms / P95 35.1 ms; `Pro` P50 24.9 ms / P95 58.7 ms) and end-of-speech finalization (`Base` P50 18.8 ms; `Pro` P50 36.0 ms) remaining within the 160 ms real-time chunk budget.
* **Batch vs. Streaming Throughput & Bounded-Buffer Design**: Because live streaming periodically re-evaluates the active utterance buffer at each interim-caption tick (`0.16s`–`1.00s`) to preserve full utterance context, total compute per audio second is higher than single-pass offline batch inference (`Section 2.2`). Built-in Korean clause-ending commit logic truncates the buffer upon every finalized clause, keeping active buffer lengths bounded so latency does not accumulate over long continuous sessions.
* **Single-Stream Throughput & Channel Density Scaling by Interim Cadence**: Adjusting the SDK's interim-caption interval progressively increases streaming capacity while maintaining **100% committed string match (50/50 utterances) against the default `0.16s` streaming mode** for both `Base` and `Pro`:

| Streaming Mode<br>*(Interim Cadence)* | Target Scenario | Commit Match<br>vs. `0.16s` | **Base** Single-Stream<br>1T / 4T / 8T (RT) | **Pro** Single-Stream<br>1T / 4T / 8T (RT) |
| :--- | :--- | :---: | :---: | :---: |
| **0.16s (Default)**<br>Low-latency UI | Client / desktop<br>live typing captions | Baseline<br>(50/50) | 5.23 / 9.68 / **10.95x** | 3.16 / 5.67 / **6.56x** |
| **0.50s (Balanced)**<br>Standard captions | Meeting minutes &<br>agent-assist displays | 100%<br>(50/50) | 14.52 / 26.08 / **29.29x** | 7.38 / 15.29 / **17.50x** |
| **1.00s (Efficient)**<br>Preview captions | Multi-stream monitoring<br>& voicebot preview | 100%<br>(50/50) | 20.97 / 36.49 / **42.38x** | 11.05 / 22.22 / **25.88x** |
| **60.0s (Commit)**<br>Turn-commit server | High-density call-center<br>& voicebot servers | 100%<br>(50/50) | 29.10 / 51.05 / **56.95x** | 15.43 / 30.43 / **34.28x** |

*(Here `1T / 4T / 8T` denote CPU threads assigned to a single stream. In multi-channel servers where streams are distributed across cores, the `1T` real-time factor indicates the theoretical upper bound of concurrent real-time channels per physical core—e.g., up to ~14 Base / ~7 Pro channels per core in `0.50s` mode, and up to ~29 Base / ~15 Pro channels per core in `60.0s` turn-commit mode.)*

---

### 2.5. Broadcast TV (1,200) & Unseen YouTube Video (200) Evaluation

Beyond the 7 corpora above, we evaluated two real-world media datasets with distinct distribution boundaries. **Broadcast TV (1,200 clips)** is a **Broadcast Validation Holdout** strictly isolated from training data that evaluates robustness across diverse TV genres, background music, and rapid cross-talk, whereas **YouTube Videos (200 clips)** serves as an **Unseen Video Holdout** across real-world multi-topic web channels excluded from training:

* **Broadcast Conversational Speech — 6 TV Genres (1,200 clips / 2.19 h, Validation Holdout)**: 200 clips each across 6 TV genres (news, current affairs, culture/doc, drama, variety, sports) with human-reviewed transcripts. Both `Base` and `Pro` were evaluated strictly on pre-isolated unseen validation splits excluded from training.
* **YouTube Korean 5-Topic 200 (200 clips / 21.7 min, Unseen Video Holdout)**: 40 clips each across 5 YouTube topics (news, IT/tech, economy/finance, lectures, talk) verified against manual captions, strictly excluded from training for both `Base` and `Pro`.

#### ① Broadcast Conversational Speech (6 TV Genres, 1,200 Clips — Validation Holdout)

| Metric / Genre | **SNAP-STT<br>Pro** | **SNAP-STT<br>Base** | Moonshine<br>Tiny-KO | SenseVoice<br>Small | sherpa-onnx<br>Zipformer | Whisper<br>large-v3 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Norm CER (1,200)** | **4.62%** | 5.88% | 11.14% | 11.00% | 34.25% | 6.83% |
| **Orth CER** | **6.60%** | 7.88% | 12.60% | 12.63% | 35.48% | 8.87% |
| **WER<sup>*</sup>** | **18.30%** | 21.38% | 27.59% | 56.41% | 51.64% | 22.46% |
| **Deletion (D)** | **0.90%** | 1.17% | 2.71% | 5.84% | 23.71% | 3.22% |
| **Perfect Match** | **41.92%** | 35.33% | 18.75% | 14.17% | 4.33% | 30.58% |
| ├─ News (200) | **2.95%** | 3.51% | 8.37% | 7.76% | 25.40% | 4.99% |
| ├─ Current Aff. (200) | **3.78%** | 4.74% | 9.40% | 10.01% | 30.28% | 5.67% |
| ├─ Culture/Doc (200) | **4.90%** | 5.88% | 10.01% | 10.66% | 34.98% | 7.03% |
| ├─ Drama (200) | **4.75%** | 6.08% | 9.94% | 11.58% | 27.31% | 7.57% |
| ├─ Variety (200) | **5.93%** | 7.75% | 15.57% | 13.08% | 39.40% | 8.19% |
| └─ Sports (200) | **5.88%** | 7.93% | 14.48% | 13.72% | 49.91% | 8.03% |

*On this unseen broadcast validation split, `Base` (CPU 8T **125.3x RT**, deletion **1.17%**) and `Pro` (CPU 8T **74.8x RT**, deletion **0.90%**) hold speech deletion to roughly one-third that of Whisper large-v3 (`3.22%`) under background music and rapid cross-talk.*

#### ② Unseen YouTube Video Holdout (YouTube 200 Clips — 5 Topics)

| Metric / Topic | **SNAP-STT<br>Pro** | **SNAP-STT<br>Base** | Moonshine<br>Tiny-KO | SenseVoice<br>Small | sherpa-onnx<br>Zipformer | Whisper<br>large-v3 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Norm CER (200)** | 4.81% | 5.34% | 8.40% | 8.67% | 26.16% | **3.97%** |
| **Orth CER** | 5.82% | 6.27% | 9.78% | 9.64% | 27.14% | **4.42%** |
| **WER<sup>*</sup>** | 17.88% | 18.94% | 21.74% | 81.49% | 46.55% | **14.69%** |
| ├─ News (40) | 1.51% | 2.47% | 4.95% | 5.08% | 16.56% | **1.37%** |
| ├─ IT / Tech (40) | 3.51% | 3.63% | 7.06% | 9.05% | 41.25% | **3.12%** |
| ├─ Economy (40) | 6.96% | 7.81% | 11.88% | 11.49% | 36.08% | **4.83%** |
| ├─ Lectures (40) | **5.04%** | 5.94% | 8.56% | 8.74% | 14.44% | 5.20% |
| └─ Talk (40) | 7.00% | 6.78% | 9.20% | 8.58% | 18.69% | **5.51%** |

*\* **WER Note**: Korean WER is highly sensitive to model spacing conventions. For `sherpa-onnx`, internal BPE word spaces were reconstructed to avoid penalizing its space-stripping default API; `SenseVoice-Small`'s elevated WER (`56.41%` / `81.49%`) stems primarily from its multilingual tokenizer inserting frequent intra-word spaces in Korean.*

On the unseen YouTube 200 video holdout, `Whisper large-v3` (**3.97%**) leads by `0.84%p`. At **1/11 to 1/25 the model size**, **SNAP-STT Base (5.34%, CPU 8T 154.0x RT)** and **SNAP-STT Pro (4.81%, CPU 8T 86.0x RT)** record lower error rates than the compact public baselines (`8.40%–26.16%`), with `Pro` closely tracking Whisper large-v3 on News (`1.51%`) and IT/Tech (`3.51%`) and recording a lower error rate on Lectures (`5.04%` vs. `5.20%`) *(per-topic rows cover 40 clips each and serve as indicative breakdowns)*.

---

### 2.6. Real-World Noise (dB SPL · SNR) and 8 kHz Telephony Robustness

Both `SNAP-STT Base` and `SNAP-STT Pro` are natively trained for real-world ambient noise and 8 kHz narrowband telephony (resampled to 16 kHz by the caller before input). Below are 1:1 side-by-side results on identical unseen blind validation sets.

#### ① Real-World Noise Level (`dB SPL`) & Measured `SNR` Breakdown (2,000 Utterances / 3.97 h)

Evaluated on an unseen blind validation set (**Real-World Diverse Noise-Source Speech**, 2,000 utterances stratified equally across 6 everyday/industrial environments). This dataset provides **sample-aligned pairs (`VN = VV + N`) combining smartphone-recorded clean speech (`VV`) with real field ambient noise (`N`)** without sample-level drift, analyzed by measured ambient `dB SPL` and Active SNR (`dB`):

| Ambient<br>(`dB SPL`) | Setting | Utts | **Base**<br>Norm *(Perf)* | **Pro**<br>Norm *(Perf)* | Pro<br>Orth |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **`< 60 dB`** *(small N)* | Quiet room | 7 | 2.66%<br>*(71.4%)* | **2.66%**<br>*(71.4%)* | 2.66% |
| **`60 ~ 70 dB`** | Office · indoor | 611 | 4.46%<br>*(54.2%)* | **2.48%**<br>*(67.9%)* | 3.74% |
| **`70 ~ 80 dB`** | Cafe · roadside | 635 | 4.90%<br>*(54.3%)* | **2.42%**<br>*(67.4%)* | 3.66% |
| **`80 ~ 90 dB`** | Subway · factory | 735 | 4.51%<br>*(51.4%)* | **2.24%**<br>*(68.2%)* | 3.69% |
| **`≥ 90 dB`** *(small N)* | Heavy industry<br>*(up to 102.1 dB)* | 12 | 4.46%<br>*(50.0%)* | **1.79%**<br>*(75.0%)* | 2.37% |
| **All Noise Mix<br>(`VN`)** | 6-space total | **2,000** | **4.60%**<br>*(53.3%)* | **2.37%**<br>*(67.9%)* | **3.68%** |
| *Paired Clean*<br>*(`VV`)* | *Noise-free base* | *2,000* | *2.00%*<br>*(68.1%)* | ***1.37%***<br>*(76.0%)* | *2.69%* |

* **By Measured `SNR` Bin (`Base` / `Pro`)**: `≥ 20 dB` (386) 3.68% / **2.12%** | `15–20 dB` (846) 4.45% / **2.37%** | `10–15 dB` (689) 5.18% / **2.42%** | `5–10 dB` (76) 6.12% / **3.38%** | `0–5 dB` *(small N = 3)* 0.00% / **0.00%**.
* **By 6 Real-World Environments (`Base` / `Pro`)**: Transit (343) 3.33% / **1.69%**, Industrial (339) 4.16% / **2.07%**, Public Facilities (326) 4.08% / **2.23%**, Commercial (325) 4.84% / **2.40%**, Leisure/Tourism (322) 5.20% / **2.75%**, Residential (345) 6.05% / **3.10%**.
* **Takeaway**: Across the primary **`60–90 dB SPL` range (1,981 utterances, 99.1% of samples)**, **`Base` holds a flat 4.46–4.90% Norm CER** (overall `4.60%`, `Orth 5.89%`, `WER 14.86%`) and **`Pro` holds 2.24–2.48%** (overall `2.37%`, `Orth 3.68%`, `WER 10.45%`) *(small-sample bins `< 60 dB` [7], `≥ 90 dB` [12], and `0–5 dB` [3] are reported for reference only)*.

#### ② Controlled `SNR (dB)` Degradation Curve (Clean → 0 dB, 500 Utterances × 6 Levels)

Using the sample-aligned real-world noise pairs (`VN = VV + N`) above, 500 stratified clean utterances (`VV`, 15,862 chars) were remixed with their isolated real ambient noise residuals (`N = VN - VV`) across six controlled Active Speech RMS SNR levels (ITU-T P.56):

| Controlled<br>`SNR` | Signal-to-Noise Power Ratio | **Base**<br>Norm *(Perf)* | Base<br>`S/D/I (%)` | **Pro**<br>Norm *(Perf)* | Pro<br>`S/D/I (%)` |
| :---: | :--- | :---: | :---: | :---: | :---: |
| **Clean** | Noise-free reference | 1.88% *(68.8%)* | 1.53/0.24/0.11 | **1.34%** *(75.6%)* | 1.06/0.16/0.12 |
| **`20 dB`** | 100× speech power | 3.15% *(60.2%)* | 2.65/0.27/0.23 | **1.83%** *(71.4%)* | 1.51/0.18/0.14 |
| **`15 dB`** | ~32× speech power | 4.93% *(51.8%)* | 4.16/0.47/0.30 | **2.42%** *(67.0%)* | 2.01/0.23/0.18 |
| **`10 dB`** | 10× speech power | 8.89% *(38.6%)* | 7.46/0.93/0.50 | **4.04%** *(58.4%)* | 3.39/0.40/0.26 |
| **`5 dB`** | ~3.2× speech power | 18.61% *(23.2%)* | 14.88/2.99/0.73 | **9.37%** *(41.2%)* | 7.67/1.19/0.52 |
| **`0 dB`** | Equal speech & noise (1:1) | 39.35% *(11.0%)* | 26.50/11.80/1.04 | **25.26%** *(23.2%)* | 18.15/6.20/0.91 |

*(Error rates in the `80–90 dB SPL` bin of Table ① are lower than controlled `SNR 5 dB` in Table ② because speakers raise vocal effort in loud environments, placing most field mixtures in Table ① within `10–20 dB` measured Active SNR.)*

* **SNR Operating Ranges**:
  - **`CER ≤ 5%` Range**: `Base` stays at or below 5% down to controlled **`SNR ≥ 15 dB` (4.93%; `20 dB` 3.15%)** and field noise `60–90 dB SPL` (**4.46–4.90%**); **`Pro` stays at or below 5% down to controlled `SNR ≥ 10 dB` (4.04%)** and field noise `60–90 dB SPL` (**2.24–2.48%**).
  - **`CER < 10%` Range**: `Base` remains under 10% down to **`SNR 10 dB` (8.89%)**, while **`Pro` remains under 10% down to `SNR 5 dB` (9.37%)**.
  - **Low-SNR Deletion Comparison (`0 dB`)**: At 1:1 speech-to-noise power (`0 dB`), `Base` keeps speech deletion at **11.80%** (`39.35%` CER) and `Pro` reduces it to **6.20%** (`25.26%` CER).

#### ③ Real 8 kHz Low-Quality Telephony & Pure Non-Speech Rejection

Measured side-by-side under identical pure C++ native conditions on unseen real-world 8 kHz telephony validation sets containing line noise, ambient background noise, and narrowband codec degradation (8 kHz telephony audio resampled to 16 kHz prior to SDK input):

| Benchmark | Scale | **Base** | **Pro** |
| :--- | :---: | :---: | :---: |
| **8 kHz Call-Center Telephony**<br>*(narrowband agent calls w/ line noise)* | 1,928 utts<br>(3.37 h) | 7.02%<br>*(Perf 30.2%)* | **4.92%**<br>*(Perf 38.9%)* |
| **8 kHz Low-Quality General Telephony**<br>*(high-noise · codec-degraded calls)* | 1,745 utts<br>(2.70 h) | 12.73%<br>*(Perf 25.1%)* | **7.32%**<br>*(Perf 40.8%)* |

* **Non-Speech Pure-Noise Rejection (Live Streaming `Silero VAD (threshold 0.5)`)**:
  - **Stationary Noise** *(Pink/White, 50 clips / 250 s)*: **`0.0%`** false trigger on both `Base` & `Pro` (**100% blocked**, `0.00 ch/m`, where `ch/m` = spurious emitted characters per minute `chars/min`).
  - **Urban Environmental Noise** *(200 urban noise clips / 26.9 min)*: commit false trigger `Base` **`2.5%`** (**97.5% blocked**, `0.56 ch/m`) · `Pro` **`1.5%`** (**98.5% blocked**, `0.60 ch/m`).
  - *Deployment Note*: For noisy offline batch files, applying front-end VAD gating is likewise recommended to suppress single-syllable filler emissions during pure-noise stretches.

---

### 2.7. Mobile On-Device Real-Hardware Evaluation (Android · iOS ARM64)

To validate real-world mobile and low-memory edge deployment, we built a **standalone lightweight C++20 native runtime** with zero external AI runtime (`ONNX Runtime`) dependency from a single codebase—targeting both the Android `arm64-v8a` SDK (linking only against 4 standard OS libraries and compliant with Android 15/16 **16 KiB page alignment**) and the iOS/iPadOS `arm64` native core (with official iOS SDK packaging scheduled for sequential release; binary sizes in Section 4)—and benchmarked it across **9 real mobile devices**.

* **Hardware & Test Setup**: Primary baseline (Subsections ①–③) **Samsung Galaxy S23 Ultra** (`SM-S918N`, Snapdragon 8 Gen 2, Android 16) and cross-platform multi-generation scaling (Subsection ④) across **4 Apple iOS/iPadOS devices** (`iPhone 17 Pro`, `iPhone 16`, `iPhone 15 Pro`, `iPad mini [2024]`) and **5 Android ARM64 devices** (`Galaxy S26 Ultra`, `Galaxy S23 Ultra`, mid-range `Galaxy A35 5G`, 4 GB budget `Galaxy A15 5G`, and legacy 2017 `Galaxy Note 8`) — **pure CPU execution (`no GPU / NPU / ANE / NNAPI`)**, ARM64 CPU SIMD acceleration, **`0 B`** external AI runtime, 4 threads (`4T`) default.
* **Single SDK · 4 Drop-In Mobile Packs (Lite & Full for Base/Pro)**: Without modifying engine binaries or app code, swapping a single `.spak` file runs all four encrypted `.spak v3` mobile packages (all neural weights AEAD-encrypted)—① two **Mobile Lite packs** optimized for footprint and speed on core transcription (omitting built-in speaker diarization/enrollment and secondary refinement) and ② two **Full-Feature packs** matching the complete PC feature set including built-in speaker diarization and enrollment.

#### ① Official `KsponSpeech eval_clean` 3,000-Utterance (`2.64 h`) Accuracy Transfer, Speed & Memory (`4T`)

Side-by-side comparison on the same 3,000-utterance split (48,029 chars, domain/user lexicons OFF) comparing the PC x64 `4T` ORT references against **Android ARM64 hardware (`Galaxy S23 Ultra 4T`, `.spak v3`)** across all four **Mobile Lite** and **Full-Feature** packs:

| Tier | Runtime / Pack | Package<br>(`.spak`) | **Norm CER**<br>*(Orth)* | **WER**<br>*(Perf)* | Speed<br>*(P50 / P99 RTF)* | Init<sup>*</sup> | Memory<br>*(Dirty / Clean mmap / PSS or USS)* |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Base** | PC x64 ORT Reference<sup>†</sup> (`4T`) | 205.1 MiB | **`6.34%`**<br>*(6.60%)* | `20.80%`<br>*(55.97%)* | `97.26x`<br>*(20.7 ms / 0.023)* | Cold `869.0 ms` | USS `+262.0 MiB`<br>*(init +135.7)* |
| **Base** | **ARM64 Mobile Lite** | **142.5 MiB** | **`6.43%`**<br>*(6.69%)* | `21.12%`<br>*(54.77%)* | **`49.91x`**<br>*(38.4 ms / 0.038)* | Cold `509.1 ms`<br>*(warm 467.9)* | **`164.8 / 24.3 / 189.1 MiB`**<br>*(init Dirty 137.3)* |
| **Base** | **ARM64 Full-Feature** | **202.7 MiB** | **`6.33%`**<br>*(6.59%)* | **`20.79%`**<br>*(56.20%)* | **`46.86x`**<br>*(40.4 ms / 0.040)* | Warm `429.8 ms` | **`187.4 / 71.4 / 258.8 MiB`**<br>*(peak Dirty 187.4)* |
| **Pro** | PC x64 ORT Reference<sup>†</sup> (`4T`) | 297.6 MiB | **`5.89%`**<br>*(6.16%)* | `20.26%`<br>*(57.77%)* | `59.22x`<br>*(32.4 ms / 0.035)* | Cold `1,141.4 ms` | USS `+366.6 MiB`<br>*(init +239.5)* |
| **Pro** | **ARM64 Mobile Lite** | **225.6 MiB** | **`5.98%`**<br>*(6.26%)* | `20.33%`<br>*(57.03%)* | **`30.67x`**<br>*(63.4 ms / 0.053)* | Cold `978.0 ms`<br>*(warm 596.7)* | **`249.3 / 24.2 / 273.5 MiB`**<br>*(init Dirty 220.3)* |
| **Pro** | **ARM64 Full-Feature** | **295.3 MiB** | **`5.87%`**<br>*(6.14%)* | **`20.29%`**<br>*(57.63%)* | **`25.44x`**<br>*(69.7 ms / 0.073)* | Warm `496.4 ms` | **`303.2 / 74.7 / 377.8 MiB`**<br>*(peak Dirty 309.2)* |

*<sup>*</sup> ARM64 `.spak v3` cold init includes UFS 4.0 storage I/O plus integrity verification and hardware-accelerated AEAD decryption of all encrypted neural weights; Full-Feature rows report warm OS page-cache init times (warm OS page cache across all 4 packs: `467.9 ms` Base Lite / `429.8 ms` Base Full / `596.7 ms` Pro Lite / `496.4 ms` Pro Full; unencrypted OS `mmap` deployment: `163.9–243.2 ms`). <sup>†</sup> The PC x64 `4T` references match Section 2.3's `eval_clean` accuracy (`Base 6.34% / Pro 5.89%`); because this table evaluates `eval_clean` 3,000 utterances (mean 3.17 s/utt) with process `USS`, per-utterance `P50` and memory figures differ from Section 2.2's 50-utterance probe (mean 5.69 s/utt) and `Private RAM` basis.*

* **Cross-Architecture Accuracy Parity**: Comparing identical packages across x86-64 and Android ARM64 yields **`99.73–99.79%`** character agreement across all four packs with **no statistically significant difference (`p = 0.609–0.902`)**. Against the PC ORT references, ARM64 **`Base Full` (`6.33%`, `WER 20.79%`, `Perf 56.20%`) matches PC Base ORT (`6.34%`, `WER 20.80%`)** (`99.74%` char agreement, `p = 1.000`), and ARM64 **`Pro Full` (`5.87%`, `Orth 6.14%`) matches PC Pro ORT (`5.89%`)** (`Δ -0.02%p`, **`99.75%`** char agreement, **`p = 0.804` — no statistically significant difference**). Mobile Lite packs (`Base Lite 6.43%` / `Pro Lite 5.98%`) trim `60–70 MiB` off disk while preserving the `-0.45%p` `Base`–`Pro` tier gap.
* **Security (`.spak v3` AEAD) vs. Memory (`PSS / Dirty`) Balance**: Production `.spak v3` packages AEAD-encrypt neural weights and decrypt them into private heap at load time while keeping read-only lexicon and reference resources in `Clean mmap`. Even with full weight encryption, Android ARM64 total `PSS` stays within **`189.1–377.8 MiB`**; for closed embedded deployments using unencrypted OS `mmap`, weights stay in OS-reclaimable `Clean` page cache, lowering non-reclaimable `Private Dirty` RAM to **`44.1–59.6 MiB`**.
* **Dual-Track Runtime Strategy**: We recommend a **dual-track deployment**—using the **ORT backend for high-density multi-channel x64 servers** and the **standalone lightweight C++20 runtime for mobile (Android · iOS ARM64), embedded, and low-RAM / fast-boot clients**.

#### ② Mobile Live 160 ms Streaming across 4 Modes (`50 Utterances / 284.6 s`)

Feeding the same 50-utterance probe from Section 2.4 in `160 ms` chunks across all four mobile packs (`.spak v3`) yields **`50/50 (100%)` committed transcript agreement across all 4 packs × 4 streaming modes**, adding **`+2.0 MiB`** of `Private Dirty` RAM over batch execution *(Pro Full `+6.2 MiB`)*:

| Mobile Pack<br>(`Galaxy S23 Ultra 4T`, `.spak v3`) | `0.16s` RTFx<br>*(CPU Duty)* | `0.50s` RTFx<br>*(CPU Duty)* | `1.00s` RTFx<br>*(CPU Duty)* | `60.0s` RTFx<br>*(CPU Duty)* | Commit<br>Match | First-Token Wall<br>(`TTFT_wall P50`<sup>†</sup>) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Base Lite** | `4.51x` *(22.2%)* | **`11.84x`** *(8.5%)* | `17.61x` *(5.7%)* | `24.01x` *(4.2%)* | `50/50 (100%)` | `328.5 ms` |
| **Base Full** | `4.52x` *(22.1%)* | **`11.70x`** *(8.6%)* | `17.15x` *(5.8%)* | `24.02x` *(4.2%)* | `50/50 (100%)` | `328.7 ms` |
| **Pro Lite** | `2.96x` *(33.8%)* | **`6.41x`** *(15.6%)* | `9.72x` *(10.3%)* | `14.03x` *(7.1%)* | `50/50 (100%)` | `336.1 ms` |
| **Pro Full** | `2.94x` *(34.0%)* | **`6.17x`** *(16.2%)* | `9.08x` *(11.0%)* | `12.61x` *(7.9%)* | `50/50 (100%)` | `333.8 ms` |

*<sup>†</sup> `TTFT_wall` includes both Section 2.4's audio-based first-caption threshold (`320 ms`) and on-device first-chunk compute latency.*

#### ③ 60-Minute Unplugged · Screen-Off Background Live Soak *(Reference Architecture Run, `Pro Full Unencrypted mmap`, `0.50s` Standard Mode)*

To evaluate mobile battery life, thermals, and long-session stability, the largest **Pro Full pack** (same Pro architecture, unencrypted `mmap` reference run) was run continuously for 60 minutes inside an Android 16 ART app (`ForegroundService(microphone)` + active `16 kHz AudioRecord` + `PARTIAL_WAKE_LOCK`) on **unplugged battery with the screen OFF (`Dozing`)**:

| Metric | 60-Minute Continuous Measurement (`Galaxy S23 Ultra`, Pro Full `0.50s`) | Notes |
| :--- | :---: | :--- |
| **Completion / Stability** | **`60.00 min` (`3,600.2 s`)** · `22,042` chunks · **`607` utterances** committed | **`0`** crashes, Doze stops, or USB interference |
| **Pure Battery Drain** | **`100% → 89%` (`-11% / h`, `-488.3 mAh / h`)** | Measured device full capacity `4,650 mAh` (`-10.5%`, `-11%` integer gauge); linear estimate **~9–10 h** *(varies by device/battery state)* |
| **Battery Thermal Profile** | **Start `30.2°C` → Max `32.4°C` (`+2.2°C`)** | Stayed `< 33°C` over 60 min; no thermal throttling |
| **Effective Headroom / Latency**<sup>*</sup> | **`2.06x RT`** (`46.9%` CPU duty) · Active `P50 189.6 ms` · Finalize `P50 274.5 ms` | Within the `500 ms` interim-update cadence |
| **Full-App Memory Trend** | Start `Dirty 89.86 MiB` → End **`89.72 MiB` (`Δ -0.14 MiB`)** | Unencrypted `mmap` basis (`PSS 357.0 MiB`); **no net memory growth** over 60 min |

*<sup>*</sup> Effective headroom in the 60-minute soak (`2.06x RT`) is lower than the same `0.50s` mode in Table ② (`6.17x`) because this soak was collected on the pre-SIMD-optimization reference build under screen-off (`Dozing`) background scheduling with live `AudioRecord`/JNI/ART overhead and `96.5%` (`3,475.5 s`) continuous active speech. Meanwhile, continuous 3,000-utterance full-load batch soaks on `.spak v3` likewise confirmed zero net memory growth across all four packs and stable thermals: `Base Lite` 3.2 min `29.2→35.1°C`, `Base Full` 3.4 min `35.0→37.2°C`, `Pro Lite` 5.2 min `30.3→35.3°C`, `Pro Full` 6.2 min `26.6→34.4°C`. For screen-off background live STT on Android 16, using **`foregroundServiceType="microphone"` + `AudioRecord` + `PARTIAL_WAKE_LOCK`** instead of `dataSync` is recommended to keep performance CPU cores available.*

#### ④ Cross-Platform & Multi-Generation 9-Device Hardware Scaling (`4 iOS · 5 Android Devices`, `50 Utterances / 284.6 s`)

To verify broad on-device portability beyond a single flagship, we benchmarked the identical 50-utterance probe (`284.6 s`, mean `5.69 s`) and all four `.spak v3` packs on pure CPU across **4 physical Apple Silicon iOS/iPadOS devices** and **5 physical Android ARM64 smartphones** spanning a 2026 flagship, mid-range, **4 GB RAM budget**, and **2017 pure ARMv8.0-A legacy** hardware lacking modern INT8 dot-product instructions:

| Tier / Physical Device | SoC · OS · RAM | `4T` Batch Speed (`P50`)<br>`Base Lite` / `Pro Full` | `0.16s` Live Stream *(CPU)*<br>`Base Lite` / `Pro Full` | `0.50s` Standard Stream<br>`Base Lite` / `Pro Full` | 1-Hour Batch Time (`BaseL / ProF`)<br>& Post-Run Thermals<sup>*</sup> |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **iPhone 17 Pro**<br>*(iOS Flagship)* | Apple A19 Pro (`2P+4E`)<br>iOS 26 · `12 GB` | **`78.93x`** *(61.3 ms)*<br>/ **`33.20x`** *(128.5 ms)* | **`6.57x`** *(15.2%)*<br>/ **`3.75x`** *(26.7%)* | **`18.70x`**<br>/ **`9.42x`** | **`45.6 s` / `1m 48s`**<br>Thermal `nominal → nominal` |
| **Galaxy S26 Ultra**<br>*(Android 2026 Flagship)* | Snapdragon 8 Elite Gen 5<br>Android 16 · `12 GB` | **`57.05x`** *(74.3 ms)*<br>/ **`31.00x`** *(128.3 ms)* | **`5.77x`** *(17.3%)*<br>/ **`3.48x`** *(28.8%)* | **`14.70x`**<br>/ **`8.68x`** | **`63.1 s` / `1m 56s`**<br>Thermal `none → none` |
| **iPhone 16**<br>*(iOS Mainstream)* | Apple A18 (`2P+4E`)<br>iOS 26 · `8 GB` | **`68.00x`** *(68.5 ms)*<br>/ **`24.89x`** *(166.5 ms)* | **`5.51x`** *(18.2%)*<br>/ **`3.08x`** *(32.5%)* | **`14.22x`**<br>/ **`7.08x`** | **`52.9 s` / `2m 25s`**<br>Thermal `nominal → nominal` |
| **iPhone 15 Pro**<br>*(iOS Prior-Gen Pro)* | Apple A17 Pro (`2P+4E`)<br>iOS 17 · `8 GB` | **`71.72x`** *(65.1 ms)*<br>/ **`23.69x`** *(182.9 ms)* | **`5.24x`** *(19.1%)*<br>/ **`2.97x`** *(33.7%)* | **`12.60x`**<br>/ **`6.62x`** | **`50.2 s` / `2m 32s`**<br>Thermal `nominal → nominal` |
| **iPad mini (2024)**<br>*(iPadOS Tablet)* | Apple A17 Pro (`2P+4E`)<br>iPadOS 18 · `8 GB` | **`63.32x`** *(73.4 ms)*<br>/ **`23.78x`** *(179.6 ms)* | **`4.95x`** *(20.2%)*<br>/ **`3.00x`** *(33.4%)* | **`12.74x`**<br>/ **`6.72x`** | **`56.9 s` / `2m 31s`**<br>Thermal `nominal → nominal` |
| **Galaxy S23 Ultra**<sup>†</sup><br>*(Android 2023 Flagship)* | Snapdragon 8 Gen 2<br>Android 16 · `12 GB` | **`50.21x`** *(89.2 ms)*<br>/ **`23.79x`** *(173.6 ms)* | **`4.51x`** *(22.2%)*<br>/ **`2.94x`** *(34.0%)* | **`11.84x`**<br>/ **`6.17x`** | **`71.7 s` / `2m 31s`**<br>60-min soak `< 33°C` (§③) |
| **Galaxy A35 5G**<br>*(Android Mid-Range)* | Exynos 1380 (`4×A78+4×A55`)<br>Android 14 · `6 GB` | **`29.32x`** *(148.7 ms)*<br>/ **`15.11x`** *(278.1 ms)* | **`3.37x`** *(29.7%)*<br>/ **`2.24x`** *(44.6%)* | **`7.54x`**<br>/ **`3.94x`** | **`2m 03s` / `3m 58s`**<br>Thermal `none → light` |
| **Galaxy A15 5G**<br>*(Android 4 GB Budget)* | Dimensity 6100+ (`2×A76+6×A55`)<br>Android 14 · **`4 GB`** | **`16.52x`** *(283.3 ms)*<br>/ **`7.59x`** *(566.0 ms)* | **`2.30x`** *(43.4%)*<br>/ **`1.65x`** *(60.5%)* | **`4.08x`**<br>/ **`2.24x`** | **`3m 38s` / `7m 54s`**<br>Thermal `none → none` |
| **Galaxy Note 8**<br>*(2017 Legacy ARMv8.0-A)* | Exynos 8895 (`4×M2+4×A53`)<br>Android 9 · `6 GB` | **`10.15x`** *(465.9 ms)*<br>/ **`4.75x`** *(888.1 ms)* | **`1.66x`** *(60.2%)*<br>/ — *(Base rec. live)* | **`2.27x`**<br>/ — *(1.0s `3.09x`)* | **`5m 55s` / `12m 38s`**<br>Battery `29.3 → 33.2°C` |

*<sup>*</sup> Thermal states reflect OS thermal indicators before and after the full 4-pack workload (~`1.9 hours` of cumulative audio processed per device: iOS `ProcessInfo.thermalState`, Android `PowerManager` thermal status or battery sensor); intermediate packs (`Base Full` / `Pro Lite`) show consistent `4T` batch scaling across all devices (`iPhone 17 Pro` `65.65x / 41.92x`, `Galaxy S26 Ultra` `56.72x / 39.39x` [first-pack `Base Lite 57.05x` includes initial DVFS clock ramp-up], `Galaxy A35 5G` `26.54x / 19.11x`, `Galaxy A15 5G` `14.97x / 9.59x`, `Galaxy Note 8` `7.86x / 6.11x`). <sup>†</sup> `Galaxy S23 Ultra` batch speeds here reflect the shared 50-utterance probe (mean `5.69 s`) for direct parity with the other 8 devices, differing slightly from Table ①'s 3,000-utterance `eval_clean` run (mean `3.17 s`: `49.91x / 25.44x`).*

* **Key Multi-Generation & Cross-Platform Takeaways**:
  - **Single-Core Efficiency & Real-Time `Pro Full` on 4 GB Budget Hardware**: Even on a single performance core (`1T`), current flagships reach `35.1–48.6x` (`Base Lite`) and `14.1–19.5x RT` (`Pro Full`), while the 4 GB budget `Galaxy A15 5G` (`Cortex-A76 2.2 GHz`) reaches `15.61x / 6.83x RT` and sustains `0.16s` `Pro Full` live streaming (`1.65x RT`) with zero thermal throttling.
  - **2017 Pure ARMv8.0-A Compatibility & Low-Power Core Lower Bound (`Galaxy Note 8`)**: On Android 9 (API 28) hardware lacking modern INT8 extensions, both the demo app (cold init `965.4 ms`) and all four packs ran with **`0`** `SIGILL` faults or crashes *(on legacy devices, `Base` is recommended for live captions and `Pro` for offline file transcription)*, while isolated in-order **`Cortex-A53` (`1.69 GHz`)** cores exceeded real time at **`1.33x` (`1T Base Lite`)** and **`2.79x / 1.38x RT` (`4T Base Lite / Pro Full`)**.
  - **100% iOS ↔ Android Parity & Consistent Memory Ceiling**: All 9 devices matched **100% character-for-character** on sample transcriptions and **`50/50 (100%)`** across all 4 streaming cadences. Memory stayed aligned with Table ① (`PSS 189.1–377.8 MiB`): clean-load iOS `phys_footprint` (`184.6–192.8 / 345.1–350.2 MiB`), whole-app `VmRSS` on 4 GB `Galaxy A15 5G` (`224.0 / 367.9 MiB`), and native CLI Peak `VmHWM` on `Note 8` (`291.8 / 496.1 MiB`, within `+5.1 to +5.9 MiB` of `S23 Ultra`).

---

### 2.8. Result Interpretation and Known Limitations

* **Model Scope & Distribution Conditions**:
  - Whisper and SenseVoice are general-purpose multilingual models, and sherpa-onnx was trained on a single Korean corpus; this benchmark compares models strictly from a **Korean speech processing** perspective.
  - While the 7 validation corpora (9,900 utterances) and Section 2.5 broadcast 1,200 clips represent **domain-matched unseen validation holdouts strictly excluded from training**, generalization to real-world multi-topic web videos is reflected in the unseen `YouTube 200` holdout (**Pro 4.81% / Base 5.34%** vs. Whisper large-v3 3.97%).
* **Tier Selection & Vertical Domain Lexicons**:
  - **`SNAP-STT Base`** is suited for on-device and high-density server deployments prioritizing minimal RAM and per-core throughput (`1T 50.6x · 8T 133.6x RT`, ARM64 `S23 Ultra 46.9–49.9x RT`), while **`SNAP-STT Pro`** targets deployments requiring higher accuracy across substitutions (`S 2.51%`), far-field meetings (`4.50%`), noisy field audio (`2.37%`), and 8 kHz telephony (`4.92% / 7.32%`).
  - Because all scores were measured with the default general lexicon alone, enabling **11 vertical domain lexicons** (medical, finance, legal, IT, etc.) or runtime user vocabulary can further reduce proper-noun substitutions in production.
* **Known Limitations**:
  - Continuous speech purely in foreign languages without Korean context is outside the engine's scope.
  - Heavy multi-speaker overlapped speech, strong regional dialects, and newly coined or rare foreign proper nouns absent from lexicons can increase error rates.
  - Mobile ARM64 benchmarks (Section 2.7) cover 5 Android smartphones (2026 flagship, mid-range, 4 GB budget, and 2017 legacy ARMv8.0-A) and 4 Apple iOS/iPadOS devices; separate on-hardware verification is still required for embedded Linux ARM64 boards (such as Raspberry Pi and Linux-capable Arduino boards).

---

## 3. Korean Inverse Text Normalization (ITN) and Formatting Controls

In Korean transcription, Inverse Text Normalization (ITN)—converting spoken Hangul numbers, units, loanwords, and identifiers into domain-appropriate digits, English, and symbols—directly shapes usability.  
SNAP-STT pairs **lightweight SLM morphological/contextual gating** with **deterministic C++ rule post-processing**, shielding non-numeric homophones (`'일일'`, `'이번'`, `'오일'`, `'사위'`, etc.) from false numeric conversion—on our internal ITN benchmark (`15,500` utterances total: `10,000` real-text, `3,000` non-numeric negative, and `2,500` rare-format gold), achieving **99.53% non-numeric false-positive suppression** on the `1,500`-utterance negative test split (`7` false conversions; `25/25` curated homophone traps) and **100% phonetic round-trip consistency** across all `10,000` real-text utterances:

| Category | Available Options | Spoken Input & Output Examples |
| :--- | :--- | :--- |
| **Currency &<br>Large Numbers** | Mixed 만/억/조 (default)<br>Accounting commas · Raw digits | `"삼천오백만 원"` → **3,500만원**<br>/ **35,000,000원** / **35000000원** |
| **Native Counters**<br>*(≤ 20)* | Preserve Hangul (default)<br>Convert to digits | `"사과 두 개"` → **사과 두 개**<br>/ **사과 2개** |
| **Percentages &<br>Units** | International symbols (default)<br>Standard Hangul · Spoken short | `"오십 퍼센트, 십오 센티"` → **50%, 15cm**<br>/ **50퍼센트, 15센티미터** / **50%, 15센티** |
| **Range · Phone ·<br>Symbols** | Preserve range wording (`에서`·`한두`)<br>Numeric & symbols (`~`, `-`) | `"한두 개, 삼에서 오 프로, 공일공 일이삼사 오육칠팔"`<br>→ **한두 개, 3에서 5%, 010 1234 5678** / **1~2개, 3~5%, 010-1234-5678** |
| **Loanwords ·<br>Brands · `K-`** | Mixed Hangul-English default<br>Prefer English spelling | `"오픈에이아이, 케이 에이아이"`<br>→ **오픈AI, K-AI** / **OpenAI, K-AI** |
| **Punctuation &<br>Homophones** | Auto punctuation (`.`, `?`, `,`)<br>Particle (`에→의`) · Homophones | Suppresses false periods after connective phrases (`'~을 통해'`) &<br>contextual orthography (`결재/결제`, etc.) |
| **Self-Repair /<br>Disfluency *(Opt.)*** | Verbatim (default `OFF`)<br>Automatic self-repair cleanup (`ON`) | `"대출 등에 대출 등을 통해"`<br>→ **대출 등을 통해** *(instant toggle)* |
| **Output Style**<br>*(3 Modes)* | ① Verbatim / ② Colloquial (default)<br>/ ③ Formal written | Natural speech (`"근데"`, `"같애"`) vs.<br>formal style (`"그런데"`, `"같아"`) |

* **Self-Repair & Disfluency Cleanup (`SNAP_ITN_OPT_CLEAN_DISFLUENCY`, Optional)**: An optional module that combines contextual and acoustic cues to clean up on-the-fly self-repairs, repeated speech, and hesitation fillers (`"어"`, `"음"`, `"그"`, etc.). It leaves default Verbatim transcription (`OFF`) untouched; when enabled (`ON`), it reduces intended-reference Norm CER on real `KsponSpeech` self-repair utterances (`239` utts) from **`12.36% → 10.82%`** for `Base` (`ΔED -96` chars, **`-246`** insertions; `ΔED` = edit-distance change vs. intended transcript) and **`12.18% → 10.74%`** for `Pro` (`ΔED -90` chars, **`-236`** insertions; includes removal of unmarked hesitation fillers) while leaving **`99.38%`** of 100,000 fluent sentences unchanged, and also handles streaming self-repairs occurring after a brief pause.

All display options switch **instantaneously without re-running acoustic inference**:

* **Broadcast & Video Captions**: Mixed Korean 만/억 numbers + Hangul counters + auto punctuation + standard colloquial style
* **Finance & Commerce**: Accounting commas (`35,000,000원`) + numeric counters (`2개`) + range/identifier symbols (`~`, `-`)
* **IT & Engineering Meetings**: English loanword/acronym preference (`OpenAI API`) + version/unit symbols (`v2.1`, `GB`)
* **Official Minutes · Legal & Public**: Formal written style + particle/homophone correction + legal clause (`제1조 2항`) formatting

---

## 4. Efficient C/C++ Native SDK and Package Design

The engine runs via a single standard C header (C-ABI) and native shared library without external scripting runtimes, integrating directly into **C, C++, Rust, C#, Python, Go, and Java**:

* **Supported Platforms & Dual-Track Runtime**: Officially provides **Windows x64 (`snap_stt.dll`)**, **Linux x64 (`libsnap_stt.so`)**, and **Android `arm64-v8a` (`libsnap_stt.so 2.99 MiB` + `libsnap_stt_jni.so 0.22 MiB` / Android AAR `1.44 MiB`, 16 KiB page-aligned, `0 B` external AI runtime)**, while the identical C++20 core engine (`libsnap_stt.a 2.72 MiB`) has **completed real-hardware verification on iOS/iPadOS `arm64`** with official iOS SDK packaging scheduled for sequential release (x86-64 AVX2 recommended; see Section 2.7 for dual-track runtime guidance and Section 5 for iOS SDK and Linux ARM64 plans). Audio inputs accept **16 kHz Mono 16-bit PCM buffers and standard WAV files** (8 kHz telephony audio is resampled to 16 kHz by the caller before input).
* **Batch APIs & Bounded-Latency Continuous Streaming**: Returns segment timestamps (`start_sec` / `end_sec`), N-Best scores, and Partial/Final states alongside text, with built-in Korean clause-ending commit logic preventing latency accumulation over long sessions (see Section 2.4).
* **Drop-In Single-File `.spak` Tiers & Multi-Channel Memory Sharing**: All models, lexicons, and per-pack runtime parameters ship inside a single file (`snap_stt_ko_base_v2.2.0.spak` / `snap_stt_ko_pro_v2.2.0.spak`), enabling tier switching without code changes. Likewise, the single Android `arm64-v8a` SDK switches between **Mobile Lite packs** and **Full-Feature packs** with no code changes *(sizes and RAM in Sections 1.1 & 2.7)*. Multiple streaming sessions (`snap_stt_stream_create`) attached to a single engine instance share neural weights (adding lightweight per-stream audio buffers), and across multi-worker server processes read-only resources inside `.spak` share OS `mmap` page cache (deploying independent 1–2 Thread worker instances is recommended on x64 servers).
* **11 Vertical Domain Lexicons & User Vocabulary**: Toggles **11 domain lexicons**—**(1) Persons, (2) Domestic Locations/Addresses, (3) Global Locations/Countries, (4) Organizations/Corporations, (5) Web/Platforms, (6) Medical/Bio, (7) Food/Lifestyle, (8) IT/Electronics/Mobility, (9) Sports, (10) Culture/Media, and (11) Finance/Economy/Law**—ON/OFF at runtime without reloading files, alongside dynamic user word registration.
* **Built-In Shared-Encoder Speaker Diarization & Enrollment**: Both `Base` and `Pro` provide online speaker diarization and enrollment directly on the shared acoustic encoder without loading a separate speaker model *(Unseen 3-domain speaker verification EER [`176` speakers, same-environment per-domain]: Studio `30` spks `Base 3.33% / Pro 4.67%`, Same-Room Meeting `103` spks `5.84% / 6.53%`, 8 kHz Telephony `43` spks `6.44% / 6.82%` — pooled 3-domain EER including cross-domain pairs `Base` **2.59%** / `Pro` **2.77%**; Android ARM64 Full-Feature packs deliver PC-equivalent enrollment and matching parity)*.

---

## 5. Summary and Future Direction

Compact on-device speech recognition models have typically trailed large server-scale models in transcription accuracy. By unifying a reverse stepwise Conformer acoustic encoder (`SNAP G2P`), lightweight SLM context verification, and deterministic rule ITN inside a single C++20 native SDK, **SNAP-STT** provides a **2-Tier Korean CPU lineup** that records lower average error rates than a 1.55B-parameter multilingual baseline across 7 Korean validation corpora and broadcast TV holdout (while `Whisper large-v3` remains ahead on close-talk studio/scripted sets and the unseen YouTube 200 holdout):

* **SNAP-STT Base** *(Lightweight · High-Density Standard Tier)*: Records **4.47% Norm CER** across 7 validation corpora (9,900 utterances), **5.88%** on broadcast TV holdout, **5.34%** on unseen YouTube 200, **4.60%** across 2,000 real-world noise mixes, **4.93% at controlled SNR 15 dB / 8.89% at 10 dB / 18.61% at 5 dB**, and **7.02% (call-center) / 12.73% (low-quality general)** on 8 kHz telephony. Pure x64 CPU throughput reaches **50.6x RT (1T) · 133.6x RT (8T)**.
* **SNAP-STT Pro** *(Higher-Accuracy CPU Tier)*: Records **3.93% Norm CER** across the same 9,900 utterances (`-39.4%` relative to Whisper large-v3, with lower Substitution rate at `2.51%` vs. `2.72%`), **4.62%** on broadcast TV holdout, **4.81%** on unseen YouTube 200, **2.37%** across 2,000 real-world noise mixes, **4.04% at controlled SNR 10 dB / 9.37% at 5 dB**, and **4.92% (call-center) / 7.32% (low-quality general)** on 8 kHz telephony. Pure x64 CPU throughput reaches **25.9x RT (1T) · 79.0x RT (8T)**.
* **Mobile On-Device Real-Hardware Verification (Android · iOS ARM64, Pure CPU)**: Powered by our standalone lightweight C++20 runtime across all four encrypted `.spak v3` packs, evaluation confirmed **PC-equivalent accuracy transfer** (`Galaxy S23 Ultra` 3,000 utts: `Base Full 6.33% · Pro Full 5.87%`, `99.73–99.79%` x64↔ARM64 character agreement) and 60-minute unplugged background soak stability (`Pro Full mmap`: `-11%/h` battery, `32.4°C` peak, zero net RAM growth). Scaling across **9 physical devices—4 iOS/iPadOS and 5 Android smartphones (flagships down to 4 GB budget `Galaxy A15 5G` and 2017 legacy `Galaxy Note 8`)**—verified 100% cross-platform transcript/streaming parity, real-time `Pro Full` streaming (`1.65x RT`) on 4 GB budget hardware, and zero-error execution on 2017 pure ARMv8.0-A hardware including isolated `1T Cortex-A53` (`1.33x RT`; details in Section 2.7).

In particular, the compact memory/package footprint and real-hardware `Cortex-A53` and budget `Cortex-A76` core baselines verified on our standalone lightweight C++20 runtime (Sections 1.1 & 2.7) fit not only PCs, servers, and smartphones (Android & iOS), but also **1–2 GB+ RAM embedded Linux boards such as Raspberry Pi (Pi 4/5) and Linux-capable Arduino boards (Portenta X8, UNO Q, etc.)** for utterance-level recognition *(embedded Linux ARM64 on-hardware verification planned)*. This indicates that on-device Korean speech recognition can extend beyond servers, call centers, and meeting minutes into **mobile apps, robots, kiosks, smart toys, and compact consumer electronics**.

Building on these results, future development focuses on three directions:

1. **Domain-Specialized Derivative Models**: Expanding vertical derivative models trained specifically for the acoustic conditions and specialized vocabularies of call centers, meetings, healthcare, finance, and industrial sites.
2. **Higher-Accuracy Tier (`SNAP-STT Ultimate`)**: Developing a larger `Ultimate` tier targeting higher Korean recognition accuracy than `SNAP-STT Pro` for broadcast, official transcription, and high-accuracy captioning workloads.
3. **On-Device SDK Distribution Expansion (Official iOS SDK · Embedded Linux ARM64) & Dedicated Applications**: Following official Windows/Linux x64 and Android `arm64-v8a` SDKs and real-hardware core engine verification on iOS/iPadOS `arm64`, expanding distribution to **official iOS SDK packages and embedded Linux ARM64 (e.g., Raspberry Pi)** alongside dedicated applications such as live meeting notes and dictation tools.

---

* **Data Attribution**: AI-Hub (NIA) · National Institute of Korean Language (NIKL) Modu Corpus (`데이터 출처: AI-Hub · 국립국어원 모두의 말뭉치`)
* **Publisher**: **SnapAI Inc. (주식회사 스냅파이)** · [https://snap.ai.kr](https://snap.ai.kr) · [contact@snap.ai.kr](mailto:contact@snap.ai.kr)
