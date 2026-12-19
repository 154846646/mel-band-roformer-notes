# Mel-Band Roformer vocal separation on an 8 GB Intel iGPU — notes

**Read-only write-up. There is nothing runnable in this repository.**

I got Mel-Band Roformer vocal separation running on a thin laptop:

- Intel Core Ultra 5 226V, Intel Arc 130V iGPU (8 GB shared VRAM)
- 16 GB RAM, Windows 11
- No discrete GPU

It takes a mixed song and returns two files: `_vocals.wav` and `_instrumental.wav`.
The vocal goes into an RVC voice-conversion pipeline; the instrumental is kept for the mix.

This page is the show-and-tell: the result and the numbers, not the recipe.

## The numbers

| What | Time |
| --- | ---: |
| a 263 s song | **50.5 s** (5.2× real time) |
| a 217 s song | **49 s** (4.4× real time) |
| same song, CPU baseline | 169 s |

Cross-check: our local (cut-down) version against the cloud full-size model — correlation **0.9943**
(1.0000 at all mid-song checkpoints; only near-silent edges differ).

For context: the author's original, full-size Mel-Band Roformer could not run on this laptop.
On CPU, a 3-minute song had only reached 24% after 33 minutes — an estimated 2 h 17 min
for one song. That is why a cut-down local build exists at all.

## What these numbers mean

- A three-minute song comes out in under a minute — it runs **4–5× faster than real time**.
- It runs on an **8 GB iGPU**; no discrete GPU, no rented cloud box.
- The local build is not a quality compromise: same check as above, 0.9943 against
  the cloud full-size model and 1.0000 across the body of the song.
- A CPU separator on the same song took 169 s. The iGPU version is 49 s.

## A short story

This started as a "can the laptop do it?" question. The first answer was a CPU
separator at 169 s per song — too slow to enjoy. Then came the iGPU experiment:
now the same step is 49 s, and the quality is the same as the cloud full-size run.

The surprising part is not the speed. It is that a small cut-down local build can
match the cloud full model: correlation 0.9943, 1.0000 at every mid-song checkpoint
(30/60/90/150/180/210/240/270 s). Only the near-silent edges differ.

## FAQ

**Is this a new model?**
No. Mel-Band Roformer is the authors' work (see Credits). I set it up to run locally.

**Can I run this?**
No. There is no code, no weights and no config in this repository. That is on purpose.

**Is this the fastest in the world?**
I can say it is fast on *my* laptop: 4.4–5.2× real time. I have not benchmarked the world.

**Is the cut-down local version as good as the full one?**
On the check I ran: correlation 0.9943, and 1.0000 at every mid-song checkpoint
(30/60/90/150/180/210/240/270 s). The differences are at near-silent edges.

**What is in the chain?**
A song goes in; vocals + instrumental come out. The setup details stay off this page.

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
