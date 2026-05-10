# Setup guide

Step-by-step for tuners and the partners they tune for.

## For partners (the person whose car gets logged)

You need:
- A Windows 10 or 11 PC (no laptop required — a small NUC or the customer's own machine works)
- Wired or Wi-Fi internet on that PC
- A J2534-compatible cable (Tactrix Openport, MongoosePro, MOTOPower, etc.) plugged in from the PC to the OBD-II port

Five steps:

1. **Download the MSI** from [Releases](../../releases). Pick the latest `rcperd-*.msi`.
2. **Double-click → Install** (`More info → Run anyway` if SmartScreen warns).
3. **Wait ~10 seconds** for the daemon to boot. The system tray gets a new red-circle icon.
4. **Right-click the tray icon → Onboarding → Copy operator command**. A long string copies to your clipboard.
5. **Paste that string into a chat to your tuner.** That's it — your tuner now has everything they need.

On every reboot, the tray icon comes back automatically. If your tuner says "the SPKI pin doesn't match," repeat step 4 — the daemon rotates its security pin on restart, so the command they have is stale.

## For tuners (the person doing the actual logging)

You need:
- The `rcper` CLI binary (ask your point of contact at RC Performance — distribution is gated)
- The "operator command" string your partner sent you

Once those are in hand:

```bash
# Verify the operator command was generated correctly
echo "$OPERATOR_COMMAND"

# Run a 5-minute log at 20Hz
$OPERATOR_COMMAND --duration 5m --rate 20 --csv myrun.csv

# Or feed straight to the live TUI dashboard
$OPERATOR_COMMAND --duration 5m --rate 20 --tui

# Pull live ECU diagnostics (no .bin needed)
rcper diagnostics --device "remote:edge:<client-id>" \
  --spki-pin <hex> --bearer-token <token> --tail
```

If `rcper log` says **"0 samples emitted, N poll failures":** the partner's cable isn't actually responding. Have them switch the tray's **Device** submenu to one of the sim entries (`Sim DLL — logger`) to confirm the tunnel works, then back to the real cable to debug the OBD link.

## Building from source (RC Performance internal)

Clone `youngstunt/rcper-rs` (private). On Linux:

```bash
cargo build --release -p rcperd --target x86_64-pc-windows-gnu --features j2534-win32
cargo build --release -p rcperd-tray --target x86_64-pc-windows-gnu
bash crates/rcperd/build-msi.sh --sign     # requires /mnt/rc mounted (see SIGNING.md)
```

The signed MSI lands at `target/wix/rcperd-X.Y.Z-x86_64.msi`. Cut a release on this repo via:

```bash
gh release create vX.Y.Z target/wix/rcperd-X.Y.Z-x86_64.msi \
  --repo youngstunt/rcperd-releases \
  --title "rcperd vX.Y.Z" \
  --notes-file CHANGELOG-vX.Y.Z.md
```

The daemon's auto-update probe will pick it up on every running install at next boot + every 6h thereafter.
