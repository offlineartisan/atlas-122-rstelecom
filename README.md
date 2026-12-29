# atlas-122-rstelecom

**Wire exchange** · Recreate telephone bandwidth and companding.

![Atlas 122 Wire exchange CLAP editor with Codec, Clock, Dropouts and Blend controls](docs/screenshot.png)

[More in Saturation and distortion](https://github.com/offlineartisan/gedk-atlas#saturation-and-distortion) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [reillypascal/RSTelecom](https://github.com/reillypascal/RSTelecom) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Mangles audio through real Mu-Law, A-Law 8-bit & GSM 06.10 telephony codecs with glitch FX

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-122-rstelecom/releases) page:

- **Linux (`x86_64`)**: `atlas-122-rstelecom-linux-x86_64.clap.tar.gz` — extract `atlas-122-rstelecom.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-122-rstelecom-macos-arm64.clap.tar.gz` — extract `atlas-122-rstelecom.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=122 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_122_rstelecom.so` to `atlas-122-rstelecom.clap`.
On macOS, package `target/release/libatlas_122_rstelecom.dylib` into `atlas-122-rstelecom.clap/Contents/MacOS/atlas-122-rstelecom`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
