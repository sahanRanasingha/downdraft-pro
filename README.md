<div align="center">

<img src="banner.png" alt="Downdraft Pro — Pure Download. Zero Seeding." width="100%" />

<br />
<br />

<img src="icon.png" alt="Downdraft Pro Icon" width="68" height="68" />

# Downdraft Pro

### One-Way Magnet Engine for Windows & macOS — Pure Download. Zero Seeding.

A lightweight, precision-engineered **Windows 10/11 & macOS (Apple Silicon + Intel)** desktop magnet & `.torrent` downloader built to **protect your upload quota**, maximize encrypted TCP speeds, run quietly in your System Tray, and disconnect automatically at 100%.

<p>
  <a href="https://github.com/sahanRanasingha/downdraft-pro/releases/latest">
    <img src="https://img.shields.io/github/v/release/sahanRanasingha/downdraft-pro?style=for-the-badge&color=FF6B1A&label=Latest%20Release" alt="Latest Release" />
  </a>
  <a href="https://github.com/sahanRanasingha/downdraft-pro/releases">
    <img src="https://img.shields.io/github/downloads/sahanRanasingha/downdraft-pro/total?style=for-the-badge&color=1F2633&label=Downloads" alt="Total Downloads" />
  </a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-14D99A?style=for-the-badge" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/macOS-Apple%20Silicon%20%26%20Intel-14D99A?style=for-the-badge" alt="macOS Apple Silicon & Intel" />
  <a href="https://buymeacoffee.com/rsahan/e/605504">
    <img src="https://img.shields.io/badge/Get%20Pro%20License-Buy%20Me%20a%20Coffee-FF9F1C?style=for-the-badge" alt="Get Downdraft Pro License" />
  </a>
</p>

<p>
  <a href="#download--installation"><strong>Download</strong></a> &nbsp;·&nbsp;
  <a href="#why-downdraft-pro"><strong>Why Downdraft</strong></a> &nbsp;·&nbsp;
  <a href="#key-features"><strong>Features</strong></a> &nbsp;·&nbsp;
  <a href="#windows-system-tray"><strong>System Tray</strong></a> &nbsp;·&nbsp;
  <a href="#verify-release-integrity"><strong>Verify SHA-256</strong></a> &nbsp;·&nbsp;
  <a href="#faq"><strong>FAQ</strong></a>
</p>

</div>

---

## Why Downdraft Pro?

Traditional BitTorrent clients are built to upload continuously while downloading and linger in the background seeding gigabytes after your files finish—burning monthly fiber data quotas and slowing down your connection. **Downdraft Pro** flips the model into a clean, dedicated one-way download instrument.

| Capability | Downdraft Pro | Traditional Torrent Clients |
| :--- | :--- | :--- |
| **Upload While Downloading** | **Strict `0 B/s` Piece Upload Lock** (`TX LOCKED`) | Uploads pieces continuously to peers |
| **Post-Download Seeding** | **`0s` — Flushes disk & disconnects at `100%`** | Stays open seeding indefinitely |
| **ISP Throttling Defense** | **Forced Full-Stream RC4 + Pure TCP + Stealth Port** | Plaintext / UDP uTP on flagged ports (`6881` / `51413`) |
| **Installer Footprint** | **~19 MB** native installer (zero ads, zero bloat) | 80–200 MB bundles or ad-supported installers |
| **Interface & Telemetry** | **Live 30s Throughput Oscilloscope + Native Tray** | Cluttered legacy spreadsheet grids |
| **Updates** | **Built-in SHA-256 Verified Auto-Updater** | Manual installer downloads |

---

## Key Features

### Strict Zero-Seeding Engine
- **Hard `0 B/s` Upload Lock:** Peer unchoking and upload slots are locked to zero by default so no file pieces are uploaded while pulling—verified live in the titlebar (`TX LOCKED · 0 B/s`).
- **Instant Disconnect at `100%`:** As soon as the final piece passes SHA verification, Downdraft Pro flushes its write cache cleanly to disk, removes the active torrent handle immediately (`0s` seeded), and logs the completed transfer.

### High-Throughput Encrypted Transport
- **Pure Encrypted TCP Mode:** Disables UDP `uTP` (avoiding router bufferbloat drops and ISP UDP P2P throttling) and forces full-stream **RC4 Message Stream Encryption** on a randomized high TCP port.
- **80+ Live Auto-Fetched Trackers:** Automatically loads verified global trackers at startup alongside DHT, LSD, UPnP, and NAT-PMP for rapid seed discovery.
- **NVMe-Tuned Disk Pipeline & Anti-Stall Timeouts:** High-priority async I/O (`16` threads), sequential piece-extent grouping, 10–12s stalled-block recycling, and optional custom speed ceiling (`MB/s`).
- **Crash-Safe `.fastresume`:** Automatically checkpoints progress every 20 seconds and on exit—restarting a 100+ GB transfer resumes almost instantly without corrupting files.

### Precision Desktop Workspace
- **Live Signal-Amber Oscilloscope:** Real-time 30-second downstream throughput waveform alongside peak rate, session bytes, active tracker count, and live Seeds/Peers metrics.
- **Unlimited Concurrent Queue:** Paste `magnet:?` links, drag-and-drop `.torrent` files anywhere onto the window, or associate browser `magnet:` links directly during installation.
- **Selective Multi-File Inspector:** Inspect every file inside a multi-file magnet/torrent and toggle unwanted files off live.
- **Post-Completion Automation:** Choose between *Notify Only*, *Open Destination Folder*, *Auto-Close Downdraft Pro*, or *Shut Down PC in 60s* (with a one-click Abort banner).

---

## System Tray & macOS Menu Bar

Downdraft Pro is designed to run cleanly out of your way while large downloads finish:

- **Close-to-Tray Background Mode:** Clicking `×` (or `Alt+F4`) hides the window to the Windows System Tray while downloads continue uninterrupted at full speed *(configurable anytime in Settings)*.
- **One-Click Restore:** Left-click the tray icon—or click any `magnet:` link in your browser—to bring the window straight back to focus.
- **Live Hover Speed Tooltip & Notifications:** Hovering over the tray icon displays real-time speed (`Downdraft Pro • 42.5 MB/s (1 active · 0 B/s UL)`), and completing a download in the background pops a native Windows notification.
- **Right-Click Tray Menu:**
  - **Show Downdraft Pro**
  - **Pause All Downloads** / **Resume All Downloads**
  - **Open Downloads Folder**
  - **Check for Updates…**
  - **Settings…**
  - **Exit Downdraft Pro** *(cleanly saves `.fastresume`, flushes disk, and shuts down)*

---

## Download & Installation

> **Note:** Downdraft Pro is a commercial Pro-only application. A valid `DDRFT-` activation key is required to unlock and use the app.

1. **Get Your Pro License Key**
   Purchase a lifetime one-time license key (valid on up to **2 Windows PCs**) on **[Buy Me a Coffee](https://buymeacoffee.com/rsahan/e/605504)**. Your `DDRFT-XXXX-XXXX-XXXX-XXXX` key is delivered automatically to your email.

2. **Download the Installer for Your Platform**
   Open **[Releases → Latest](https://github.com/sahanRanasingha/downdraft-pro/releases/latest)** and pick your build:

   | Platform | Chip / Architecture | File |
   | :--- | :--- | :--- |
   | **Windows 10 / 11** | 64-bit (`x64`) | `Downdraft-Setup-x.y.z.exe` |
   | **macOS 13+** | Apple Silicon (`M1 / M2 / M3 / M4`) | `Downdraft-Pro-x.y.z-macOS-AppleSilicon.dmg` |
   | **macOS 13+** | Intel (`x86_64`) | `Downdraft-Pro-x.y.z-macOS-Intel.dmg` |

3. **Install & Activate**
   - **Windows:** Run `Downdraft-Setup-x.y.z.exe` (supports per-user or system-wide install + optional `magnet:` and `.torrent` associations).
   - **macOS:** Open the `.dmg` for your chip and drag **Downdraft Pro.app** into **Applications**.
   - Launch **Downdraft Pro**, paste your `DDRFT-...` license key, and click **Activate License**.

<details>
<summary><strong>Windows SmartScreen Notice (First-Time Indie Release)</strong></summary>

<br />

Because newly published independent Windows installers take time to build Microsoft SmartScreen reputation, Windows Defender may show *"Windows protected your PC"* on first launch.

1. Verify the file's SHA-256 hash against `SHA256SUMS.txt` on the Release page (instructions below).
2. Click **More info** → **Run anyway** to start the official Downdraft Pro installer.

</details>

### macOS First-Launch Instructions (Gatekeeper)

Because Downdraft Pro macOS builds are currently ad-hoc signed (not yet Apple-notarized), macOS may show *"Apple could not verify 'Downdraft Pro' is free of malware"* the first time you open it. You only need to allow it **once**:

#### Option 1 — System Settings (Recommended on macOS 15 Sequoia & newer)
1. First, drag **Downdraft Pro.app** from the `.dmg` into your **Applications** folder and try opening it once.
2. When the popup appears, click **Done** *(do **not** click Move to Trash)*.
3. Open **System Settings → Privacy &amp; Security** and scroll down to the **Security** section.
4. Next to *"Downdraft Pro" was blocked*, click **Open Anyway**.
5. Confirm with Touch ID or your Mac password, then click **Open**.

#### Option 2 — Quick Terminal One-Liner
After dragging **Downdraft Pro.app** into **Applications**, open **Terminal** and run:

```bash
xattr -cr "/Applications/Downdraft Pro.app"
```

This clears macOS's browser download quarantine tag (`com.apple.quarantine`) so **Downdraft Pro** opens normally right away.

---

## System Requirements

| Requirement | Specification |
| :--- | :--- |
| **Operating System** | Windows 10/11 (64-bit) or macOS 13+ (Apple Silicon M1–M4 & Intel x86_64) |
| **WebView Runtime** | Native Edge WebView2 (Windows) / Native Apple WKWebView (macOS) — pre-installed |
| **Disk Space** | ~60 MB for application installation (+ space for your downloads) |
| **Network** | Active internet connection for license verification & transfers |

---

## Automatic Updates & Release Integrity

### Built-In Auto-Updater
Downdraft Pro automatically checks `sahanRanasingha/downdraft-pro` on startup (and anytime via **Tray → Check for Updates…** or **Settings → Check Updates**). When a new version is published:
1. An unobtrusive **Update & Restart** banner appears at the top of the app.
2. The installer downloads directly from official GitHub Releases and is verified against its published **SHA-256 checksum** before launching.
3. Your license activation, settings, and active download queue are preserved seamlessly across upgrades.

### Verify Release Integrity Manually
Every release published to this repository is built automatically via CI/CD and ships with `SHA256SUMS.txt` and `latest.json`. To manually verify your downloaded installer in PowerShell:

```powershell
# Windows (PowerShell)
Get-FileHash .\Downdraft-Setup-1.1.0.exe -Algorithm SHA256
```

```bash
# macOS (Terminal)
shasum -a 256 Downdraft-Pro-1.1.0-macOS-AppleSilicon.dmg
```

Compare the output hash with the corresponding entry in `SHA256SUMS.txt` attached to the release.

---

## FAQ

<details>
<summary><strong>Does Downdraft Pro really upload 0 B/s?</strong></summary>

Yes. By default, **Strict Zero-Upload Lock** disables all peer unchoke slots (`unchoke_slots_limit = 0`, `max_uploads = 0`, `active_seeds = 0`), preventing torrent piece payload from being uploaded while downloading, and removes the torrent from the session immediately upon reaching `100%`. Only tiny protocol control/ACK packets required to request pieces are sent.

</details>

<details>
<summary><strong>Can I transfer my license to a new PC?</strong></summary>

Yes. Each Pro license supports up to **2 Windows PCs** simultaneously. To move an activation slot to a different computer, click the green **`PRO LICENSED`** pill in the top bar and select **Deactivate This PC**—your slot is freed instantly.

</details>

<details>
<summary><strong>Will closing the app or restarting my PC corrupt a large download?</strong></summary>

No. BitTorrent cryptographically verifies every piece against its SHA hash before marking it complete, and Downdraft Pro automatically flushes disk caches and saves `.fastresume` checkpoints every 20 seconds and on exit. Even after an unexpected power loss, only incomplete partial blocks are re-fetched cleanly.

</details>

<details>
<summary><strong>Where are settings, queue state, and fast-resume files stored?</strong></summary>

All local configuration and `.fastresume` checkpoints are stored cleanly in `%APPDATA%\Downdraft` (Windows) or `~/Library/Application Support/Downdraft` (macOS). Downloaded files save to your chosen destination folder (default: `%USERPROFILE%\Downloads\Downdraft`).

</details>

---

## Licensing & Responsible Use

- **Commercial License:** Downdraft Pro is commercial software. Purchase a license at [buymeacoffee.com/rsahan/e/605504](https://buymeacoffee.com/rsahan/e/605504).
- **Lawful Use:** Downdraft Pro is a general-purpose BitTorrent/magnet transfer utility intended for lawful downloads (such as Linux distributions, open-source software, public datasets, and authorized media). Users are solely responsible for complying with applicable laws in their jurisdiction.
- **Open-Source Attributions:** Built using permissively licensed components (`libtorrent` BSD-3-Clause, `pywebview` BSD-3-Clause, `Nuitka` Apache-2.0, `Python` PSF-2.0, and SIL OFL typography). See [`THIRD_PARTY_LICENSES.txt`](THIRD_PARTY_LICENSES.txt).

<div align="center">
  <br />
  <sub>© 2026 Downdraft Software · Official Release &amp; Auto-Update Distribution Hub</sub>
</div>
