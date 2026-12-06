# sshplus-deps

Prebuilt static dependency archives for `ssh.plus` across 5 targets: `win64`, `win64-arm64`, `osx-arm64`, `linux-x64`, and `linux-arm64`.

## Included Static Libraries

* `zlib` and `zstd`
* `OpenSSL 3 libcrypto` (required by `libssh` on all 5 platforms) and `libssl` (Linux)
* `libsodium` (`Argon2id` and `XChaCha20-Poly1305`)
* `libssh` (post-`ee5627aaf6` for Windows named-pipe SSH agent support, SFTP, and `ProxyJump`)
* `libghostty-vt` (compiled from source with Zig `0.17.1+` for MSVC `/MT` on Windows and native targets elsewhere)
* Minimal static Qt 6 (`qtbase` with Network and SQLite, `qtshadertools`, `qtdeclarative` with `Basic` Controls style only, and `qtsvg`)
