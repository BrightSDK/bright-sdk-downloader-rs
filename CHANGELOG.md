# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.0.2] - 2026-12-02

### Fixed

- Release: the macOS library `libbright_sdk_download.dylib` is now a universal
  binary (arm64 and x86_64). Before, the two macOS builds wrote the same file
  name, so a release held the library of only one CPU (arm64 in 2.0.0 and
  2.0.1), and the `.sha256` file could belong to the other build. The per-CPU
  libraries are also published, as `libbright_sdk_download-macos-arm64.dylib`
  and `libbright_sdk_download-macos-x64.dylib`.

## [2.0.1] - 2026-12-02

### Security

- Upgrade `zip` from 0.6 to 9.9 (RUSTSEC-2026-0367, -0368, -0369, -0429, -0545,
  -0548). Removes the audit ignores added for them.

## [2.0.0] - 2026-12-01

### Security

- BREAKING: `fetch_sdk` fails closed (`Error::NoSha256`) when the release config has no
  SHA-256 for the requested archive. CLI: `--allow-unverified` overrides.
- `fetch_sdk_with_progress()` takes a new `allow_unverified` parameter (after
  `use_cert`).
- The config SHA-256 applies to the plain `last_version` archive only, not to
  pinned versions or `--cert` builds.
- ZIP extraction drops setuid, setgid and sticky bits (mode masked to `0o777`).
- Update `url` and `rustix` to patched versions (RUSTSEC-2026-0592, -0486).

## [1.1.1] - 2026-06-22

### Added

- Unit tests for `resolve_from_releases`: cert mode URL selection, plain-URL fallback,
  `NoCertHash` error, hash override precedence, `latest` version resolution,
  unknown platform error
- Unit tests for `parse_args`: `--cert` / `-c` flag, `--hash` / `-h` + `--cert` together,
  all flags combined, default cert=false

### Changed

- Refactored `resolve_sdk_with_hash` into `resolve_from_releases` (private) so URL
  routing logic is unit-testable without a network call

## [1.1.0] - 2026-06-21

### Added

- `-c, --cert` CLI flag to opt-in to certified URL download (Windows only)
- Certified build support: uses `cert_url_tpl` when `--cert` is passed and `ver_hash` is available
- `-h, --hash` CLI flag to supply a cert build hash for downloading older certified versions
- Clear error when certified hash is unavailable for a requested version (suggests `--hash` or contacting support)
- `resolve_sdk_with_hash(platform, version, hash_override, use_cert)` public API
- `PlatformConfig` struct has new optional fields: `cert_url_tpl`, `ver_hash`, `certified`
- `Error::NotFound` for HTTP 404 responses
- `Error::NoCertHash` when `--cert` is used but no hash is available

### Changed

- `fetch_sdk_with_progress()` now accepts `hash_override` and `use_cert` parameters
- Certified URL is **opt-in** via `--cert`; default download uses plain `url_tpl`

## [1.0.2] - 2026-06-01

### Fixed

- Usage text now shows the actual executable name at runtime (e.g. `bright-sdk-downloader.exe` on Windows)
- `--version` flag handled in `main` alongside other commands

## [1.0.1] - 2026-06-01

### Added

- `--pretty` flag for `resolve` and `platforms` commands (formatted JSON output)
- `--version` flag to print CLI version
- Docs site: per-platform install blocks with individual copy buttons
- Docs site: API Key section reordered before Install section
- Docs site: Download CTA scrolls to Platforms table; GitHub button restored
- Windows usage examples now use `.\bright-sdk-downloader.exe` with `.exe` suffix

## [1.0.0] - 2026-05-30

### Added

- Initial Rust implementation of BrightSDK download CLI + shared library
- CLI commands: `resolve`, `fetch`, `platforms`
- C FFI exports: `sdk_resolve`, `sdk_fetch`, `sdk_list_platforms`, `sdk_last_error`, `sdk_free_string`
- SHA-256 integrity verification of downloaded archives
- Zip Slip protection for both ZIP and tar.gz extraction
- Unix permission preservation during extraction
- Cross-platform builds: Linux x64, macOS x64/ARM64, Windows x64
- GitHub Actions CI: lint, test, build & release workflows
