<h1 align="center">🎧 7Kage Music v7.1.0</h1>

<p align="center">
  <a href="https://github.com/itzxsahil">
    <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&size=26&pause=1000&color=38BDF8&center=true&vCenter=true&width=900&lines=Hardened+%26+Ad-Free+YouTube+Music+Desktop;BLA+Counter-REA+Shield+(2%2F100+Exposure);Custom+st324-eye+Animated+Loading+Screen;Low-CPU+Glass+UI+%2B+Single-EXE+Launcher" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/itzxsahil/7kage-music/releases/tag/v7.1.0"><img src="https://img.shields.io/badge/Release-v7.1.0-34D399?style=for-the-badge" alt="Release v7.1.0"></a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/BLA%20Shield-2%2F100%20Protected-FF6D00?style=for-the-badge" alt="BLA Shield">
  <img src="https://img.shields.io/badge/Theme-Glass%20UI-818CF8?style=for-the-badge" alt="Glass UI">
</p>

---

## 📸 Project Preview

<p align="center">
  <img src="assets/project-banner.svg" width="100%" alt="7Kage Music Animated Banner" />
</p>

### 📊 Task Manager Usage (66.1 MB RAM • 0.4% CPU)

<p align="center">
  <img src="assets/task-manager-ram.png" width="85%" alt="7Kage Music Task Manager RAM and CPU Usage" />
</p>

### 🎬 Smart-Board Tutorial Video (Male Voice Walkthrough)

<p align="center">
  <a href="assets/7Kage-Music-Tutorial.mp4">
    <img src="assets/tutorial-preview.gif" width="85%" alt="Watch 7Kage Music Smart-Board Tutorial Video" />
  </a>
  <br />
  <a href="assets/7Kage-Music-Tutorial.mp4"><strong>▶ Click to Watch / Download Full Tutorial Video with Voice (1:09 MP4)</strong></a>
</p>

---

# 🚀 Overview

A hardened, ad-free, low-CPU **YouTube Music Desktop** build with a custom animated `st324-eye` loading & downloading screen, Glassmorphism UI, Electron Fuses, and `qybaihe/bla` (`bla-agents`) Counter-REA obfuscation.

---

# 🏗️ Architecture & Security Flow

<p align="center">
  <img src="assets/architecture.svg" width="100%" alt="7Kage Music Architecture &amp; Security Flow" />
</p>

<br>

`7Kage Music.exe` boots the Electron runtime with strict Fuses (`RunAsNode=Disabled`, `OnlyLoadAppFromAsar=Enabled`, `EnableEmbeddedAsarIntegrityValidation=Enabled`), verifies SHA-256 ASAR integrity, and runs the BLA-hardened, ad-free Glass UI.

---

# ✨ Features

✅ **Ad-Free Playback**: Strips `playerAds`, `adPlacements`, `adSlots`, and ad-tracking endpoints automatically.  
✅ **Minimize Audio-Only (~41 MB RAM)**: Automatically flushes visual/Blink caches and trims Working Set memory on minimize while keeping audio playing seamlessly.  
✅ **Custom Animated Loader**: Full-HD `st324-eye` startup & downloader splash with `#07070b` dark shell (zero white flash).  
✅ **Low-CPU Glass UI**: Performance-tuned Chromium flags (`--renderer-process-limit=3`, `--js-flags=--max-old-space-size=768`).  
✅ **BLA Counter-REA Shield**: All bundles obfuscated (`2/100` exposure score) + Electron Fuses + SHA-256 ASAR verification.  
✅ **Clean Single-EXE**: Standalone `7Kage Music.exe` with custom 7Kage icon & branding across Explorer and Task Manager.

---

# 📦 Installation & Quickstart

1. Download **`7Kage-Music-v7.1.0-win-x64.exe`** from [**Releases**](https://github.com/itzxsahil/7kage-music/releases/tag/v7.1.0).
2. Double-click **`7Kage-Music-v7.1.0-win-x64.exe`** to launch directly—no extraction or extra folders required.

---

# 👤 Author & Support

- Built with ❤️ by **Sahil Tandon** ([@itzxsahil](https://github.com/itzxsahil))
- Star ⭐ this repository if you find it helpful!
