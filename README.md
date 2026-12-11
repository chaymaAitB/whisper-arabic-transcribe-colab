# 🎙️ Arabic Speech-to-Text with Whisper on Google Colab

**Free, accurate, reproducible Arabic transcription using OpenAI Whisper `large-v3`, benchmarked against Whisper `medium` and an online transcription service.**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/YOUR_REPO/blob/main/notebooks/03_Arabic_Transcribe.ipynb)
![Python](https://img.shields.io/badge/python-3.x-blue)
![Whisper](https://img.shields.io/badge/OpenAI-Whisper-3D7BFF)
![License](https://img.shields.io/badge/license-MIT-green)

---

## TL;DR

I transcribed the same Arabic video (with dialect) using three systems and compared each one against a manual reference transcript.

| System | WER ↓ | CER ↓ | Word accuracy ↑ | Time |
|---|---|---|---|---|
| **Whisper `large-v3`** | **12.45%** | **4.04%** | **87.55%** | 194.11 s (3.24 min) |
| Whisper `medium` | 37.36% | 19.98% | 62.64% | 105.21 s (1.75 min) |
| Online service (free) | 72.45% | 34.26% | 27.55% | 46 s |

**Takeaway:** in this test, Whisper `large-v3` was by far the most accurate. It cost nothing to run on Colab's free GPU. The online service was the fastest, but missed most of the words.

> ⚠️ This is a **small, single-clip benchmark** (1 min 54 s, 265 reference words). Treat it as a starting point, not a universal ranking. See [Limitations](#limitations).

---

## Why this project

Many online transcription tools limit free usage or charge per minute, and it is often unclear which model runs behind them. Whisper is open source, supports Arabic, and can run in Google Colab with no local setup and no per-minute fee.

This repo gives you:

- a ready-to-run **Colab notebook** (upload video → WAV → transcribe → download `.srt`)
- a **side-by-side comparison** of Whisper `medium` vs `large-v3` vs an online service
- the **results and method**, so you can repeat the test on your own audio

---

## Quick start (no installation)

1. Click the **Open in Colab** badge above.
2. Set the runtime to GPU: **Runtime → Change runtime type → T4 GPU**.
3. Run the cells in order:
   1. Install Whisper and FFmpeg
   2. Upload your video
   3. Convert the video to 16 kHz mono WAV
   4. Transcribe with `medium` (optional)
   5. Transcribe with `large-v3`
4. Download the generated `.srt` subtitle files.

### The core commands

```bash
# Install
pip install git+https://github.com/openai/whisper.git
sudo apt update && sudo apt install ffmpeg

# Video -> 16 kHz mono WAV
ffmpeg -i video.mp4 -vn -acodec pcm_s16le -ar 16000 -ac 1 -y video.wav

# Transcribe Arabic with the large model
whisper video.wav --model large-v3 --language Arabic \
        --task transcribe --output_format srt --output_dir .
```

Other `--output_format` values: `txt`, `vtt`, `json`, `tsv`, `all`.

---

## Experiment setup

| Item | Details |
|---|---|
| Input | 1 video, MP4, 13.74 MB, 1 min 54 s |
| Language | Arabic speech with dialect |
| Hardware | Google Colab, NVIDIA T4 GPU |
| System 1 | Whisper `medium` (769 M parameters) |
| System 2 | Whisper `large-v3` (1550 M parameters) |
| System 3 | Free online transcription service (proprietary, model unknown) |
| Reference | Manual transcript (human listening and writing) |
| Output | Arabic `.srt` from each system |

### Full results

| Metric | Whisper `large-v3` | Whisper `medium` | Online service |
|---|---|---|---|
| WER ↓ | **12.45%** | 37.36% | 72.45% |
| CER ↓ | **4.04%** | 19.98% | 34.26% |
| Word accuracy ↑ | **87.55%** | 62.64% | 27.55% |
| Correct words | 233 | 166 | 75 |
| Substitutions | 25 | 58 | 142 |
| Deletions | 7 | 41 | 48 |
| Insertions | 1 | 0 | 2 |

WER = (substitutions + deletions + insertions) / reference words. CER is the same at character level. Lower is better.

### Optional: compute WER and CER yourself

```python
# pip install jiwer
import jiwer

reference  = open("reference.txt", encoding="utf-8").read()
hypothesis = open("hypothesis.txt", encoding="utf-8").read()

print("WER:", jiwer.wer(reference, hypothesis))
print("CER:", jiwer.cer(reference, hypothesis))
```

Normalise both texts the same way first (punctuation, diacritics, spacing), otherwise scores are not comparable.

---

## Which model should I use?

| Need | Pick |
|---|---|
| Best Arabic accuracy | `large-v3` (~10 GB VRAM) |
| Faster, lighter, still decent | `medium` (~5 GB VRAM) |
| Quick draft, accuracy not critical | A smaller Whisper size, or an online tool |

Whisper sizes and requirements: see the [official table](https://github.com/openai/whisper#available-models-and-languages).

---

## Limitations

- **One clip, one speaker setup.** Results can change with other audio, noise levels, dialects and speakers.
- **Small reference.** 265 words is enough to show a large gap, not to rank close competitors.
- **The online service is unnamed and its model is unknown**, so conclusions apply to that service only.
- **Colab's free tier has quotas.** GPU access is not guaranteed and sessions time out, so "free" does not mean "unlimited".
- **Timing depends on hardware.** Times above were measured on a Colab T4 and include the first-run model download only if it fell inside the timed cell.
- Whisper can hallucinate or drop words on noisy or overlapping speech. Always review important transcripts.

---

## Repository structure

```text
.
├── notebooks/
│   └── 03_Arabic_Transcribe.ipynb   # Colab notebook
├── results/
│   ├── medium.srt
│   ├── large-v3.srt
│   ├── online.srt
│   └── metrics.md                   # WER / CER table
├── presentation/
│   └── whisper-arabic-evaluation.pdf
└── README.md
```

> Only add audio or transcripts you have the right to share.

---

## Roadmap

- [ ] Test more clips (dialects, noise, multiple speakers)
- [ ] Add `large-v3-turbo` for a speed/accuracy comparison
- [ ] Automate WER/CER scoring in the notebook
- [ ] Try `faster-whisper` for faster GPU inference

---

## Credits

- [OpenAI Whisper](https://github.com/openai/whisper): Robust Speech Recognition via Large-Scale Weak Supervision
- [Google Colab](https://colab.research.google.com/) for free GPU notebooks
- Author: **Chyma Ait Benalla**

## License

MIT for the code in this repository. Whisper is released under its own [MIT license](https://github.com/openai/whisper/blob/main/LICENSE).
