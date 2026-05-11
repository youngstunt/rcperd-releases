# Changelog

All notable changes to `rcperd` are recorded here. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [0.3.0] — 2026-05-11

### Added

- **Bin-derived simulator personality** — `rcper-flash --bin-path <file>` auto-generates a UDS responder (A2L EPK + memory map + table) from any uploaded `.bin`.
- **Broader vehicle coverage** — additional ECM families supported by the simulator backend.
- **Companion mobile + admin Android UIs** — `rcper-mobile` (operator-facing) and `rcper-admin` (licensing + fleet) connect to the same QUIC + gRPC surface rcperd exposes today.

## [0.2.0] — 2026-05-10

First partner-shippable cut. The minimum viable feature set: install the MSI, plug in a cable (or use the built-in sim), have your tuner pull live data over a QUIC tunnel.

### Added

- **`rcper log` over QUIC tunnel** — operator dials `rcperd` from anywhere; bearer-token auth + SPKI-pinned TLS
- **Tray UX overhaul**:
  - Device picker submenu: switch between mem-bus, simulated ECU personalities (logger, pcmflash module 02/48/65/73), and any plugged-in J2534 cable
  - Live log viewer (shells out to `rcper diagnostics --tail`)
  - Onboarding > Copy operator command — clipboard-ready command string for your tuner
  - Passive update notifier (no nags)
- **`rcper diagnostics`** — new CLI subcommand streaming daemon log events over the same QUIC tunnel
- **Simulated ECU personalities** — built-in responder for testing without a real ECU
- **Runtime sim config** — set `RCPER_SIM_PERSONALITY=logger` to switch the sim DLL personality without rebuilding
- **Auto-update probe** — daemon polls this repo's releases at startup + every 6h; tray shows "Update available" if newer MSI exists
- **Authenticode-signed MSI** — self-signed for now (`RC Performance LLC`), real CA-signed planned for v0.3

### Changed

- `rcper log --device "remote:<host>:<port>:<client-id>"` now properly honors `--spki-pin` for both edge and direct paths
- Tray IPC schema: added `DeviceList`, `DeviceSelected`, `UpdateStatus`, `OnboardingCommand`, `LogLine` events; new `\\.\pipe\rcperd-commands` for tray→daemon commands

### Fixed

- `listen.rs:222` nested-runtime panic ("Cannot start a runtime from within a runtime") when `--listen-cert`/`--listen-key` are set

### Known issues

- `rcper id`, `rcper tune` (read/write/diff) still operate only on local `.bin` files — over-tunnel variants planned for v0.3
- Edge deployment uses a self-signed cert with rotating SPKI; until a real CA cert is deployed, partners need an updated SPKI pin if `rcperd` restarts
- SmartScreen will warn on first install — Authenticode cert is self-issued
