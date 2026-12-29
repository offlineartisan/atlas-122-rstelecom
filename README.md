# atlas-122-rstelecom

**Wire exchange** · Recreate telephone bandwidth and companding.

![Atlas 122 Wire exchange Field Radio CLAP editor with Codec, Clock, Dropouts and Blend controls](docs/screenshot.png)

[More in Saturation and distortion](https://github.com/offlineartisan/gedk-atlas#saturation-and-distortion) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [reillypascal/RSTelecom](https://github.com/reillypascal/RSTelecom) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Field Radio UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Mangles audio through real Mu-Law, A-Law 8-bit & GSM 06.10 telephony codecs with glitch FX

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-122-rstelecom/releases) page:

- **Linux (`x86_64`)**: `atlas-122-rstelecom-linux-x86_64.clap.tar.gz` — extract `atlas-122-rstelecom.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-122-rstelecom-macos-arm64.clap.tar.gz` — extract `atlas-122-rstelecom.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Editor

The **Field Radio** panel uses GEDK’s native controls. Drag vertically to adjust a macro, hold Shift for finer changes, scroll to step, or right-click to restore its default.

## Build from Source

Use Rust 1.95+ and the [Atlas build kit](https://github.com/offlineartisan/gedk-atlas/tree/6544bfecb5038a3be0ee7e4e5ea670ba800785c5/build-kit) for the matching GEDK controls, DSP and fonts. From this checkout, run

```bash
git clone --depth 1 https://github.com/offlineartisan/gedk-atlas.git ../gedk-atlas
bash ../gedk-atlas/build-kit/build.sh .
```

The native CLAP file or Apple Silicon bundle is written to `dist/`. Mac builds are ad hoc signed.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
