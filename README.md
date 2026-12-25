# Pulse Torrent

**A fast, minimalist, ultra-low-RAM BitTorrent client for Windows 10 & 11.**

Part of the **Pulse** desktop suite (alongside **Pulse BT**), **Pulse Torrent** combines the industry-standard **libtorrent-rasterbar 2.1.2** engine with a lightweight **Rust + Tauri v2** interface — packaged into a single self-contained executable with zero external DLLs and a ~4.7 MiB installer.

---

## Download

Get the latest Windows x64 installer from the **[Releases](../../releases/latest)** page:

- **`Pulse Torrent_x.x.x_x64-setup.exe`** *(Recommended)* — Lightweight NSIS installer (~4.7 MiB)
- **`Pulse Torrent_x.x.x_x64_en-US.msi`** — Standard Windows MSI installer (~6.8 MiB)

> **Seamless Upgrades:** Your torrents, resume data, categories, and settings are stored in `%LOCALAPPDATA%\com.pulse.torrent` and are automatically preserved when upgrading to newer versions.

---

## Key Features

### High-Performance Engine (`libtorrent-rasterbar 2.1.2`)
- **Modern BitTorrent Stack:** Always-On persistent Mainline DHT, uTP (BEP 29), Local Peer Discovery (LSD), IPv6, BitTorrent v2 & Hybrid (BEP 52), BEP 19 WebSeeds, UPnP / NAT-PMP port mapping, MSE/PE protocol encryption, and instant fastresume.
- **VPN Kill-Switch & Proxy:** Bind all traffic strictly to a specific network interface (e.g., WireGuard / OpenVPN) or route through SOCKS5 / HTTP proxies with authentication.
- **Optional `.!part` Extension:** Keep incomplete files marked with `.!part` and automatically rename them upon completion.

### Designed for Daily Use
- **Ultra-Low RAM Close-to-Tray:** Closing the window releases WebView memory while keeping downloads running silently in the background. Toggle **Turtle Mode**, **Queue Mode**, **Pause All**, and **Resume All** directly from the system tray menu.
- **Magnet File-Selection Preview:** Fetch metadata first (`Select Files`) to pick specific files and destination folders before downloading — or start instantly via `Quick Add`, `Ctrl+V` paste, clipboard detection, or `magnet:` deep links.
- **Categories & Auto-Folder Routing:** Organize downloads with color-coded categories and automatic target folders.
- **Folder Tree View:** Browse and toggle nested directories with tri-state checkboxes in both the Add dialog and live Details drawer.
- **Live Media Preview (`▶ Play`):** Prioritize first/last media pieces and preview video/audio files in your default player while downloading.
- **Speed & Queue Control:** Independent normal-mode global `↓/↑` speed limits, one-click **Turtle Mode**, per-torrent speed/ratio caps, and configurable **Queue Mode** (`1–20` concurrent downloads).
- **Torrent Creator & Watch Folder:** Create v1/v2/hybrid `.torrent` files and magnet links (or drag-and-drop any file/folder onto Pulse Torrent), and auto-import `.torrent` files from a Watch Folder.
- **Clean, Power-User UI:** Unified **Pulse Deep Navy** dark theme (+ Light & System modes), Card / Compact Table views with clickable column sorting, multi-select (`Ctrl` / `Shift` / `Ctrl+A`), right-click context menu, 120-segment Piece Map, 60s speed sparkline, `Ctrl+F` search (names + inner files), Windows Taskbar progress bar, and Lifetime Transfer Statistics.

---

## System Requirements

- **OS:** Windows 10 / 11 (64-bit)
- **Runtime:** Microsoft Edge WebView2 Runtime *(pre-installed on Windows 11 and modern Windows 10)*

---

## Feedback & Bug Reports

This repository hosts official binary releases, changelogs, and community issue tracking for **Pulse Torrent**.  
Found a bug or have a feature suggestion? Feel free to open an **[Issue](../../issues)**.

---

## Pulse Desktop Suite

- **Pulse Torrent** — Minimalist, low-RAM BitTorrent client for Windows
- **Pulse BT** — Bluetooth device control, live battery monitor & WASAPI anti-sleep utility
