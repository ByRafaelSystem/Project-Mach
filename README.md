<div align="center">

```
███╗   ███╗ █████╗  ██████╗██╗  ██╗
████╗ ████║██╔══██╗██╔════╝██║  ██║
██╔████╔██║███████║██║     ███████║
██║╚██╔╝██║██╔══██║██║     ██╔══██║
██║ ╚═╝ ██║██║  ██║╚██████╗██║  ██║
╚═╝     ╚═╝╚═╝  ╚═╝ ╚═════╝╚═╝  ╚═╝
```

# Project Mach v1.0
### Performance Engine — MachAI · Universal Root

[![Version](https://img.shields.io/badge/version-v1.0-00c8ff?style=flat-square)](https://github.com/ByRafaelSystem)
[![Root](https://img.shields.io/badge/root-Magisk%20%7C%20KSU%20%7C%20APatch-blueviolet?style=flat-square)](https://github.com/ByRafaelSystem)
[![Android](https://img.shields.io/badge/android-8.0%2B-green?style=flat-square)](https://github.com/ByRafaelSystem)
[![Telegram](https://img.shields.io/badge/telegram-proyect__diablo-2CA5E0?style=flat-square&logo=telegram)](https://t.me/proyect_diablo)

</div>

---

## What is Project Mach?

Project Mach is a performance module for rooted Android devices that combines a kernel-level tweak engine with a **native control app** and an **artificial intelligence** system (MachAI) that adapts device performance in real time based on usage context.

No KSU WebUI required — the app installs automatically when flashing the module and works with any root manager.

---

## Main Features

### ⚡ Performance Profiles

| Profile | Action |
|---------|--------|
| **Performance** | CPU and GPU at maximum, all limits unlocked, DND enabled |
| **Gaming Pro** | Maximum performance + full RAM cleanup and background app termination |
| **Balanced** | Smart balance between speed and consumption for daily use |
| **Powersave** | Minimum frequencies, maximum battery saving |
| **Cool Down** | Thermal profile for 2 minutes, returns to Balanced automatically |
| **Clear RAM** | Immediate memory cleanup without changing profile |

---

### 🧠 MachAI Engine

The AI engine monitors the device in the background and makes automatic decisions:

- **Real-time game detection** — analyzes the foreground app every 5 seconds
- **Automatic Gaming Pro activation** when a game from the list is detected
- **Previous profile restoration** when the game is closed (does not force Balanced)
- **Editable game list** from the app — add or remove custom packages
- Over **500 games** included by default from all major studios

**Controls from the app:**
- Enable/disable MachAI globally
- Enable/disable automatic game detection

---

### 🔧 Tweak Engine

**CPU**
- Configurable governor (schedutil, schedhorizon, performance, powersave, conservative...)
- Dynamic frequencies per cluster — auto-detects min/mid/max without hardcoding
- Lite Mode: softer limits for all-day use
- Better Powersave: medium frequency as ceiling in saving mode
- Configurable KCPU Mitigate and Device Mitigation for compatibility

**GPU**
- SoC family-specific profiles
- MediaTek: FPSGO, GED boost, DVFSRC, PPM
- Snapdragon: KGSL devfreq, Adreno boost, bus DCVS (DDR/LLCC/L3)
- Exynos: GPU clock min/max, Mali power policy
- Unisoc, Tensor/Google, Tegra: native support via kernel path

**Render**
- SurfaceFlinger optimization + GPU driver boost on boot
- Screen Fix: display props for maximum FPS and minimum latency
- ANGLE Renderer: translates OpenGL calls for better GPU compatibility
- Skia Vulkan: Vulkan renderer for the system UI
- Play Boost: ANGLE override for Play Games

**System**
- IO Engine: disk queue optimization, read-ahead, nr_requests
- Sched tweaks: migration cost, granularity, sched_lib for Unity/UE4 games
- TCP: low latency, ECN, fast open, timestamps
- Automatic Do Not Disturb in Performance and Gaming Pro
- Bypass Controller for compatible devices

**Charging**
- Fast Charge: maximizes charging current and enables charge pump where available

---

### 🔍 Supported SoCs

| Family | Detection | Specific Tweaks |
|--------|-----------|-----------------|
| MediaTek | ✅ Auto | FPSGO · GED · DVFSRC · PPM · CCI |
| Snapdragon | ✅ Auto | KGSL · bus DCVS · Adreno boost |
| Exynos | ✅ Auto | Mali policy · devfreq MIF |
| Unisoc | ✅ Auto | GPU devfreq |
| Tensor (Google) | ✅ Auto | Mali scaling · devfreq MIF |
| Tegra | ✅ Auto | tegra_gpu cap/floor |

Detection is automatic on install. It can also be triggered manually from **Tools → Auto-detect SoC** or selected manually in **Features → CPU Settings**.

---

### 📱 Native App

The app is built on a native WebView with a JavascriptInterface bridge (`MachApp`) that executes root commands asynchronously via unique callbacks, avoiding UI blocking.

**Screens:**
- **Home** — current status, device info (root, chip, Android, RAM), quick profiles
- **MachAI** — AI engine settings and editable game list
- **Features** — all tweaks with individual toggles
- **Tools** — system utilities and quick access

**Extras:**
- Customizable banner with gallery image
- 5 languages: English, Español, Português, Indonesia, Русский
- Status bar notifications on profile change (configurable)
- Legacy notifications for older Android versions
- Fixed dark theme (#080810) with cyan accent

---

## Installation

### Requirements
- Android 8.0 or higher
- Magisk 20.4+ / KernelSU / APatch with active root access
- The module does **NOT require** KSU WebUI

### Steps
1. Download `ProjectMach_v1.0_Universal.zip`
2. Flash from **Magisk → Modules → Install from storage**  
   or from **KernelSU / APatch → Modules → Install**
3. Reboot your device
4. Open the **Project Mach** app from the app drawer
5. Select your profile and configure MachAI

> If the app does not appear automatically: install it manually from `/data/local/tmp/MachApp.apk`

---

## Module Structure

```
ProjectMach_v1.0_Universal.zip
├── META-INF/              — Installer (Magisk/KSU/APatch compatible)
├── customize.sh           — Installer: ASCII banner, SoC detection, app install
├── service.sh             — Engine startup on boot
├── post-fs-data.sh        — Early initialization
├── uninstall.sh           — Cleanup on uninstall
├── module.prop            — Module metadata
├── mach.txt               — User configuration (editable by the app)
├── game.txt               — Game package list (editable from the app)
├── MachApp.apk            — Native control app
└── Scripts/
    ├── Mach.sh            — Main engine (profiles 1-6)
    ├── MachAI.sh          — Game detection loop
    ├── MachRender.sh      — Boot render tweaks
    ├── MachThermal.sh     — Thermal kill
    ├── MachRestore.sh     — Thermal restore
    ├── MachPower.sh       — Power tweaks
    ├── MachCPU.sh         — Advanced CPU tweaks
    ├── MachClear.sh       — Cache cleanup
    ├── MachTrim.sh        — FSTRIM
    ├── MachCharge.sh      — Fast charge
    └── mach_bypass.sh     — Bypass controller
```

---

## Configuration (`mach.txt`)

The file `/data/ProjectMach/mach.txt` contains all module configuration. It is modified automatically by the app but can be edited manually:

```ini
STATE=2              # Active profile (1=Perf, 2=Bal, 3=Save, 4=Gaming, 5=Cool, 6=Clear)
SOC=0                # SoC (0=auto, 1=MTK, 2=SD, 3=Exynos, 4=Unisoc, 5=Tensor, 6=Tegra)
GOV=                 # CPU governor (empty = auto)
LITE_MODE=0          # Lite mode (0/1)
BETTER_POWERSAVE=0   # Medium frequency in saving mode (0/1)
THERMAL_KILL=0       # Thermal kill (0/1)
RENDER_BOOST=0       # Render boost on boot (0/1)
SCREEN_FIX=0         # Screen props (0/1)
CHARGE_BOOST=0       # Fast charge (0/1)
DND=0                # Automatic Do Not Disturb (0/1)
SILENT_NOTIF=1       # Notifications (1=enabled)
LEGACY_NOTIF=0       # Notifications without image (0/1)
ENABLE_BYPASS=0      # Bypass controller (0/1)
AI_ENABLE=0          # MachAI (0/1)
AI_GAMING_AUTO=0     # Auto-gaming detection (0/1)
KCPU_MITIGATE=1      # KCPU mitigation (0/1)
DEVICE_MITIGATION=1  # Device mitigation (0/1)
ANGLE=0              # ANGLE renderer (0/1)
SKIAVK=0             # Skia Vulkan (0/1)
PLAYBOOST=0          # Play Boost (0/1)
```

---

## Credits

**Author:** By_Rafael System  
**Version:** 1.0  
**License:** For personal use only. Do not redistribute without permission.

---

<div align="center">

📬 **Telegram:** [t.me/proyect_diablo](https://t.me/proyect_diablo)  
🐙 **GitHub:** [ByRafaelSystem](https://github.com/ByRafaelSystem)

</div>
