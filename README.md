# Mel-Band Roformer on an 8 GB Intel iGPU — vocal separation notes

**Read-only write-up. There is nothing runnable in this repository.**

Just a record of how I separate vocals from a song on a thin laptop — Intel Arc 130V
iGPU (8 GB shared VRAM), 16 GB RAM, Windows 11 — using Intel's OpenVINO conversion of
Mel-Band Roformer.

> No weights, no ONNX/IR files, no inference scripts, no configs. No license is granted
> for reuse. You can read it, but you cannot run this repo — that is intentional.
> The model itself belongs to its authors (see Credits).

## The numbers

| What | Time |
| --- | ---: |
| a 263 s song, Arc 130V iGPU (OpenVINO GPU) | **50.5 s** (5.2× real time) |
| a 217 s song, Arc 130V iGPU | **49 s** (4.4× real time) |
| same song on CPU (a Kim_Vocal_2 ONNX baseline) | 169 s |

The IR pieces:

| Piece | Size |
| --- | ---: |
| `mel_band_fwd` (the transformer) | 435.5 MB |
| `mel_band_pre` (STFT) | 4 KB |
| `mel_band_post` (iSTFT) | 36 KB |

Model: `vocals_mel_band_roformer_kimberleyJSN_openvino` (upstream: Intel / GPL-3.0).

## How the chain works

Everything is three OpenVINO IR graphs chained together:

1. **pre** — STFT of the audio.
2. **fwd** — the Mel-Band Roformer (4.35e8 bytes of weights; the only big piece).
3. **post** — iSTFT back to a waveform.

The point: the STFT and iSTFT live **inside the graph**, so the GPU is fed the whole
pipeline. Audio is 44.1 kHz stereo, cut into 8-second chunks (801 frames). The two
outputs are `_vocals.wav` and `_instrumental.wav`.

It sits in front of an RVC voice-conversion pipeline: take the vocal, drop the
instrumental back in later. The device can be switched between GPU and CPU from a tiny
state file; GPU is the daily default.

## Things that did not work (so I stopped doing them)

- **NPU**: the graphs contain dynamic `ShapeOf` ops; the NPU compiler refuses them.
  GPU (f16) and CPU work fine.
- **Mel-Band Roformer *karaoke* variants** (the ones that split lead / backing):
  three different checkpoints all ate the vocal track around 100–125 s. Not used.
  This notes page is about the plain vocals / instrumental separator.
- 8-second chunks ended up as the sweet spot (longer did not help this model).

## What this repository deliberately does not include

No model files, no code, no configs, no audio samples and no paths that would let
anyone reproduce the setup. It is a show-and-tell page, not a starter kit.
If you want to run the thing, get the model from Intel's official publication
(`Intel/vocals_mel_band_roformer_kimberleyJSN_openvino`) and build your own pipeline.

## Credits

- Mel-Band Roformer — KimberleyJSN and the open-source source-separation community.
- OpenVINO / Intel for the IR conversion and runtime.
- Tested on: Intel Core Ultra 5 226V / Arc 130V iGPU (8 GB shared), 16 GB RAM,
  Windows 11, OpenVINO on the GPU. Numbers are single runs on one machine.
