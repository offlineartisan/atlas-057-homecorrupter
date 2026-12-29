# atlas-057-homecorrupter

**Broken transport** · Warp the timing of a rolling audio buffer.

![Atlas 057 Broken transport CLAP editor with Speed, Hold, Bits and Wobble controls](docs/screenshot.png)

[More in Glitch and rhythm](https://github.com/offlineartisan/gedk-atlas#glitch-and-rhythm) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [igorski/homecorrupter](https://github.com/igorski/homecorrupter) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Sample-rate, bit-depth & playback-speed corrupter

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-057-homecorrupter/releases) page:

- **Linux (`x86_64`)**: `atlas-057-homecorrupter-linux-x86_64.clap.tar.gz` — extract `atlas-057-homecorrupter.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-057-homecorrupter-macos-arm64.clap.tar.gz` — extract `atlas-057-homecorrupter.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=57 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_057_homecorrupter.so` to `atlas-057-homecorrupter.clap`.
On macOS, package `target/release/libatlas_057_homecorrupter.dylib` into `atlas-057-homecorrupter.clap/Contents/MacOS/atlas-057-homecorrupter`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
