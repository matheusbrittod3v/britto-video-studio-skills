---
name: local-ptbr-pro-narration
description: >-
  Studio-grade Brazilian Portuguese (PT-BR) voiceover & narration engineering using LOCAL Apple
  Silicon TTS models (Kokoro-82M via mlx-audio, Chatterbox, Qwen3-TTS, XTTS-v2) plus broadcast
  FFmpeg vocal mastering (-14 LUFS, EQ presence, compression) and local word-level alignment
  (mlx-whisper / WhisperX). Read this whenever generating narration or voiceovers in PT-BR.
---

# Local PT-BR Pro Narration (Apple Silicon Studio Chain)

> **Rule:** Every video in this workspace is 100% code-driven. Narration is generated **before** visual timing, written for the ear in Brazilian Portuguese, aligned to word timestamps, and mastered to broadcast `-14 LUFS`.

---

## 1. Local TTS Engines on Mac (Apple Silicon M4 / MLX)

| Engine | Best Use Case | PT-BR Voices / Setup | Speed & Cost |
|---|---|---|---|
| **Kokoro-82M (`mlx-audio`)** | Fast, clean, natural PT-BR narration offline | `mlx-community/Kokoro-82M-bf16` (`lang_code="p"`, voices: `pm_alex`, `pm_santa`, `pf_dora`) | Ultra-fast Metal GPU, 100% local, Apache 2.0 |
| **Qwen3-TTS (`mlx-audio`)** | Higher emotional range & expressive PT-BR | `0.6B` / `1.7B` MLX checkpoints | Fast on unified memory, local |
| **Chatterbox / XTTS-v2** | Zero-shot PT-BR voice cloning (5s reference clip) | Reference WAV + PT-BR target text | Medium speed, local |
| **Edge-TTS (Fallback)** | Instant neural PT-BR with native `WordBoundary` JSON | `pt-BR-AntonioNeural` / `pt-BR-FranciscaNeural` (`+6%` to `+8%`) | Built-in `.venv-tts`, zero GPU load |

### Quick Local Kokoro PT-BR Snippet (`mlx-audio`)
```python
from mlx_audio.tts.utils import load_model
import soundfile as sf

model = load_model("mlx-community/Kokoro-82M-bf16")
# lang_code="p" = Brazilian Portuguese; voices: pm_alex, pm_santa, pf_dora
results = list(model.generate(
    text="Esse vídeo inteiro — cada corte e legenda — foi compilado em código.",
    voice="pm_alex",
    speed=1.08,
    lang_code="p",
))
sf.write("vo_1.wav", results[0].audio, 24000)
```

---

## 2. PT-BR Scriptwriting Techniques for Natural Prosody

Local and neural TTS models rush or mispronounce raw written text. Always transform scripts before synthesis:

1. **Numbers & Units Written Out:** Write *"vinte reais"*, *"dez decibéis"*, *"sessenta quadros por segundo"*, *"dois vírgula quatro gigahertz"* — never `R$ 20`, `-10 dB`, `60fps`, `2.4 GHz`.
2. **Acronyms & Tech Terms:** Write phonetic or hyphenated forms when needed (*"I-A"*, *"éfe-éfe-eme-peg"* or test `"FFmpeg"`, `"éce-dé-érre"` or `"SDR"`, `"Remotion"`).
3. **Punctuation = Breath & Pacing:**
   - Use **em-dashes (`—`)** and **commas (`,`)** to insert realistic 200–350ms micro-pauses.
   - Keep each sentence **one breath long** (8–16 words).
   - Never send a 60-second wall of text; split into **1 file per beat** (`vo_1`..`vo_N`) so pacing stays tight and scenes lock to exact durations.

---

## 3. Word-Level Alignment (For `-2 Frame` Kinetic Captions)

- **If using `mlx-audio` / Kokoro / Chatterbox:** Run local `mlx-whisper` (or `whisperx` with `pt` aligner) on each generated `.wav` to extract word-level `startSec` / `durSec` into `timings.json`.
- **If using `edge-tts`:** Capture `WordBoundary` chunks directly during streaming (`offset / 10_000_000`, `duration / 10_000_000`).
- **Caption Rule:** Active word switches **1–2 frames BEFORE** `startSec * fps` (ITU-R BT.1359).

---

## 4. Broadcast Vocal Mastering Chain (FFmpeg)

Raw TTS often sounds thin or has uneven peaks. Apply this studio vocal chain before mixing with the music bed:

```bash
ffmpeg -y -i vo_raw.wav -af \
  "highpass=f=80,\
   equalizer=f=220:t=q:w=1.2:g=-2,\
   equalizer=f=3200:t=q:w=1.5:g=2.5,\
   acompressor=threshold=-18dB:ratio=3:attack=5:release=60,\
   loudnorm=I=-14:TP=-1.5:LRA=7" \
  -ar 48000 -ac 2 vo_master.wav
```

- **`highpass=f=80`**: removes sub-rumble.
- **`220 Hz -2 dB`**: removes boxy mud.
- **`3200 Hz +2.5 dB`**: adds crisp studio presence/intelligibility on phone speakers.
- **`acompressor`**: glues dynamics so every syllable cuts through.
- **`loudnorm -14 LUFS`**: matches YouTube Shorts & Instagram Reels loudness standard.
- **Music Bed Rule:** Duck music at least **10 dB below voice** in `300 Hz – 4 kHz`.
