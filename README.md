<div align="center">

![Downdraft Pro Banner](banner.png)

# Downdraft Pro

**One-Way Magnet Engine for Windows — Pure Download. Zero Seeding.**

[![Latest Release](https://img.shields.io/github/v/release/sahanRanasingha/downdraft-pro?style=for-the-badge&color=FF6B1A&label=Latest%20Release)](https://github.com/sahanRanasingha/downdraft-pro/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-14D99A?style=for-the-badge)](#download)
[![Get Pro License](https://img.shields.io/badge/Get%20Pro%20License-Buy%20Me%20a%20Coffee-FF9F1C?style=for-the-badge)](https://buymeacoffee.com/rsahan/e/605504)

</div>

---

## Why Downdraft Pro?

Most BitTorrent clients eat your upload quota and linger in the background seeding long after your download finishes. **Downdraft Pro** is a lightweight (~19 MB), precision-engineered Windows desktop utility built strictly for **one-way pulling**:

- **Strict `0 B/s` Upload Lock:** Zero file pieces uploaded while downloading, and instant disconnect at `100%` (`0s` seeded).
- **High-Speed Pure Encrypted TCP:** Forced full-stream RC4 encryption, 80+ live auto-fetched trackers, NVMe-tuned I/O, and crash-safe `.fastresume`.
- **Live Telemetry Oscilloscope:** Real-time throughput waveform, connected seeds/peers monitor, and optional bandwidth ceiling.
- **Power-User Controls:** Unlimited concurrent queue, selective multi-file skipping, browser `magnet:` link integration, and Post-Completion Auto-Exit or Auto-Shutdown.
- **Seamless Auto-Updates:** Automatically checks this repository for new releases, verifies SHA-256 checksums, and upgrades cleanly in place.

---

## Download

1. Grab the latest signed-ready installer from **[Releases → Latest](https://github.com/sahanRanasingha/downdraft-pro/releases/latest)** (`Downdraft-Setup-x.y.z.exe`).
2. Run the Windows installer (supports per-user or system-wide install + optional `magnet:` link association).
3. Launch **Downdraft Pro** and activate using your `DDRFT-...` license key from **[Buy Me a Coffee](https://buymeacoffee.com/rsahan/e/605504)** *(valid on up to 2 Windows PCs; self-serve PC deactivation built in)*.

---

## Release Integrity

Every official release published here includes `SHA256SUMS.txt` and `latest.json` generated automatically by CI. Verify your download in PowerShell:

```powershell
Get-FileHash .\Downdraft-Setup-1.0.0.exe -Algorithm SHA256
```

---

## Licensing & Attributions

Downdraft Pro is commercial software. Third-party open-source component notices (BSD-3-Clause, Apache-2.0, PSF-2.0, SIL OFL) are available in [`THIRD_PARTY_LICENSES.txt`](THIRD_PARTY_LICENSES.txt).
