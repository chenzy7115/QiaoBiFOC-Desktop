# QiaoBi FOC Desktop

[English](README.md) | [简体中文](README.zh-CN.md)

> **Teaching edition.** The production desktop app is
> [qiaobi-foc-desktop](https://github.com/chenzy7115/qiaobi-foc-desktop), paired with the production
> firmware [qiaobi-foc](https://github.com/chenzy7115/qiaobi-foc) (ESP-IDF v6.0.2, protocol v1.2).

Windows host application for the QiaoBi FOC dual-motor ESP32 driver: safety
handshake, live dual-motor plots, TORQUE/VEL/POS/VELPOS targets, PID and
protection parameters, CSV logging, and fault diagnostics.

**This repository publishes runnable binaries only. Source code is not published.**

## Desktop app + firmware: use both repositories together

This repository is the **Windows host application**. The motor-control firmware
lives in [QiaoBiFOC](https://github.com/chenzy7115/QiaoBiFOC).

| Component | Runs on | Repository | License |
| --- | --- | --- | --- |
| Firmware | ESP32 / WEMOS LOLIN32 Lite | [QiaoBiFOC](https://github.com/chenzy7115/QiaoBiFOC) | GPL-3.0 |
| Desktop app (this repository) | Windows 10/11 x64 | [QiaoBiFOC-Desktop](https://github.com/chenzy7115/QiaoBiFOC-Desktop) | Proprietary, binary only |

- **Together:** the desktop app connects to the firmware over USB serial at
  115200 baud and adds the safety handshake, dual-motor control, live plots, PID
  tuning, and CSV logging. GUI control requires both repositories.
- **Firmware alone:** the firmware can be flashed and driven from any serial
  terminal; the desktop app is optional.
- **Tested pairing:** desktop release
  [`v0.1.0`](https://github.com/chenzy7115/QiaoBiFOC-Desktop/releases/tag/v0.1.0)
  with firmware tag
  [`v0.1.0`](https://github.com/chenzy7115/QiaoBiFOC/tree/v0.1.0).
- **Older firmware:** desktop v0.1.0 is fail-closed. If `VB`/`VBUS` semantics or
  `M0/M1` PID identity are missing, it refuses `VB` changes and `LIMIT`
  increases and disables control. Update the firmware instead of bypassing the
  check.

## Download

See [Releases](https://github.com/chenzy7115/QiaoBiFOC-Desktop/releases) for the
latest version.

| Version | File | Notes |
| --- | --- | --- |
| v0.1.0 (public beta) | `QiaoBiFOC_v0.1.0_win64_portable.zip` | Windows 10/11 x64 portable package, extract and run |

Each release includes `SHA256SUMS.txt` and release notes. Verify the hash before
running:

```powershell
Get-FileHash .\QiaoBiFOC_v0.1.0_win64_portable.zip -Algorithm SHA256
Get-FileHash .\QiaoBiFOC\QiaoBiFOC.exe -Algorithm SHA256
```

## Quick start

1. Flash firmware tag
   [`v0.1.0`](https://github.com/chenzy7115/QiaoBiFOC/tree/v0.1.0) to the ESP32
   board (see the firmware repository).
2. Download and extract the desktop ZIP; keep `QiaoBiFOC.exe` and `_internal` in
   their relative positions.
3. Run `QiaoBiFOC\QiaoBiFOC.exe`. On SmartScreen, choose
   **More info -> Run anyway**.
4. Connect the serial port at 115200 baud and wait until the system-ready
   indicator is **Yes**.
5. Select a mode, apply it, and start with a small target (0.05-0.1 A). For an
   emergency, use **STOP** or the hardware emergency stop.

See `README.txt` inside the package for details.

## Safety

- For the first test, remove propellers/loads, secure the motors and mechanism,
  use a current-limited power supply, confirm the hardware emergency stop works,
  and have an experienced person present.
- Start at 0.05-0.1 A. Keep normal debugging at or below 0.4 A; abort with
  hardware if the current exceeds 0.5 A.
- Software STOP, LIMIT, overcurrent latching, and link-loss stop do **not**
  replace a hardware emergency stop, a current-limited power supply, or driver
  protection.
- ALIGN ALL, CLEAR, and FACTORY can turn the motors; confirm the area is safe
  before running them.
- In position mode, "stop this motor" removes the closed-loop output; it does
  not return to 0 rad, and the motor has no holding torque.

See `SAFETY.txt` inside the package for the full safety requirements.

## Compatibility

| Firmware | Desktop | Status |
| --- | --- | --- |
| v0.1.0 tag | v0.1.0 | Tested final real-machine scope: COM7, M1 motion + light load, M0 zero-target protection |
| Pre-v0.1.0 (no explicit `VB`/`VBUS` or `M0/M1` PID identity) | v0.1.0 | Not supported; desktop is fail-closed |

Other hardware combinations must be validated by the user.

## Requirements

- Windows 10 / 11 64-bit.
- ESP32 FOC board and a USB serial adapter (CH340, CP210x, FT232, or similar).
- No Python installation required; about 190 MB after extraction.

## Known limitations

- The binaries are not code-signed; SmartScreen or antivirus software may warn.
  Verify SHA256 against this page and the release.
- The final real-machine scope covered COM7, M1 motion with a light load, and M0
  zero-target protection only; other hardware combinations require independent
  validation.
- No automatic updates; download new versions manually.

## Feedback

- [Issues](https://github.com/chenzy7115/QiaoBiFOC-Desktop/issues)
- Email: chenzy7115@gmail.com

Include the version, Windows version, serial chip, firmware version, reproduction
steps, and relevant serial log excerpts.

## License

Proprietary license; see `LICENSE.txt` in the package. Third-party components
follow their own licenses (including LGPLv3 for Qt/PySide6); see
`THIRD_PARTY_NOTICES.txt` and `licenses\`. The software is provided without any
warranty.
