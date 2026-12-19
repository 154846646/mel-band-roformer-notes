# Mel-Band Roformer vocal separation on an 8 GB Intel iGPU — notes

**Read-only write-up. There is nothing runnable in this repository.**

I got Mel-Band Roformer vocal separation running on a thin laptop:
**Intel Arc 130V iGPU (8 GB shared VRAM), 16 GB RAM, Windows 11**.

It splits a song into vocals and instrumental. The vocals go into an RVC voice
pipeline; the instrumental is kept for the mix.

## The numbers

| What | Time |
| --- | ---: |
| a 263 s song | **50.5 s** (5.2× real time) |
| a 217 s song | **49 s** (4.4× real time) |
| same song, CPU baseline | 169 s |

Cross-check: our local (cut-down) version against the cloud full-size model — correlation **0.9943**
(1.0000 at all mid-song checkpoints; only near-silent edges differ).

## What this repository does NOT include

No model files, no code, no configs, no audio samples — and deliberately **no setup
details**. I worked the GPU setup out myself; that part is not written down here.
You can read that it works and how fast it is; you cannot reproduce it from this
repository.

No license is granted for reuse.

## Credits

- Mel-Band Roformer — KimberleyJSN and the open-source source-separation community.

Tested on: Intel Core Ultra 5 226V / Arc 130V iGPU (8 GB shared), 16 GB RAM,
Windows 11. Numbers are single runs on one machine.
