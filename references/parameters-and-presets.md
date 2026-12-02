# AudioCleaner Parameters, Delivery Profiles & Preflight Reference

This reference documents objective engineering targets for **speech denoising, room dereverberation, vocal isolation, and broadcast LUFS loudness normalization** aligned with [AudioCleaner Methodology](https://audiocleaner.io/methodology).

## 1. Core Specification Table

| Parameter | Target Value | Why It Matters |
| :--- | :---: | :--- |
| **Podcast Loudness (Mono)** | `-19 LUFS (+/- 1 LU)` | Apple Podcasts & NPR standard for mono spoken word |
| **Podcast / YouTube (Stereo)** | `-16 to -14 LUFS` | Spotify, Apple Podcasts stereo, and YouTube target |
| **True Peak Ceiling** | `<= -1.0 dBTP` | Prevents inter-sample clipping after AAC/Opus transcoding |
| **Noise Floor (Post-Clean)** | `<= -55 dBFS` | Clean silence between breaths without unnatural gating |
| **Sample Rate (Video/Podcast)** | `48,000 Hz` | Matches camera and NLE timelines without resampling drift |
| **High-Pass Rumble Filter** | `70–85 Hz @ 18 dB/oct` | Removes desk thumps and AC sub-bass without thinning male vocals |

## 2. Preflight Inspection Command

Run this read-only command locally to measure baseline asset properties before processing:

```bash
ffmpeg -hide_banner -i "$1" -af "ebur128=peak=true" -f null - 2>&1 | tail -n 16
```

## 3. Recommended Delivery Profiles

### Profile A: Interactive Web & Mobile Delivery
- **Priority**: Fast first-frame load, universal browser compatibility (Chrome, Safari, Firefox, iOS), compact file size.
- **Guidance**: Enforce standard sRGB / `yuv420p` / UTF-8 / `viewBox` invariants and verify output size before publishing.

### Profile B: Studio / Editing Master
- **Priority**: Zero generation loss for downstream work in Figma, Blender, Premiere Pro, DaVinci Resolve, or print labs.
- **Guidance**: Export lossless or high-bit-depth intermediates (WAV (48 kHz / 24-bit PCM)) and defer lossy web compression to the very last pipeline stage.

### Profile C: Automated Batch Pipeline
- **Priority**: Reproducibility across 10–100+ files with deterministic naming and zero manual spot-fixing.
- **Guidance**: Validate every file with a preflight script, log pass/fail metrics to JSON, and quarantine outliers for manual inspection via [AudioCleaner](https://audiocleaner.io).
