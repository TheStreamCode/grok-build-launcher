# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.12] - 2026-08-08

### Changed

- Reorganized the README around installation, quick start, features, trust boundaries, configuration, troubleshooting and contribution paths.
- Replaced retired Visual Studio Marketplace version and install-count badges with a stable installation badge and added direct Marketplace, Open VSX and latest GitHub Release links.
- Added a product hero based on the original icon, a concise launch-flow overview, clearer editor compatibility and a related-project section.
- GitHub Release artifacts now include a downloadable SHA-256 sidecar file.

## [0.1.11] - 2026-08-08

### Security

- Updated the transitive development dependencies `fast-uri`, `js-yaml` and `undici` to patched versions. The packaged extension has no runtime dependencies.

### Changed

- The extension-host smoke test targets the declared VS Code 1.103.0 compatibility floor by default; CI validates the minimum supported VS Code on Windows and macOS and the latest stable version on Linux.

## [0.1.10] - 2026-08-02

### Fixed

- Fixed a resource leak that grew the extension subscription list on every launch. Shell-integration listeners, the fallback timer and shell-execution listeners are now owned by a per-terminal registry that is torn down when the terminal closes.
- Stopped the shell-integration fallback from sending the launch command to a terminal that the user closed during the three-second wait.

### Changed

- Per-launch resource ownership lives in a pure, VS Code-independent `createDisposableRegistry` helper in `src/command-utils.ts`.
- Cleaned the build output before compilation so local validation and packaging cannot retain stale JavaScript.

## [0.1.9] - 2026-08-01

### Changed

- Restored the original SVG command icon as the packaged toolbar asset, preserving its design, format, proportions and transparency.
- Added explicit type-check, dependency-audit and package-inspection scripts, and included the security audit in Linux CI.
- Expanded the README development, environment configuration, build and deployment guidance.

## [0.1.8] - 2026-08-01

### Fixed

- Limited missing-command detection to direct `grok` launches and required actual shell error evidence before showing installation guidance.
- Preserved the existing icon design while using losslessly optimized PNG assets in the packaged extension.

### Changed

- Added structured GitHub issue forms, clearer contribution and security guidance, and cross-platform CI hardening.
- Removed the stale icon generator because it no longer reproduced the shipped artwork.

### Security

- Bounded temporary shell-output diagnostics to 8 KiB and stopped reading output for custom commands and wrappers.
- Updated development dependencies and pinned GitHub Actions to immutable commit SHAs.

## [0.1.7] - 2026-07-13

### Changed

- Replaced automatic CLI installation with guidance that opens the official xAI installation documentation.
- Removed installer execution, temporary installer scripts, PATH updates, shell profile changes and related settings.

### Security

- Limited missing CLI handling to a warning and an external documentation link.

## [0.1.6] - 2026-07-13

### Changed

- Clarified trademark notices, third-party terms and product metadata.

## [0.1.5] - 2026-07-10

### Changed

- Upgraded TypeScript from `^6.0.0` to `^7.0.0` (resolved 7.0.2). No source or configuration changes were required.
- Raised the minimum required VS Code version to `^1.103.0` and aligned `@types/vscode` to match.

### Security

- Resolved npm audit vulnerabilities in transitive dependencies (`form-data`, `js-yaml`, `linkify-it`, `markdown-it`, `qs`, `tmp`, `undici`).

## [0.1.4] - 2026-06-19

### Changed

- Lowered the required VS Code version from `^1.120.0` to `^1.93.0`, the actual floor for the terminal shell integration APIs the launcher uses, widening compatibility to every VS Code release from 1.93 onward instead of requiring 1.120 or newer.

## [0.1.3] - 2026-06-13

### Changed

- Added native Windows support to the guided installation flow.

## [0.1.2] - 2026-06-12

### Changed

- Unified the `LICENSE` copyright holder to **Michael Gasperini (Mikesoft)**. No functional changes.

## [0.1.1] - 2026-06-12

### Changed

- Improved Marketplace discoverability with the **AI** and **Chat** categories, a more descriptive title and summary, reordered keywords, and Marketplace, Open VSX, CI and GitHub Sponsors badges.
- Added a pointer to **Super CLI** (the all-in-one launcher) to the README. No functional changes.

## [0.1.0] - 2026-05-16

### Added

- Added Grok Build launcher command for opening Grok Build CLI in a side terminal from the editor toolbar.
- Added the original consent-based guided installation flow, removed in version 0.1.7.
- Added the original cross-platform environment handling, removed in version 0.1.7.
- Added configurable command and terminal name settings.
- Added Workspace Trust gating and machine-scoped launch command configuration to avoid workspace-controlled command execution.
- Added unit tests, VS Code integration smoke tests, metadata checks, package inspection and CI coverage.
- Added legal, support, security and trademark documentation for a public repository.
