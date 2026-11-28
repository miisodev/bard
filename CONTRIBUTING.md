# Contributing to Bard

Bard accepts contributions from anyone: bug reports, fixes, documentation, real-world edge cases and ideas. The owner, Miiso, reads every pull request and merges what serves the product. This document is the working detail behind the README's [Contributing](./README.md#contributing) section.

## What helps most

| Contribution | What makes it land |
| --- | --- |
| A bug report | The version (Settings → About), the platform and desktop, and steps to reproduce. Capture or shortcut problems need what you copied or pressed |
| A fix | Focused, matching the existing code style, with the gates green and a test or a note on how native behaviour was checked on a real desktop |
| A capture or dictation edge case | Real-world oddities - an app whose copies behave strangely, a microphone that drops out - are the ones one person cannot find alone |
| Documentation | Corrections and gaps, especially where a step assumes knowledge the reader may not have |
| An idea | Open an issue and make the case; cohesion decides, not novelty |

## Before you start

1. **Open an issue first** for anything non-trivial, so the fix is agreed before it is written. Say what you saw, what you expected and what Bard did.
2. Check the issue tracker for an existing report; add your details to it instead of opening a duplicate.

Prerequisites for a local build: Rust (the pinned toolchain in `rust-toolchain.toml`), Bun, and on Linux the GTK 3 / WebKitGTK 4.1 development packages; on Windows, MSVC Build Tools, CMake and WebView2.

```sh
bun install --frozen-lockfile
bun run tauri dev      # develop
```

## The gates

Every pull request runs the same gates as CI. Run them before you push:

```sh
bun run build
bun audit
cargo fmt --manifest-path src-tauri/Cargo.toml --all -- --check
cargo clippy --locked --manifest-path src-tauri/Cargo.toml --all-targets -- -D warnings
cargo test --locked --manifest-path src-tauri/Cargo.toml
cargo audit --file src-tauri/Cargo.lock   # cargo install cargo-audit
```

Two traps worth naming:

- **`cargo audit` reads `src-tauri/Cargo.lock` explicitly.** There is no `Cargo.lock` at the repository root, so a bare `cargo audit` looks in the wrong place.
- **A dependency change rewrites two lockfiles.** `yarn.lock` exists for Flatpak's offline source generator and must name exactly what `bun.lock` installs. After any change to `package.json` or `bun.lock`, run `bun install --yarn` and commit both.

If your change adds a Tauri command, it goes in `src-tauri/build.rs` `COMMANDS` and gets an `allow-…` grant in a `src-tauri/capabilities/*.json`; the ACL tests fail otherwise. The browser preview mocks `invoke` and cannot catch a missing grant.

A change to native behaviour (capture, shortcuts, audio, windows) needs a test or a note on how it was checked on a real desktop. CI builds and installs a candidate on clean Windows and Linux runners, but a real desktop is the stronger witness.

## How to submit

1. **Fork and branch.** Keep the change focused: one fix or one feature per pull request.
2. **Use conventional commits** (`fix:`, `feat:`, `docs:`, `refactor:`) for your work-in-progress commits.
3. **Describe the change** in the pull request: what it does, why, and how you checked it. Link the issue it closes.
4. **Merge:** accepted pull requests are squash-merged by the owner. Version releases are the owner's act - a contribution lands on `main` and ships with the next release, so please do not bump versions in a pull request.

## Security

Please do not report a suspected vulnerability in a public issue. Follow the private process in [`SECURITY.md`](./SECURITY.md).

## Licence

Bard is [MIT](./LICENSE)-licensed. By contributing you agree that your contributions are licensed under the MIT licence, with copyright held as the licence states.
