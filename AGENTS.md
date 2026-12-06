# Notes for coding and review agents (`sshplus-deps`)

This repository builds and publishes static third-party dependencies consumed by `ssh.plus`.

## Build Invariants

1. **`libcrypto` on all 5 targets.** `libssh` requires OpenSSL `libcrypto` (or MbedTLS) on every OS, including Windows and macOS. Never disable `libcrypto` on Windows or macOS.
2. **`libghostty-vt` via Zig `0.17.1+` MSVC target.** On Windows, always build `libghostty-vt` from source with Zig `0.17.1+` targeting `x86_64-windows-msvc` and `aarch64-windows-msvc` under static CRT (`/MT`). Never consume upstream `-windows-gnu` archives.
3. **Windows ARM64 prerequisites.** `win64-arm64` runners must install `Microsoft.VisualStudio.Component.VC.Tools.ARM64` and the Windows SDK ARM64 UCRT before invoking `zig build`.
4. **Minimal Qt 6 QML footprint.** Disable unused `QtQuick.Controls` styles (`Material`, `Universal`, `Imagine`, `Fusion`), pass `NOHLSL` on non-Windows and `NOMSL` on non-Apple shader builds, and keep `QSvgPlugin` / `QSvgIconPlugin` available.
5. **Checksums.** Every release must publish `SHA256SUMS` alongside all `.tgz` archives, and downstream `ssh.plus` must pin exact release hashes.
