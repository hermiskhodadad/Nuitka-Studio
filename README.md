<div align="center">

<img src="assets/hero.svg" alt="Nuitka Studio Banner" width="100%"/>

<p align="center">
  <strong>English</strong> &nbsp;•&nbsp; <a href="README.fa.md">فارسی</a>
</p>

[![Windows](https://img.shields.io/badge/Windows-10%20%26%2011-00D4FF?style=for-the-badge&logo=windows&logoColor=white)](#)
[![Engine](https://img.shields.io/badge/Engine-Native%20C%20Compilation-FFD43B?style=for-the-badge&logo=python&logoColor=070A10)](#)
[![Offline](https://img.shields.io/badge/Setup-Offline--Ready%20Kit-10B981?style=for-the-badge)](#)
[![Theme](https://img.shields.io/badge/UI-Fluent%20%E2%80%A2%20EN%20%2F%20FA-8B5CF6?style=for-the-badge)](#)
[![Download](https://img.shields.io/badge/Download-Latest%20Release-0F172A?style=for-the-badge&logo=github)](https://github.com/hermiskhodadad/Nuitka-Studio/releases/latest)

<p><em>A complete, offline-ready desktop compiler studio that turns Python projects into fast, standalone, and hardened Windows executables — no terminal wrestling required.</em></p>

<br/>

<img src="assets/studio-demo.svg" width="840" alt="Nuitka Studio Workspace Preview"/>

</div>

<img src="assets/divider.svg" alt="Divider" width="100%"/>

## 🌟 Why Nuitka Studio?

Unlike bundlers that simply zip your `.py` scripts beside an interpreter, **Nuitka Studio** drives native C compilation through a polished, beginner-friendly Fluent desktop workspace — shipping everything you need to go from a Python script to a distribution-ready Windows `.exe`:

| | |
| :---: | :---: |
| **⚡ True Native C Compilation**<br/>Builds standalone `.exe`, `.dist` folders, `.pyd` extensions, or `.dll` libraries that run on clean Windows PCs with no Python installed. | **📦 Self-Contained Offline Kit**<br/>Automatically prepares its bundled compiler environment and offline packages on first run — no tedious manual setup wizard needed. |
| **🔍 Smart Dependency Auto-Scan**<br/>Drop any `.py` file to automatically detect multi-file local modules, third-party libraries, package data, GUI plugins, metadata, and static assets. | **🎚️ Dynamic System Load Control**<br/>Dial resource usage from **Eco** to **Extreme** to balance compile speed against CPU heat, RAM consumption, and desktop responsiveness. |
| **🛡️ Hardening & Runtime Locking**<br/>Sanitize staging copies, shield strings & payloads, require launch passwords, block debuggers, or bind executables to a target PC / expiry date. | **🎨 Native Fluent Bilingual Experience**<br/>Instant **English (LTR)** & **Persian (RTL)** switching, **Dark / Light / Windows** themes, system accent sync, and live search across every option. |

<img src="assets/divider.svg" alt="Divider" width="100%"/>

## 🛡️ Security, Anti-RE & Executable Locking

<div align="center">
<img src="assets/protection-demo.svg" width="840" alt="Nuitka Studio Security Pipeline"/>
</div>

Every protection option runs strictly on an **isolated temporary staging copy**, leaving your original `.py` source files completely untouched:

- **Hardcoded Secret Detection:** Automatically scans your project and warns you before building if plain credentials or API-key-like literals are detected.
- **Source Sanitization & Hardening:** One-click hardening preset, optional `print()` & console silencing, comment/docstring stripping, string protection, and deep Anti-AI / anti-decompiler hardening.
- **Encrypted Payload & Integrity Guard:** Choose from multiple modern cipher options with optional maximum compression and tamper verification before startup.
- **Runtime Protection & Licensing:** Lock distribution binaries with a launch password prompt, debugger & analysis-tool detection, isolated environment protection, Windows **Hardware ID (MachineGuid)** binding, and **calendar expiration dates**.

<img src="assets/divider.svg" alt="Divider" width="100%"/>

## 🧰 Built-in Companion Studio Tools

<div align="center">
<img src="assets/tools-demo.svg" width="840" alt="Icon Studio and Python Library Manager"/>
</div>

Everything you normally reach for outside your compiler is built right into **Nuitka Studio**:

### 🎨 Icon Studio & Multi-Format Converter
- Converts **PNG, JPG, WEBP, SVG, BMP, GIF, TIFF, ICO**, and heavy **4K** images — or generates crisp **vector monogram & emblem icons** from scratch.
- Interactive studio canvas with drag-to-pan, scroll zoom, 8-point proportional resize, rotation handle, flip, alignment grid, and hold-to-compare.
- Smart **checkerboard & solid-color background removal**, eyedropper, edge feathering, de-fringe halo cleanup, and auto-trim.
- **Apple Squircle, Circle, Hexagon & Rounded Square** frames, gradient/spotlight backdrops, border rings, drop shadows, corner badges, color adjustments, and live `16px–256px` preview strip.
- Export as **multi-size `.ico`**, separate `.ico` files, **PNG icon pack**, **macOS `.icns`**, or **Web Favicon + Manifest kit** — or apply directly to your project in one click.

### 📚 Python Library Manager
- Browse three clean tabs: **Python Defaults**, **Installed Libraries**, and **Available (PyPI)** with virtualized, lag-free scrolling.
- View sub-items, dependencies, extras, release dates, sizes, Python requirements, licenses, and documentation links.
- One-click **Install**, **Switch Version**, **Update All** (stable releases), safe **Hold-to-Remove**, **Extract**, **Export All (`.zip`)**, and **Import** from `.zip`, `.whl`, `.tar.gz`, folder, or `requirements.txt`.
- Full SQLite-backed **Operations Log** with command history, durations, and raw output.
- Seamlessly switch between your **System Python** and the bundled fallback environment.

### 📋 Profiles, Live Search & Offline Encyclopedia
- **Live Option Search:** Search any keyword, option label, or compiler flag across all 6 workspace tabs with live match counters and highlighting.
- **JSON Tab Profiles:** Export compilation setups and selectively import them via a visual **side-by-side diff viewer** (your local paths, language, and theme are never overwritten).
- **Offline Catalog & PDF Export:** Built-in beginner-friendly guide with practical examples, troubleshooting recipes, and formatted **English & Persian PDF export**.
- **Complete Build Dock:** Dual progress bars (overall stage + active C/linking/onefile progress), elapsed timer, **Hold-to-Stop** process-tree termination, live command/log drawer with smart error hints, and optional post-build power actions (**Shutdown, Sleep, Lock, Hibernate**).

<img src="assets/divider.svg" alt="Divider" width="100%"/>

## 🗂️ Six Organized Workspace Tabs

| Tab | What You Control |
| :--- | :--- |
| **1. Dependencies & Files** | Auto-scanned local packages/modules, third-party libraries, plugins, package data, dist metadata, static assets, exclusions, live autocomplete, and missing-package install alerts. |
| **2. Build & Compiler** | Output mode (`onefile`, `standalone`, `app`, `accelerated`, `module`, `package`, `dll`), console mode, C engine (`Auto`, `MinGW64`, `Zig`, `Clang`, `MSVC`), **System Load Slider**, LTO, PGO, Target CPU ISA, reproducible builds, and cache controls. |
| **3. Onefile & Imports** | Onefile compression & static DLL options, extraction cache spec, splash screen, UPX compression, anti-bloat filters, Qt plugins filter, deployment mode, env vars, and Python runtime flags. |
| **4. Windows & Metadata** | `.ico` embedding or cloning from an `.exe`, `stdout`/`stderr` file redirection, UAC Admin/UIAccess, Windows runtime DLLs, PE version metadata, and optional NSIS Windows installer creation. |
| **5. Output & Diagnostics** | `.build` cleanup, `.pyi` control, auto-run after build, verbose/SCons/memory/module logs, XML & template reports, debug symbols, and extra CLI flags. |
| **6. Security & Anti-RE** | Hardening preset, secret scanner, source sanitization, string & Anti-AI hardening, encrypted payload & tamper verification, launch password, anti-debugger, isolated env, HWID & expiry locks. |

<img src="assets/divider.svg" alt="Divider" width="100%"/>

## 📖 Quick Start

1. **Download & Install** the latest compiled Windows installer from [**Releases**](https://github.com/hermiskhodadad/Nuitka-Studio/releases/latest).
2. **Choose Language & Theme** on the quick welcome screen (you can switch anytime in **Settings**).
3. **Drop Your `.py` Script** onto the top project card — **Nuitka Studio** automatically scans imports, plugins, assets, icons, and potential secrets.
4. **Customize (Optional):** Adjust build mode, metadata, icons, or security locks across the 6 workspace tabs.
5. **Click Build Output** and track live progress until your compiled executable is ready!

> **Requirements:** Windows 10 or Windows 11 (64-bit). No pre-installed Python or C compiler required.

<img src="assets/divider.svg" alt="Divider" width="100%"/>

## 🆚 How It Compares

| Feature | Nuitka Studio | Manual CLI / Basic Packagers |
| :--- | :---: | :---: |
| **Native C Compilation** | ✅ Full GUI Workflow | ⚠️ Complex flags & setup |
| **Offline-Ready Bundled Kit** | ✅ Included | ❌ Manual installs required |
| **AST Auto-Dependency & Asset Scan** | ✅ Automatic + Live Suggestions | ❌ Trial-and-error missing imports |
| **System Load & Thermal Control** | ✅ 10%–100% Slider | ❌ Manual job/priority tweaking |
| **Anti-RE, Encryption & Locking** | ✅ Built-in (Staging Safe) | ❌ Requires external tools |
| **Icon Studio (Multi-Format)** | ✅ Built-in Interactive Editor | ❌ External converter needed |
| **Library Manager + ZIP Backup** | ✅ Built-in with PyPI & Logs | ❌ Terminal `pip` only |
| **JSON Diff Profiles & PDF Guide** | ✅ Built-in (EN / FA) | ❌ Not available |

<img src="assets/divider.svg" alt="Divider" width="100%"/>

## 📜 License & Distribution

**Nuitka Studio** is distributed as **closed-source compiled software** for Windows via [GitHub Releases](https://github.com/hermiskhodadad/Nuitka-Studio/releases/latest).  
Source code is not published in this repository.

- You are free to download and use official releases to compile your own personal or commercial software.
- **Any executable or output you build with Nuitka Studio belongs 100% to you.**
- See [`LICENSE`](LICENSE) for full terms and [`SECURITY.md`](SECURITY.md) for security & verification guidelines.

<img src="assets/divider.svg" alt="Divider" width="100%"/>

<div align="center">

<p>Made with precision by <a href="https://github.com/hermiskhodadad">@hermiskhodadad</a></p>
<p><sub>Copyright © 2026 Hermis Khodadad. All rights reserved.</sub></p>

</div>
