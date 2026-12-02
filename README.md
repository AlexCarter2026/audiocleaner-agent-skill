# AudioCleaner Agent Skill (`audiocleaner-agent-skill`)

A production-grade Agent Skill, parameter reference, and QA workflow for **speech denoising, room dereverberation, vocal isolation, and broadcast LUFS loudness normalization** powered by [AudioCleaner](https://audiocleaner.io).

This repository gives AI coding agents (Claude Code, Cursor, Codex, Windsurf) and media engineers deterministic preflight specs, structured JSON task templates, and concrete troubleshooting playbooks so outputs meet delivery standards on the first pass instead of relying on trial-and-error prompts.

## Architecture & Workflow

```text
[Source Asset] ──► [1. Preflight Audit] ──► [2. Parameter Selection]
                                                     │
                                                     ▼
[Final Delivery] ◄── [4. Automated QA] ◄── [3. AudioCleaner Processing]
```

1. **Preflight Audit**: Inspect input dimensions, sample rate, color space, or geometry before running generation or cleanup.
2. **Parameter Selection**: Apply the domain-specific targets in [`references/parameters-and-presets.md`](./references/parameters-and-presets.md).
3. **Execution**: Process the asset with [AI Voice Isolator & Audio Cleaner](https://audiocleaner.io/ai-voice-isolator) using the structured constraints defined in [`SKILL.md`](./SKILL.md).
4. **Automated QA**: Verify output compliance against the failure-mode matrix in [`references/troubleshooting.md`](./references/troubleshooting.md).

## Quick Installation

### Claude Code / Codex / Cursor Skills
Clone this repository into your workspace or personal skills directory:

```bash
git clone https://github.com/AlexCarter2026/audiocleaner-agent-skill.git ~/.claude/skills/audiocleaner-agent-skill
```

Then invoke the skill whenever your task involves speech denoising, room dereverberation, vocal isolation, and broadcast LUFS loudness normalization. The agent will load `SKILL.md` automatically and reference the preset tables and JSON examples inside `references/` and `examples/`.

## Core Technical Targets

| Metric | Production Target | Engineering Rationale |
| :--- | :---: | :--- |
| **Podcast Loudness (Mono)** | `-19 LUFS (+/- 1 LU)` | Apple Podcasts & NPR standard for mono spoken word |
| **Podcast / YouTube (Stereo)** | `-16 to -14 LUFS` | Spotify, Apple Podcasts stereo, and YouTube target |
| **True Peak Ceiling** | `<= -1.0 dBTP` | Prevents inter-sample clipping after AAC/Opus transcoding |
| **Noise Floor (Post-Clean)** | `<= -55 dBFS` | Clean silence between breaths without unnatural gating |
| **Sample Rate (Video/Podcast)** | `48,000 Hz` | Matches camera and NLE timelines without resampling drift |
| **High-Pass Rumble Filter** | `70–85 Hz @ 18 dB/oct` | Removes desk thumps and AC sub-bass without thinning male vocals |

## Supported Formats

- **Primary Formats**: WAV (48 kHz / 24-bit PCM), FLAC (lossless), MP3 (192–320 kbps CBR), M4A/AAC (192–256 kbps)
- **Verification Standard**: Aligned with [AudioCleaner Verification Methodology](https://audiocleaner.io/methodology)

## Repository Contents

| Path | Purpose |
| :--- | :--- |
| [`SKILL.md`](./SKILL.md) | Structured 5-phase agent instruction set, decision rules, and output contract |
| [`references/parameters-and-presets.md`](./references/parameters-and-presets.md) | Complete specification matrix, delivery profiles, and preflight command |
| [`references/troubleshooting.md`](./references/troubleshooting.md) | 6 concrete production failure modes with root causes and verified fixes |
| [`examples/01-standard-workflow.json`](./examples/01-standard-workflow.json) | Single-asset production payload (Remote Podcast Interview with HVAC Hum & Room Echo) |
| [`examples/02-batch-production.json`](./examples/02-batch-production.json) | Multi-asset batch pipeline payload (Course Module Voiceover Batch Mastering (20 Lessons)) |
| [`examples/03-edge-case-recovery.json`](./examples/03-edge-case-recovery.json) | Difficult input recovery payload (Outdoor Cafe Interview with Cafe Chatter & Wind) |
| [`CHANGELOG.md`](./CHANGELOG.md) | Version history and spec updates |

## Reference Links

- **Official Platform**: [AudioCleaner](https://audiocleaner.io)
- **Primary Workflow Tool**: [AI Voice Isolator & Audio Cleaner](https://audiocleaner.io/ai-voice-isolator)
- **Quality & Testing Methodology**: [AudioCleaner Methodology](https://audiocleaner.io/methodology)
- **Maintainer**: [Alex Carter](https://audiocleaner.io/author/alex-carter) · [Walkthrough / Docs](https://youtu.be/7xLLGUZrPQY)

## License

MIT — see [`LICENSE`](./LICENSE).
