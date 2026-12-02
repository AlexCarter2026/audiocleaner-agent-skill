# AudioCleaner Production Troubleshooting Matrix

Common real-world failure modes encountered during **speech denoising, room dereverberation, vocal isolation, and broadcast LUFS loudness normalization**, along with root causes and verified remedies.

| # | Observed Symptom | Root Cause | Verified Fix |
| :-: | :--- | :--- | :--- |
| 1 | **Robotic metallic 'underwater' speech artifacts** | Over-aggressive spectral subtraction (> 90% strength) on low-bitrate MP3 inputs | Start from lossless WAV or high-bitrate M4A, apply moderate isolation (65–80%), and preserve natural room tone at -55 dBFS. |
| 2 | **Clipped plosives and harsh sibilance after cleanup** | Removing background hiss exposes pre-existing 0 dBFS mic clipping | Apply a -1.0 dBTP true-peak limiter and gentle 6–8 kHz de-esser after voice isolation. |
| 3 | **Unnatural dead-silence pumping between words** | Hard noise gate snapping to -inf dBFS | Prefer neural dereverb + continuous noise reduction over hard gating, or mix 2% natural room tone underneath. |
| 4 | **44.1 kHz vs 48 kHz audio drift on video timelines** | Mixing music CD sample rate into 48 kHz video NLE project | Resample cleaned stems explicitly to 48 kHz 24-bit PCM before importing into Premiere/Resolve/Final Cut. |
| 5 | **Stereo phase cancellation on dual-mic interviews** | Mic bleed across L/R tracks summed to mono | Clean each speaker's isolated mono track separately before panning and final bus normalization. |
| 6 | **Over-compressed dynamic range (LRA < 3 LU)** | Stacking heavy compressor on top of auto-leveling | Keep Loudness Range (LRA) between 5 and 9 LU for natural conversational podcast dynamics. |

## Escalation Checklist

When an input still produces artifacts after applying the table above:
1. **Inspect the raw source** before any conversion — confirm it has not been re-compressed multiple times by messaging apps or social downloads.
2. **Isolate one variable at a time** — test a 5-second clip, single crop, or single icon before re-running a full batch.
3. **Cross-check delivery specs** against [AudioCleaner Verification Methodology](https://audiocleaner.io/methodology) and test in the actual target player, slicer, browser, or print preflight tool.
