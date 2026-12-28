# 7 Silikon TTS Benchmark Report (kuhu-mlx-clean-20261229-042745)

- **Timestamp (UTC):** 2026-12-28T22:58:27.586911+00:00
- **Hardware:** MacBookPro18,1 (32.0 GB RAM) · macOS 27.2.1 · Python 3.11.17
- **Git Commit:** `5d96db7` · **Power:** Now drawing from 'AC Power'
- **Protocol:** concurrency=1 · output_cache=OFF (hits=0) · dsp=OFF · trim_onset=ON (4ms sustained) · lang=hi · n=144

## Pooled Summary (All Voices)

| Metric | P50 | P90 | P95 | P99 | Min | Max |
|---|---|---|---|---|---|---|
| First GPU Frame (ms) | 6.96 | 7.52 | 7.89 | 8.96 | 6.52 | 9.8 |
| First PCM TTFB (ms) | 11.72 | 12.4 | 13.11 | 15.96 | 11.29 | 17.37 |
| Server Overhead (ms) | 4.78 | 4.88 | 4.93 | 7.95 | 4.62 | 10.21 |
| Starting Silence (ms) | 10.0 | 10.0 | 10.0 | 20.0 | 10.0 | 20.0 |
| First Audible -40dBFS (ms) | 21.72 | 22.52 | 23.57 | 31.46 | 21.29 | 31.95 |
| Full Stream Gen (ms) | 225.25 | 397.66 | 446.61 | 493.27 | 90.93 | 513.55 |
| Audio Duration (ms) | 2997.0 | 5314.0 | 5966.8 | 6578.32 | 1160.0 | 6852.0 |

- **RTF:** P50 `0.0749` (~13.4x faster than real-time) · P90 `0.0778` · Max `0.0894`
- **Outliers:** sil>=50ms `0` · sil>=80ms `0` · aud>80ms `0`

## Per-Voice Leaderboard (Sorted by First Audible P90)

| Rank | Voice | GPU P50 | PCM P50 | Sil P90 | Aud P50 | Aud P90 | Aud Max | RTF P50 | Sil>=80 | Aud>80 |
|---|---|---|---|---|---|---|---|---|---|---|
| #1 | jashim | 6.92 | 11.74 | 10.0 | 21.74 | 22.3 | 24.83 | 0.0748 | 0 | 0 |
| #2 | pragati | 6.95 | 11.72 | 10.0 | 21.72 | 22.31 | 31.55 | 0.0747 | 0 | 0 |
| #3 | akshay | 6.96 | 11.72 | 10.0 | 21.72 | 22.45 | 23.15 | 0.0749 | 0 | 0 |
| #4 | amit | 6.96 | 11.74 | 10.0 | 21.74 | 22.46 | 31.95 | 0.075 | 0 | 0 |
| #5 | pragya | 6.92 | 11.67 | 10.0 | 21.68 | 22.71 | 31.34 | 0.075 | 0 | 0 |
| #6 | richa | 6.97 | 11.77 | 10.0 | 21.77 | 23.24 | 27.37 | 0.0752 | 0 | 0 |

## Character-Length Latency Curve (Zero Cache)

| Tier | Characters | Audio P50 | GPU FF P50 / P90 | 1st PCM P50 | Sil P90 | 1st Audible P50 / P90 | RTF P50 |
|---|---|---|---|---|---|---|---|
| **T1_~25c_Ack** | **26 chars** | 1.96s | 6.94 / 7.01 ms | 11.67 ms | 10.0 ms | **21.67 / 21.75 ms** | 0.0760 (13.2x) |
| **T2_~40c_Normal** | **38 chars** | 2.54s | 6.91 / 7.07 ms | 11.70 ms | 10.0 ms | **21.70 / 22.30 ms** | 0.0756 (13.2x) |
| **T3_~85c_Confirm** | **85 chars** | 5.32s | 8.07 / 9.23 ms | 13.04 ms | 10.0 ms | **23.04 / 24.10 ms** | 0.0753 (13.3x) |
| **T4_~145c_Hard** | **143 chars** | 10.56s | 10.09 / 10.18 ms | 15.03 ms | 10.0 ms | **25.03 / 25.18 ms** | 0.0768 (13.0x) |
| **T5_~310c_Long** | **308 chars** | 18.69s | 15.27 / 16.96 ms | 20.42 ms | 10.0 ms | **30.42 / 32.24 ms** | 0.0797 (12.6x) |

## Concurrency Stress Curve (Zero Cache · Auto-Stop Threshold)

- **Max Safe Real-Time Concurrency:** `48` concurrent streams
- **Thresholds:** Audible P90 `<= 250 ms` · PCM TTFB P90 `<= 200 ms` · RTF P90 `<= 0.95` · Waves `2` · Errors `= 0`
- **Stop Result:** Stopped at C=56 (aud90>250: aud90=391.4ms, rtf90=0.83)

| Concurrency | OK | GPU P90 | PCM P90 | Aud P50 | Aud P90 | RTF P50 | RTF P90 | Status |
|---|---|---|---|---|---|---|---|---|
| **C=1** | 2/2 | 7.72 ms | 12.49 ms | 22.19 ms | 22.49 ms | 0.0757 | 0.0764 | PASS |
| **C=2** | 4/4 | 19.53 ms | 46.26 ms | 53.32 ms | 63.21 ms | 0.1347 | 0.1496 | PASS |
| **C=4** | 8/8 | 21.35 ms | 48.28 ms | 57.05 ms | 58.28 ms | 0.1452 | 0.1656 | PASS |
| **C=8** | 16/16 | 26.38 ms | 58.85 ms | 64.62 ms | 68.85 ms | 0.1621 | 0.1813 | PASS |
| **C=16** | 32/32 | 44.21 ms | 77.45 ms | 84.75 ms | 87.45 ms | 0.2178 | 0.2508 | PASS |
| **C=24** | 48/48 | 61.55 ms | 96.08 ms | 103.73 ms | 108.46 ms | 0.3055 | 0.3536 | PASS |
| **C=32** | 64/64 | 71.7 ms | 110.94 ms | 112.68 ms | 120.94 ms | 0.3731 | 0.4244 | PASS |
| **C=40** | 80/80 | 97.89 ms | 133.99 ms | 137.57 ms | 144.01 ms | 0.4576 | 0.527 | PASS |
| **C=48** | 96/96 | 117.29 ms | 155.45 ms | 159.67 ms | 165.78 ms | 0.5429 | 0.6146 | PASS |
| **C=49** | 98/98 | 186.06 ms | 227.84 ms | 203.84 ms | 237.84 ms | 0.5823 | 0.677 | STOP (pcm90>200) |
| **C=50** | 100/100 | 285.95 ms | 324.69 ms | 259.83 ms | 334.69 ms | 0.6183 | 0.7346 | STOP (aud90>250) |
| **C=52** | 104/104 | 915.55 ms | 957.2 ms | 568.0 ms | 967.58 ms | 0.6896 | 0.9359 | STOP (aud90>250) |
| **C=56** | 112/112 | 134.09 ms | 381.35 ms | 189.48 ms | 391.45 ms | 0.702 | 0.8279 | STOP (aud90>250) |
