# 7 Silikon Kuhu TTS v2.5 — Latency & Concurrency Benchmark

> **Proprietary Benchmark & Evaluation Repository — All Rights Reserved © 2026 7 Silikon.**
> Model weights, training code, voice-clone `.pt` states, and inference engine source are **closed-source and NOT included** in this repository. Only measured benchmark results, machine-readable CSV/JSON logs, charts, and documentation are published here.

## Official Publications & Cross-Links

| Platform | Resource | Link |
|---|---|---|
| **Zenodo Technical Report** | Permanent citable PDF report (**8 pages**, v2.5 + Multi-Engine) — [Direct PDF](Kuhu-TTS-v2.5-Technical-Report.pdf) | [doi.org/10.5281/zenodo.25733367](https://doi.org/10.5281/zenodo.25733367) |
| **Official Blog (v2.5)** | Full end-to-end comparison report (v1 vs v2.0 vs v2.5 vs 11 engines) | [7silikon.com/blogs/kuhu-tts-v2-5-latency-concurrency-benchmark-report](https://7silikon.com/blogs/kuhu-tts-v2-5-latency-concurrency-benchmark-report) |
| **Multi-Engine Deep-Dive** | 72 simultaneous TTS streams on one M1 Pro (GPU + ANE + CPU) | [7silikon.com/blogs/running-72-parallel-tts-streams-apple-m1-pro-gpu-ane-cpu](https://7silikon.com/blogs/running-72-parallel-tts-streams-apple-m1-pro-gpu-ane-cpu) |
| **Hugging Face Model Card** | Evaluation card, tables, charts & metadata | [huggingface.co/7silikon/kuhu-tts-v2.5](https://huggingface.co/7silikon/kuhu-tts-v2.5) |
| **Hugging Face Dataset** | Public verification dataset card | [huggingface.co/datasets/7silikon/kuhu-tts-v2.5-benchmark](https://huggingface.co/datasets/7silikon/kuhu-tts-v2.5-benchmark) |
| **Hugging Face Space** | Interactive benchmark dashboard | [huggingface.co/spaces/7silikon/kuhu-tts-v2.5-benchmark](https://huggingface.co/spaces/7silikon/kuhu-tts-v2.5-benchmark) |
| **Machine-Readable JSON** | Hosted on 7 Silikon R2 CDN | [kuhu-tts-v2.5-benchmark.json](https://7silikon.com/api/public-media/benchmarks/kuhu-tts-v2.5-benchmark.json) |
| **Live AI Voice Agents** | Full AI calling pipeline (STT + LLM + Kuhu TTS + dashboard), starting ₹0.50/min* (*number rental separate; TTS API at GPU scale) | [7silikon.com/ai-voice-agents](https://7silikon.com/ai-voice-agents) |

![Kuhu TTS v2.5 vs v2.0, v1 & 11 Indian/Global TTS Engines](charts/kuhu-v2.5-end-to-end-comparison.png)

## Headline Results (`kuhu-mlx-clean-20261229-042745`)

Measured on **one Apple M1 Pro laptop** (`MacBookPro18,1`, 16-core Metal GPU, 32 GB unified memory, AC Power, `git 5d96db7`, **zero H100 GPUs**, **zero output caching** `cache=0/144`):

| Metric | P50 | P90 | P95 | Min | Max | Notes |
|---|---:|---:|---:|---:|---:|---|
| **GPU 1st Frame** | **6.96 ms** | **7.52 ms** | 7.89 ms | 6.52 ms | 9.80 ms | Pure MLX Metal synthesis (`−28%` vs v2.0) |
| **1st PCM TTFB (HTTP)** | **11.72 ms** | **12.40 ms** | 13.11 ms | 11.29 ms | 17.37 ms | Incl. `2.5 ms` idle grace for batching |
| **Starting Silence** | **10.0 ms** | **10.0 ms** | **10.0 ms** | 10.0 ms | 20.0 ms | Click-free `10 ms` pre-roll + `2 ms` fade-in |
| **1st Audible (−40 dBFS)** | **21.72 ms** | **22.52 ms** | 23.57 ms | 21.29 ms | **31.95 ms** | Full HTTP + pre-roll + strict `−40 dBFS` gate |
| **Real-Time Speed (RTF)** | **0.0749 (13.4×)** | 0.0778 | — | — | 0.0894 | `~13.4×` faster than real-time |
| **Outliers (`aud > 80 ms`)** | **0 / 144** | — | — | — | — | **All 6/6 studio voices clean** |

## Version Evolution: v1 → v2.0 → v2.5

| Metric | v1 (Dec 24) | v2.0 (Dec 27) | v2.5 (Dec 29) | v2.0 → v2.5 |
|---|---:|---:|---:|---|
| GPU 1st Frame P50 (B=1) | 11.7 ms | 9.67 ms *(fused)* | **6.96 ms** | **−28%** |
| Amit FP32 1st Frame P50 | N/A | 16.3 ms | **6.96 ms** | **−57%** |
| B=30 Mixed GPU P90 (Uncached) | N/A | 123.8 ms | **71.7 ms** | **−42%** |
| B=30 Mixed Audible P90 (Uncached) | 207.2 ms | 202.7 ms | **120.94 ms** | **−40%** |
| Max Safe HTTP Concurrency (Uncached) | B=30 | B=30 mixed | **C=48** *(cliff 48→49)* | **New verified ceiling** |

![Kuhu TTS v2.5 Concurrency Cliff & Speedup](charts/kuhu-v2.5-concurrency-cliff.png)

## All 6 Studio Voices (`0 / 144` Outliers) & Character-Length Scaling

![Kuhu TTS v2.5 Voice Hygiene & 5-Tier Scaling](charts/kuhu-v2.5-voices-and-scaling.png)

## Dual-Engine & Tri-Engine Apple Silicon Study (`MLX GPU` + `CoreML 16-Core ANE` + `CPU AMX`)

![72 Simultaneous TTS Streams on One Apple M1 Pro (GPU + ANE + CPU)](charts/kuhu-v2.5-multi-engine-silicon.png)

Beyond single-engine MLX Metal GPU (**C=48** baseline; **C=56** peak in quiet Terminal run `tri-engine-max-20261229-060142` at `198.7 ms` Aud90, `188.3 ms` PCM90, `RTF90 0.900`), we exported the complete 3-stage Kuhu TTS v2.5 pipeline (`FlowLM 75.52M` + `FlowNet 9.76M` + `Mimi Audio Decoder 10.27M` → real 1,920-sample 24 kHz audio) to **CoreML FP16 (`CPU_AND_NE`)** across static batches `B=1, 8, 16, 24`.

| Configuration (Run ID) | GPU | ANE | CPU Proxy* | Total | GPU Aud90 | ANE P50 / RTF90 | CPU RTF90* | Status |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| **GPU Solo Peak** (`060142`) | 56 | — | — | **56** | 198.7 ms (`RTF 0.900`) | — | — | PASS (Peak Solo) |
| **ANE Solo B=1** (`061320`, full) | — | 1 | — | 1 | — | 8.07 ms / 0.103 (`9.7×`) | — | PASS |
| **ANE Solo B=8** (`061320`, full) | — | 8 | — | 8 | — | 25.59 ms / 0.321 (`3.1×`) | — | PASS |
| **ANE Solo B=16** (`061320`, full) | — | 16 | — | 16 | — | 43.55 ms / 0.547 (`1.8×`) | — | PASS |
| **ANE Solo B=24** (`061320`, full) | — | 24 | — | 24 | — | 62.52 ms / 0.784 (`1.3×`) | — | PASS |
| **Hybrid 48+8** (`054310`, core) | 48 | 8 *(no Mimi)* | — | 56 | 171.6 ms (`−3.1%`) | 15.04 ms / 0.210 | — | PASS |
| **DUAL 40** (`061320`, full) | 32 | 8 *(full)* | — | 40 | 128.3 ms | 25.70 ms / 0.352 | — | PASS |
| **DUAL 48** (`061320`, full) | 32 | 16 *(full)* | — | 48 | 124.2 ms | 43.58 ms / 0.594 | — | PASS |
| **DUAL 56** (`061320`, full) | 32 | 24 *(full)* | — | **56** | 130.4 ms | 62.58 ms / 0.861 | — | PASS |
| **TRI 60** (`061320`, full) | 32 | 24 *(full)* | 4* | 60 | 123.8 ms | 62.47 ms / 0.859 | 0.276* | PASS |
| **TRI 64** (`061320`, full) | 32 | 24 *(full)* | 8* | 64 | 127.9 ms | 62.76 ms / 0.861 | 0.288* | PASS |
| **TRI 68** (`061320`, full) | 32 | 24 *(full)* | 12* | 68 | 127.1 ms | 62.61 ms / 0.859 | 0.293* | PASS |
| **TRI 72** (`061320`, full) | **32** | **24 *(full)*** | **16*** | **72** | **132.8 ms** *(+1.8% vs D56)* | **62.71 ms / 0.856** | **0.287*** | **PASS** |

*Honest scope:* GPU rows are full end-to-end HTTP streaming on unseen Hindi prompts (`cache=OFF`). ANE rows measure complete 3-stage per-frame step latency (`80 ms` frame; full text-to-WAV ANE first-syllable measurement is pending). CPU rows represent a 6-layer AMX/Accelerate FFN proxy only (not full Transformer attention + Mimi). Dynamic auto-routing (`DualEngineRouter`) is a standalone prototype not yet active in live production serving. At `TRI 72`, ANE B=24 shifted only `+0.19 ms` vs. solo (`62.52 → 62.71 ms`), and GPU Aud90 shifted `+3.5%` vs. DUAL 40 (`+1.8%` vs. DUAL 56).

## Repository Layout

```text
├── README.md
├── LICENSE                              # All Rights Reserved © 2026 7 Silikon
├── REPORT.md                            # Full markdown benchmark report
├── charts/
│   ├── kuhu-v2.5-end-to-end-comparison.png
│   ├── kuhu-v2.5-concurrency-cliff.png
│   ├── kuhu-v2.5-voices-and-scaling.png
│   └── kuhu-v2.5-multi-engine-silicon.png
└── data/
    ├── kuhu-tts-v2.5-benchmark.json     # Unified benchmark summary + protocol notes
    ├── detailed-leaderboard.csv         # 59-column statistical leaderboard
    ├── dataset-manifest.csv             # Per-clip metadata for all 144 unseen Hindi prompts
    ├── tier-latency-table.csv           # 5-tier character-length scaling (26c/5w → 308c/62w)
    ├── concurrency-curve.csv            # Binary-search concurrency cliff (C=1 → 56)
    ├── tri-engine-max-results.json      # Full 3-stage ANE + DUAL/TRI up to 72 (061320)
    ├── gpu-solo-56-results.json         # Quiet-Terminal GPU solo C=32→64 peak (060142)
    ├── hybrid-ane-gpu-results.json      # Hybrid 48 GPU + 8 ANE core run (054310)
    ├── leaderboard.csv
    ├── metadata.json
    ├── detailed-summary.json
    ├── tier-results.json
    ├── concurrency-results.json
    └── results.json
```

## Methodology & Honest Scope Notes

- **Self-reported benchmark** by **7 Silikon** on a local Apple M1 Pro (`MacBookPro18,1`, 32 GB, AC Power).
- **Zero output cache hits (`0/144`)**, `dsp=OFF`, `trim_onset=ON` (`2 ms` window / `4 ms` sustained `260 RMS / 900 peak`, `10 ms` pre-roll + `2 ms` raised-cosine fade-in, single-frame fake-puff guard), `idle_grace_ms=2.5`, `burst_coalesce_ms=18.0`.
- **Audibility definition:** 10 ms RMS > `−40 dBFS` (`~328 RMS`) inferred playback from streamed PCM.
- **Cloud comparison scope:** Competing cloud API numbers (Murf, ElevenLabs, Cartesia, Twenty2, Smallest.ai, Gnani, Sarvam, Fish Audio, OpenAI) are quoted from published Nov 2026 Delhi benchmarks (`twentytwo.in`), which include public WAN round-trip time and report P50 only.
- **Concurrency thresholds:** 2 sustained barrier-synchronized waves per level (`cache=OFF`), auto-stop if `Audible P90 > 250 ms`, `PCM TTFB P90 > 200 ms`, `RTF P90 > 0.95`, or `errors > 0`. Binary-search refined exact cliff: **`C=48 PASS → C=49 STOP`**.

## License

**Proprietary — All Rights Reserved © 2026 7 Silikon.**
See [`LICENSE`](./LICENSE) and [7silikon.com/terms](https://7silikon.com/terms). No open-source, commercial reuse, redistribution, or model training/distillation license is granted.
