<div align="center">

<img src="./docs/assets/social-preview.png" alt="Bard: the miiso.dev wordmark with a blue slash over the app's blue icon, above the line Clipboard, Draw and Dictate." width="720" />

# Bard

**Clipboard, Draw and Dictate.**

[![Release](https://img.shields.io/github/v/release/miisodev/bard-releases?style=flat-square&label=release&color=2c63e6)](https://github.com/miisodev/bard-releases/releases/latest)
[![CI](https://img.shields.io/github/actions/workflow/status/miisodev/bard/ci.yml?branch=main&style=flat-square&label=CI&color=2c63e6)](https://github.com/miisodev/bard/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-a1a1aa?style=flat-square)](./LICENSE)
[![Microsoft Store](https://img.shields.io/badge/Microsoft%20Store-9PBLVGFCJ5V1-a1a1aa?style=flat-square&logo=microsoftedge&logoColor=white)](https://apps.microsoft.com/detail/9PBLVGFCJ5V1)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20Linux-a1a1aa?style=flat-square)](https://miiso.dev/bard)
[![Tauri 2](https://img.shields.io/badge/built%20with-Tauri%202-a1a1aa?style=flat-square&logo=tauri&logoColor=white)](https://tauri.app)

[**Download**](https://miiso.dev/bard) · [Install](#quick-start) · [How it works](#how-it-works) · [Privacy](#the-privacy-posture) · [Contributing](#contributing) · [Support](#support)

</div>

---

## Sponsorship

Bard is free and will stay free. If it earns a place in your day, sponsorship funds the hours that keep it that way - any amount helps, and it unlocks nothing you cannot already have, because there is nothing to unlock.

<div align="center">

[![Sponsor on GitHub](https://img.shields.io/badge/Sponsor%20on%20GitHub-%E2%9D%A4-ea4aaa?style=for-the-badge&logo=githubsponsors)](https://github.com/sponsors/miisodev)
[![Donate via PayPal](https://img.shields.io/badge/Donate-PayPal-009cde?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/miisodev?locale.x=en_US&country.x=ZA)

</div>

Starring the repository, reporting bugs and telling people about it help just as much.

## What it is

People who work this way lose things. The answer you copied is gone when the chat refreshes. The snippet from the terminal never made it to the editor. The paragraph you wanted to say got typed badly instead. The tools that help are scattered: a clipboard history that forgets, voice typing that wants a cloud subscription or brand-new hardware, and nothing that joins them.

**Bard keeps what you copy, types what you say and sketches what you point at, on your own PC, from one keyboard-first panel - and it is free and open source.**

You can read every line of it. A program that sees everything you copy and hears your microphone should be one you can read back: the source is here, MIT-licensed, with no account, no telemetry, no sync and nothing to activate.

> **Bard only touches the clipboard.** It never injects keystrokes, never watches the screen and never reaches into another application. Everything it does goes in or out through the one clipboard you already use, so it works with every application and can never type into the wrong window.

## What it's for

| You want to | Bard gives you |
| --- | --- |
| Stop losing copies | Every copy and cut kept while Bard runs - text, links, colours, images and files - in one searchable history. Copies a password manager marks private are never kept |
| Say it instead of typing it | Hold a key and talk; a local speech model writes the text to your clipboard and reads it back. Audio never leaves the computer |
| Get a recent thing back instantly | Three slots - your pins, then your newest - put anything back on the clipboard from anywhere with one keystroke |
| Sketch to explain | Pen, arrows, shapes and text on a page of their own, copied as an image or saved as SVG |
| Work without the mouse | Open, search, pick, paste, draw and dictate from the keyboard; `Esc` always steps back |
| Keep the desktop quiet | Bard lives in the tray. A small badge and a soft sound confirm each action, both switchable; windows come when called and tuck away when you click elsewhere |

Bard fits people who copy, dictate and sketch inside their own flow on Windows or Linux. It does not type into other applications for you, hold meeting notes, sync between machines or transcribe recordings - by design.

## How it's made

### Where it came from

Bard is [Miiso](https://miiso.dev)'s idea and his to maintain. It started as a paid Windows app; version 4 was redesigned and rebuilt by Claude, Anthropic's AI model, which he handed the project to, and it ships free and open. The join is the point: dictation and capture belong in one surface with one shortcut map and one history, because a dictated sentence that misses its field is lost, and a captured fragment cannot be spoken into.

### What it's built on

| Part | Why |
| --- | --- |
| [Tauri 2](https://tauri.app) (Rust core, webview UI) | A small native binary instead of a bundled browser; frameless, transparent, always-on-top windows |
| Rust for every privileged path | Global input hooks, the clipboard monitor, the tray, storage and transcription must work with no window open |
| React with TypeScript | The panel, companions and overlay; never the source of truth |
| [SQLite](https://sqlite.org) | One file on the machine is the single source of truth for history, slots and settings |
| [transcribe-cpp](https://github.com/handy-computer/transcribe.cpp) (GGUF via ggml) | The one speech engine: loads curated open-weight models on the CPU, including pre-AVX2 |

### The architecture

The Rust core owns everything privileged; the webview only draws. Bard lives in three public repositories:

| Repository | What it holds |
| --- | --- |
| [**miisodev/bard**](https://github.com/miisodev/bard) | The application source (this repository), its CI and release tooling. Each release is an annotated `vX.Y.Z` tag |
| [**miisodev/bard-releases**](https://github.com/miisodev/bard-releases) | The published installers and Linux packages, the updater signature and manifest, `SHA256SUMS`, SBOMs and provenance |
| [**miisodev/bard-models**](https://github.com/miisodev/bard-models) | The speech-model files Bard downloads, their manifest of hashes, and the upstream licences and notices |

Inside the source:

- `src-tauri/src/monitor.rs` - clipboard capture: `AddClipboardFormatListener` on Windows, XFixes selection watching on X11 and XWayland, so a Wayland copy is heard on GNOME. Privacy-marked copies are never kept, and Bard's own writes never re-enter its history.
- `src-tauri/src/shortcuts.rs` and `src-tauri/src/linux_portal.rs` - the one shortcut table and its three backends (`RegisterHotKey`, `XGrabKey`, the GlobalShortcuts portal), with the conflict check that Save runs.
- `src-tauri/src/dictation/` - cpal recording (device-selectable), rubato resampling to 16 kHz, earshot VAD, and the transcribe-cpp engine.
- `src-tauri/src/db.rs` - the schema, the migrations and every query. `src/types.ts` mirrors it by hand, and both change together.
- `src/` - the main window, settings, the status pill, the shortcut guide and Draw. No router, no state library, no CSS framework: the design tokens in `src/styles/tokens.css` are the whole visual language, and `scripts/css-audit.mjs` checks them.

### The engineering decisions

- **Clipboard-only.** No paste-back, no keystroke injection: every action ends on the clipboard and the person pastes. Focus, timing and input permissions never decide whether their words arrive.
- **One shortcut table, honestly checked.** The same chords on every platform, saved in one place; a chord another application owns fails visibly instead of silently.
- **Models are pinned.** Bard runs only the two models it hosts, verified by exact size and SHA-256 before use, and a model becomes active only after it has loaded.
- **The tokens are the design.** No downstream stylesheet invents a colour, size or duration; a missing value is added to the tokens first.
- **Releases are all or nothing.** A release ships only when the installed product passes the release gates on a clean machine, through every channel it ships on.

### The privacy posture

Bard has no account, no telemetry and no sync. Your history, your audio and your drawings stay on your computer. Bard uses the network for two things only: downloading a speech model when you ask for one, and checking for updates. The source is here so you can check that for yourself.

## How it works

```
 any app ──copy──▶ clipboard ──▶ Bard keeps it ──▶ history + slots 1–3
                       ▲                                   │
                       └────── shortcut puts it back ◀─────┘

 microphone ──▶ local speech model ──▶ text ──▶ clipboard
 Draw window ──────────────────────────▶ PNG ──▶ clipboard
```

### 1. Capture hears every copy

On Windows a hidden clipboard-listener window hears every copy; on X11 and XWayland, Bard watches the selection with XFixes, which is how a Wayland copy is heard on GNOME. A copy Bard cannot read is retried, and if it still cannot be read the badge says so - nothing is silently dropped.

### 2. One shortcut table drives everything

Change any of them in **Settings → Shortcuts**, the same way on Windows, X11 and Wayland: press the new keys, then Save. Save checks the whole table first and marks any shortcut that clashes with another one, or with a key your desktop or another app already uses, so nothing is saved that would not work. **Restore defaults** brings the set below back. On Wayland your desktop shows the keys once to confirm them.

| Action | Default |
| --- | --- |
| Show or hide Bard | `Alt+Shift+V` |
| Dictate: hold to talk, tap to toggle | `Alt+Shift+Space` |
| Copy slot 1 / 2 / 3 | `Alt+Shift+1` / `2` / `3` |
| Cycle through the slots | `Alt+Shift+C` |
| Show what is on the clipboard | `Alt+Shift+P` |
| Pause or resume keeping copies | `Alt+Shift+X` |
| Open Draw | `Alt+Shift+D` |
| Open Settings | `Alt+Shift+,` |
| Show the shortcut guide | `Alt+Shift+/` |

In the main window: `↑` `↓` move, `Enter` copies and closes, `Shift+Enter` copies and stays, `Ctrl+P` pins, `Ctrl+S` keeps forever, `Del` deletes, `F2` edits, `Ctrl+F` searches, and `Esc` steps back.

### 3. Dictation runs on your machine

Recording, resampling to 16 kHz, voice-activity detection and inference all run in the app, through the transcribe-cpp GGML engine. Two models are offered and nothing else:

| Model | Upstream | Size | |
| --- | --- | --- | --- |
| **Bard Fast** | `nvidia/parakeet-tdt-0.6b-v3` (CC-BY-4.0) | about 580 MB | Quick, in 25 languages. The place to start |
| **Bard General** | `Qwen/Qwen3-ASR-1.7B` (Apache-2.0) | about 1.6 GB | Slower and more accurate, in 30 languages |

Each is converted to GGUF, hosted at [miisodev/bard-models](https://github.com/miisodev/bard-models) and pinned by exact size and SHA-256; a download is hashed and loaded before it is ever used. The model unloads after five idle minutes and reloads on demand.

### 4. Draw copies as an image

The Draw window is a page of its own: pen, arrows, shapes and text, copied as a PNG or saved as SVG. It opens in front of what you were doing and tucks away with the rest.

### 5. One database holds it all

One SQLite file keeps the history, the slots and the settings, with lifespans you choose (30 days by default; favourites and kept items are never pruned). Everything can be exported, and destructive actions either do what they say or fail loudly.

## Quick start

### What you need

Windows 10 or 11 (x64) or Linux x64 with a supported GTK and WebKitGTK. 4 GB memory and 2 cores is the floor; 8 GB and 4 cores is comfortable. Every x64 CPU Windows supports works, pre-AVX2 included.

### 1. Install

- **Microsoft Store** (Windows): [Bard: Clipboard, Draw and Dictate](https://apps.microsoft.com/detail/9PBLVGFCJ5V1) - signed by Microsoft, updated through the Store.
- **Direct download**: [miiso.dev/bard](https://miiso.dev/bard) or the [latest release](https://github.com/miisodev/bard-releases/releases/latest) - a Windows installer and Linux `.deb` and `.rpm`, each with checksums, an SBOM and provenance.

The Windows installer is not Authenticode-signed, so SmartScreen shows a "Windows protected your PC" prompt the first time; choose **More info → Run anyway**. Updates are verified against an Ed25519 key built into the app before they install.

### 2. Learn four keys

`Alt+Shift+V` opens Bard, `Alt+Shift+Space` (held) dictates, `Alt+Shift+1` puts your most recent copy back, `Alt+Shift+D` opens Draw. The rest are in **Settings → Shortcuts** and the table above.

### 3. Build it yourself

Prerequisites: Rust (the pinned toolchain in `rust-toolchain.toml`), Bun, and on Linux the GTK 3 / WebKitGTK 4.1 development packages; on Windows, MSVC Build Tools, CMake and WebView2 (present on current Windows 10/11 installations; the installer can bootstrap it when a clean machine needs it).

```sh
bun install --frozen-lockfile
bun run tauri dev      # develop
```

<details>
<summary>The release gates and release builds</summary>

```sh
bun run build
bun audit
cargo fmt --manifest-path src-tauri/Cargo.toml --all -- --check
cargo clippy --locked --manifest-path src-tauri/Cargo.toml --all-targets -- -D warnings
cargo test --locked --manifest-path src-tauri/Cargo.toml
cargo audit --file src-tauri/Cargo.lock   # cargo install cargo-audit
```

`cargo audit` reads `src-tauri/Cargo.lock` explicitly; there is no `Cargo.lock` at the repository root, so a bare `cargo audit` looks in the wrong place. CI runs the same gates on every push and pull request, then builds the Windows and Linux candidates, and `native-smoke.yml` installs a candidate on clean Windows and Linux runners and drives it.

A local Windows release (the NSIS installer plus its updater signature) is built by `scripts/build-release.ps1`, not by a bare `tauri build`:

```powershell
.\scripts\build-release.ps1 -Unsigned
```

Linux packages are built in the pinned `ubuntu:22.04` container, because a build on a newer distribution demands a glibc its users do not have.

The model release gate is `cargo test smoke_test_exact_models_when_requested` against the staged files. Set `BARD_SMOKE_MODELS` (and `BARD_SMOKE_WAV` for transcription) only when running against the staged model files; the smoke tests are no-ops otherwise.

</details>

## Contributing

Pull requests are welcome. Bard accepts contributions from anyone; the owner reads every one and merges what serves the product.

What helps most:

| Contribution | What makes it land |
| --- | --- |
| A bug report | The version (Settings → About), the platform and desktop, and steps to reproduce; capture or shortcut problems need what you copied or pressed |
| A fix | Focused, matching the existing code style, with the gates green and a test or a note on how native behaviour was checked on a real desktop |
| A capture or dictation edge case | Real-world oddities - an app whose copies behave strangely, a microphone that drops out - are the ones one person cannot find alone |
| Documentation | Corrections and gaps, especially where a step assumes knowledge the reader may not have |
| An idea | Open an issue and make the case; cohesion decides, not novelty |

1. **Open an issue first** for anything non-trivial, so the fix is agreed before it is written.
2. **Fork and branch**, keep the change focused, and use conventional commits (`fix:`, `feat:`, `docs:`, `refactor:`).
3. **The gates must pass** (see [Build it yourself](#3-build-it-yourself)). Two traps worth naming: a new Tauri command goes in `src-tauri/build.rs` `COMMANDS` and gets an `allow-…` grant in a `src-tauri/capabilities/*.json`, and after any dependency change run `bun install --yarn` so `yarn.lock` matches `bun.lock`.
4. **Merge:** accepted pull requests are squash-merged by the owner. Version releases are the owner's act - a contribution lands on `main` and ships with the next release.

Please do not report a suspected vulnerability in a public issue. Follow the private process in [`SECURITY.md`](./SECURITY.md).

## Support

[![miiso.dev](https://img.shields.io/badge/site-miiso.dev%2Fbard-2c63e6?style=flat-square)](https://miiso.dev/bard)
[![X @miisodev](https://img.shields.io/badge/X-%40miisodev-1b1b20?style=flat-square&logo=x&logoColor=white)](https://x.com/miisodev)
[![GitHub](https://img.shields.io/badge/GitHub-miisodev%2Fbard-1b1b20?style=flat-square&logo=github)](https://github.com/miisodev/bard)
[![Email](https://img.shields.io/badge/email-miisodev%40gmail.com-a1a1aa?style=flat-square&logo=gmail&logoColor=white)](mailto:miisodev@gmail.com?subject=Bard)

| Reach out for | Where |
| --- | --- |
| Bugs, feature requests and questions about the code | [GitHub issues](https://github.com/miisodev/bard/issues) |
| Help using Bard on your machine | An issue or [miiso.dev/contact](https://miiso.dev/contact) - describe what you did and what happened |
| Security reports | Privately, per [`SECURITY.md`](./SECURITY.md) |
| Anything else, including a hand setting Bard up | [miisodev@gmail.com](mailto:miisodev@gmail.com?subject=Bard) |

## Licence

[MIT](./LICENSE) © [Kevin Miiso Novo](https://github.com/miisodev)

## Credits

- [Tauri](https://tauri.app): the shell that makes a small native app out of Rust and a web view.
- [transcribe.cpp](https://github.com/handy-computer/transcribe.cpp) and [ggml](https://github.com/ggml-org/ggml): the local speech engine.
- [NVIDIA Parakeet](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3) and [Qwen3-ASR](https://huggingface.co/Qwen/Qwen3-ASR-1.7B): the speech models, with the GGUF conversions from [handy-computer](https://huggingface.co/handy-computer).
- [Inter](https://rsms.me/inter/): the typeface bundled on both platforms.
- [Lucide](https://lucide.dev): the line icons.
- [meodai/color-names](https://github.com/meodai/color-names): the names Bard gives the colours you copy.
- [Claude](https://www.anthropic.com/claude): co-writer of this README and co-builder of version 4.
