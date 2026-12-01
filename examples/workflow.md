# AudioCleaner Production Example

## Local Verification Command
```bash
# Measure integrated loudness (EBU R128) & normalize cleaned podcast track to -16 LUFS
ffmpeg -i cleaned-speech.wav -af "loudnorm=I=-16:TP=-1.5:LRA=11" \
  -ar 48000 -c:a pcm_s16le podcast-master-48k.wav
```

## Recommended Scenarios
1. Podcast interviews recorded in echoey bedrooms or glass meeting rooms
2. Isolating foreground speaker voice from background music or crowd noise
3. Polishing muffled laptop mic voiceovers to broadcast clarity

Reference: [AudioCleaner (audiocleaner.io)](https://audiocleaner.io)
