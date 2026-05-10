# rcperd — RC Performance ECU Daemon

`rcperd` is a desktop daemon that bridges your tuning workstation to a remote ECU through a QUIC-secured tunnel. Pair it with the `rcper` CLI on your laptop to log live data, identify ECUs, and read/write calibrations against a vehicle that's miles away.

This repo is the **release distribution** for `rcperd`. The daemon source lives in a separate private repo; here you'll find:

- **Latest signed MSI** for Windows — see [Releases](../../releases)
- **Changelog** — see [CHANGELOG.md](CHANGELOG.md)
- **Setup guide** — see [SETUP.md](SETUP.md)
- **Architecture overview** — how the QUIC tunnel works and what to expect

## Install (Windows)

1. Grab the latest MSI from [Releases](../../releases) (look for `rcperd-X.Y.Z-x86_64.msi`).
2. Right-click → **Run as administrator** (or `msiexec /i rcperd-X.Y.Z-x86_64.msi /qn` from an elevated prompt).
3. The installer:
   - Copies `rcperd.exe` to `C:\Program Files\rcperformance\rcperd\`
   - Registers the `rcperd` Windows service (auto-start)
   - Drops `rcperd-tray.exe` in your Start menu — pin it to your tray for live status
4. Launch the tray app. The first time it connects, it'll show your unique **client ID** + **bearer token** under **Onboarding > Copy operator command**. Send that string to your tuner — it's the only thing they need.

## What the tray menu does

| Item | What it does |
| --- | --- |
| **Connected (edge.rcperformance.shop)** | Live tunnel status. Click to copy the host. |
| **Sessions: N / Samples: X/s** | What the daemon's processing right now. |
| **Device** | Pick a backend: in-process mock (`mem-bus`), the simulated ECU (`sim:logger`, `sim:pcmflash_NN`), or any J2534 cable plugged in. |
| **Show Logs** | Opens a live log window. Use this for "what's it doing?" debugging. |
| **Onboarding > Copy operator command** | Puts a ready-to-paste `rcper log --device remote:... --spki-pin … --bearer-token …` on your clipboard. |
| **Updates** | Shows "Up-to-date" or "Update available: vX.Y.Z" — click to grab the new MSI. |
| **Quit Tray** | Closes the tray only; the service keeps running in the background. |

## What your tuner does on their end

```bash
# Live data acquisition
rcper log \
  --bin <your-stock-bin>.bin \
  --device "remote:edge:<your-client-id>" \
  --spki-pin <hex>             \
  --bearer-token <token>       \
  --duration 5m --rate 20      \
  --csv mylog.csv

# Identify the ECU live (no .bin needed) — v0.3
rcper id --device "remote:edge:<your-client-id>" \
  --spki-pin <hex> --bearer-token <token>

# Pull live diagnostics
rcper diagnostics --device "remote:edge:<your-client-id>" \
  --spki-pin <hex> --bearer-token <token> --tail
```

## Privacy + security

- The QUIC tunnel uses self-signed TLS pinned by SPKI hash — no third-party CA sees your traffic.
- Bearer-token auth gates the operator side. Rotate via the tray menu any time.
- The daemon only forwards what the operator explicitly asks for — there's no background telemetry to RC Performance.

## Troubleshooting

- **Tray says "Disconnected"** — check that UDP/443 outbound to `edge.rcperformance.shop` isn't blocked.
- **Operator gets "SPKI pin mismatch"** — your daemon restarted and rotated its self-signed cert; copy the new pin from **Onboarding > Copy operator command**.
- **Sample stream is empty** — confirm Device is set to a real cable (or `sim:logger` for testing) under the tray's Device menu.
- **MSI fires SmartScreen warning on first install** — we're working on a real CA-signed cert; for now click **More info → Run anyway**. The MSI itself is signed with a self-issued Authenticode cert.

## Source + support

This repo carries releases only. Source code, issue tracker, and roadmap live in the private `youngstunt/rcper-rs` repo — message your point of contact for access.
