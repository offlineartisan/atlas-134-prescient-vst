# atlas-134-prescient-vst

**Linear predictor** · Resynthesize speech through an LPC vocoder.

![Atlas 134 Linear predictor CLAP editor with Order, Voicing, Shift and Breath controls](docs/screenshot.png)

[More in Modulation and pitch](https://github.com/offlineartisan/gedk-atlas#modulation-and-pitch) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [BLCK-B/Prescient-VST](https://github.com/BLCK-B/Prescient-VST) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — True Linear Predictive Coding (LPC) vocoder with Levinson-Durbin recursion & formant shifting

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-134-prescient-vst/releases) page:

- **Linux (`x86_64`)**: `atlas-134-prescient-vst-linux-x86_64.clap.tar.gz` — extract `atlas-134-prescient-vst.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-134-prescient-vst-macos-arm64.clap.tar.gz` — extract `atlas-134-prescient-vst.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=134 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_134_prescient_vst.so` to `atlas-134-prescient-vst.clap`.
On macOS, package `target/release/libatlas_134_prescient_vst.dylib` into `atlas-134-prescient-vst.clap/Contents/MacOS/atlas-134-prescient-vst`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
