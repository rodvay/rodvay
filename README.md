<p align="center">
  <img src="assets/suite-banner.svg" alt="rodvay Native Zero-Bloat Windows Suite" width="100%"/>
</p>

<p align="center">
  <img src="assets/badges/windows.svg" alt="Windows 10/11"/>
  <img src="assets/badges/native.svg" alt="Native Win32"/>
  <img src="assets/badges/deps.svg" alt="Zero Dependencies"/>
  <img src="assets/badges/telemetry.svg" alt="Zero Telemetry"/>
  <img src="assets/badges/license.svg" alt="MIT License"/>
  <a href="https://linux.do"><img src="assets/badges/linuxdo.svg" alt="LINUX DO Community"/></a>
</p>

---

### Why This Suite Exists

Modern Windows utilities routinely ship **150 MB+ Electron wrappers** and silent background updaters just to read a sensor, clean a temp folder, kill a port, dim a monitor, or check an IP.

Every tool below is engineered from scratch directly on **native Windows APIs** (`Win32`, `iphlpapi`, `dxva2`, `dwmapi`, `gdi32`, `kernel32`) — **single portable executable**, **zero installers**, **zero telemetry**, **reversible safety**, and **trilingual UI (`EN / TR / 简体中文`)**.

---

## Native Zero-Bloat Windows Suite

> **Want everything in one place?** Grab [**ZeroBox**](https://github.com/rodvay/ZeroBox) (`~83 KB`) — the official on-demand modular toolbox & unified system tray launcher that installs, SHA-256 verifies, updates, or removes any of the 8 tools below with 1 click!

| Tool | Category | Size | What It Does | Latest | Download |
| :--- | :--- | :---: | :--- | :---: | :---: |
| **[ZeroBox](https://github.com/rodvay/ZeroBox)** | Modular Hub | <code>~83&nbsp;KB</code> | On-demand plugin launcher for all 8 tools, PE/ZIP + SHA-256 verified, 3-tier mirror failover & unified tray | [`v1.0.3`](https://github.com/rodvay/ZeroBox/releases/latest) | [EXE](https://github.com/rodvay/ZeroBox/releases/latest) |
| **[PCUptime](https://github.com/rodvay/PCUptime)** | Diagnostics | <code>~86&nbsp;KB</code> | Real uptime, Fast Startup detection, BSOD crash & Sleep/Wake event timeline | [`v1.3.3`](https://github.com/rodvay/PCUptime/releases/latest) | [EXE](https://github.com/rodvay/PCUptime/releases/latest) |
| **[SafeSweep](https://github.com/rodvay/SafeSweep)** | Maintenance | <code>~97&nbsp;KB</code> | Transparent 2-step system junk, browser cache & Windows Update cleaner with preview | [`v1.1.3`](https://github.com/rodvay/SafeSweep/releases/latest) | [EXE](https://github.com/rodvay/SafeSweep/releases/latest) |
| **[WinForge](https://github.com/rodvay/WinForge)** | System Tweaks | <code>~277&nbsp;KB</code> | Reversible Windows 10/11 privacy/performance optimizer, AppX debloater & Winget manager | [`v2.0.5`](https://github.com/rodvay/WinForge/releases/latest) | [EXE](https://github.com/rodvay/WinForge/releases/latest) |
| **[CorePulse](https://github.com/rodvay/CorePulse)** | Hardware & HUD | <code>~1.4&nbsp;MB</code> | Live CPU/GPU/RAM sensors, custom PWM fan curves & 32-bit Gaming HUD (`0px` flush + free drag) | [`v1.2.0`](https://github.com/rodvay/CorePulse/releases/latest) | [ZIP](https://github.com/rodvay/CorePulse/releases/latest) |
| **[PortWatch](https://github.com/rodvay/PortWatch)** | Network & Firewall | <code>~105&nbsp;KB</code> | Live TCP/UDP port killer (30+ dev/proxy tags), `0px` Mini Speed HUD & 1-click reversible firewall | [`v1.0.3`](https://github.com/rodvay/PortWatch/releases/latest) | [EXE](https://github.com/rodvay/PortWatch/releases/latest) |
| **[LumiBar](https://github.com/rodvay/LumiBar)** | Display & Power | <code>~86&nbsp;KB</code> | Hardware DDC/CI multi-monitor brightness & contrast, Warm Night Tint, Keep-Awake & Smart Idle sleep | [`v1.0.3`](https://github.com/rodvay/LumiBar/releases/latest) | [EXE](https://github.com/rodvay/LumiBar/releases/latest) |
| **[IPLens](https://github.com/rodvay/IPLens)** | IP Forensics | <code>~177&nbsp;KB</code> | Dual-stack IPv4/v6 IANA Genesis, 8-DB purity, BGP/RPKI, RDAP/WHOIS, live SSH/HTTP banners, 14 DNSBLs & SOCKS5 probe | [`v1.1.0`](https://github.com/rodvay/IPLens/releases/latest) | [EXE](https://github.com/rodvay/IPLens/releases/latest) · [Web](https://rodvay.github.io/IPLens-Web/) |
| **[IPLens Web](https://github.com/rodvay/IPLens-Web)** | Online IP Suite | <code>0&nbsp;KB&nbsp;Install</code> | Pure-browser IPv4/v6 IANA Genesis, 5-way ChatGPT/Claude split-tunnel, 6-DB purity, 14 DoH DNSBLs & WebRTC leak | [`v1.2.0`](https://github.com/rodvay/IPLens-Web) | [Open Live](https://rodvay.github.io/IPLens-Web/) |
| **[DropBeam](https://github.com/rodvay/DropBeam)** | QR LAN AirDrop | <code>~230&nbsp;KB</code> | Zero-install phone camera QR LAN file/folder transfer (`8 MB` slice auto-resume, streaming ZIP) & live clipboard | [`v1.0.0`](https://github.com/rodvay/DropBeam/releases/latest) | [EXE](https://github.com/rodvay/DropBeam/releases/latest) |

---

### Shared Engineering Principles

- **Tiny & Instant:** Every app launches in milliseconds and uses a fraction of the RAM of Electron/WebView alternatives.
- **Reversible & Safe by Default:** System tweaks can be reverted, firewall rules are isolated & 1-click removable, monitor gamma restores automatically on exit, critical OS processes are locked, and power timers include a 60-second cancellable grace warning.
- **Zero-SDK Reproducible Builds:** Every repo includes `build.ps1` / `build.bat` that builds directly with Windows' inbox .NET Framework 4.x `csc.exe` — inspect the C# source and compile your own binary in 2 seconds.
- **First-Class Trilingual & High-DPI UI:** Automatic OS locale detection (`English`, `Türkçe`, `简体中文`), Per-Monitor V2 DPI scaling, System Tray integration, and Single-Instance Mutex.

---

### 简体中文速览 · Türkçe Özet

- **中文：** 本主页收录 **ZeroBox 模块化工具箱**（按需插件式安装/更新/三级镜像容灾/统一托盘管理）以及 **8 款原生零臃肿 Windows 10/11 开源工具**（告别 Electron 内存占用与后台遥测）：涵盖系统运行/蓝屏诊断 (**PCUptime**)、透明垃圾清理 (**SafeSweep**)、可逆系统优化 (**WinForge**)、硬件监控与 32-bit 游戏顶栏 (**CorePulse**)、端口查杀与可逆防火墙 (**PortWatch**)、DDC/CI 硬件亮度调节与智能防休眠 (**LumiBar**)、免 Key IP 全链路体检 (**IPLens**)，以及手机免装 App 扫码局域网空投与实时剪贴板桥 (**DropBeam**)。全部原生支持 **简体中文**，开源免费（MIT）。
- **Türkçe:** Bu profilde **ZeroBox Modüler Araç Kutusu** ile Windows 10/11 için kurulumsuz, telemetrisiz **8 adet açık kaynak yerel Windows aracı** yer alır: **PCUptime**, **SafeSweep**, **WinForge**, **CorePulse**, **PortWatch**, **LumiBar**, **IPLens** ve **DropBeam**. Tamamı yerleşik **Türkçe** dil desteği ve MIT lisansı ile gelir.

---

<p align="center">
  If any of these micro-tools saved you RAM or time, a ⭐ helps more people discover bloat-free Windows software!
</p>
