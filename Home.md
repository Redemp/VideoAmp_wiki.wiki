# VideoAmp Wiki

Welcome to the **VideoAmp Wiki**.

This wiki collects information about the **VideoAmp** board, its companion application, optional EDID features, and related CRT workflows.

VideoAmp is mainly an analog RGB interface for CRT use. It can provide RGB video amplification, sync handling, optional frequency protection, SCART/RGBS/VGA output options, optional EDID functionality, and extra helper features such as GunCon / GunCon2 sync support.

> **Important:** VideoAmp is not a scaler, downscaler, or transcoder.  
> The PC/GPU must still output a correct CRT-compatible video mode.

---

<details>
<summary><strong>📑 Table of Contents (click to expand)</strong></summary>

- [📌 Start Here](#-start-here)
- [📚 Wiki Pages](#-wiki-pages)
  - [1. VideoAmp - VGA / Analog RGB CRT Interface](#1-videoamp---vga--analog-rgb-crt-interface)
  - [2. VideoAmp's Internal EDID Emulator Usage](#2-videoamps-internal-edid-emulator-usage)
  - [3. VideoAmp with CRT Emudriver and Switchres on Windows](#3-videoamp-with-crt-emudriver-and-switchres-on-windows)
- [💾 Software Downloads](#-software-downloads)
- [🧩 3D Printed Case Files](#-3d-printed-case-files)
- [📝 Notes](#-notes)

</details>

---

## 📌 Start Here

New users should start with the main VideoAmp overview page:

➡️ [VideoAmp - VGA / Analog RGB CRT Interface with Sync Protection and Optional EDID](https://github.com/Redemp/VideoAmp_wiki/wiki/VideoAmp-%E2%80%90-VGA---Analog-RGB-CRT-Interface-with-Sync-Protection-and-Optional-EDID)

That page explains what VideoAmp is, what it is not, what the connectors do, how the V5.2 / V5.2 Pro models differ, how the optional EDID feature fits into different workflows, and how VideoAmp can be used with arcade monitors, RGB SCART TVs, Batocera, GroovyArcade, CRT Emudriver, and external transcoders/encoders.

---

## 📚 Wiki Pages

### 1. VideoAmp - VGA / Analog RGB CRT Interface

➡️ [VideoAmp - VGA / Analog RGB CRT Interface with Sync Protection and Optional EDID](https://github.com/Redemp/VideoAmp_wiki/wiki/VideoAmp-%E2%80%90-VGA---Analog-RGB-CRT-Interface-with-Sync-Protection-and-Optional-EDID)

This is the main documentation page for the VideoAmp board.

It covers:

- What VideoAmp is and what it is not
- RGB amplification
- Sync handling and sync polarity
- Frequency protection
- SCART RGB, RGBS, and VGA pass-through output options
- V5.2 and V5.2 Pro model notes
- Connector overview
- Batocera / GroovyArcade notes
- CRT Emudriver / VMMaker clarification
- External transcoder / encoder usage
- Troubleshooting and FAQ

---

### 2. VideoAmp's Internal EDID Emulator Usage

➡️ [VideoAmp's internal EDID emulator usage](https://github.com/Redemp/VideoAmp_wiki/wiki/VideoAmp's-internal-EDID-emulator-usage)

This page explains the VideoAmp EDID emulator feature in more detail.

Use this page if you want to understand how VideoAmp can expose monitor information and modelines through its internal EDID system.

> For Batocera CRT Script and normal CRT Emudriver + VMMaker workflows, VideoAmp EDID is usually optional.  
> In those setups, the operating system / driver workflow may already provide EDID or modelist handling.

---

### 3. VideoAmp with CRT Emudriver and Switchres on Windows

➡️ [VideoAmp with CRT Emudriver and Switchres on Windows ‐ Optional EDID Workflow](https://github.com/Redemp/VideoAmp_wiki/wiki/VideoAmp-with-CRT-Emudriver-and-Switchres-on-Windows-%E2%80%90-Optional-EDID-Workflow)

This page replaces the older five-part Windows guide.

It combines the previous split pages into one cleaner guide with an expandable table of contents.

This workflow is now documented as an **optional VideoAmp EDID workflow** for Windows users with:

```text
Supported AMD dGPU
CRT Emudriver
Switchres CLI
RetroArch / GroovyMAME / standalone games
```

> **Important:** For CRT Emudriver users, **VMMaker is normally the recommended tool** for EDID emulation, modelist generation, and CRT-safe mode installation.  
> The VideoAmp EDID workflow is optional and should not be treated as a required replacement or upgrade over VMMaker.

---

## 💾 Software Downloads

The VideoAmp companion app, firmware, readme, and related documentation are included in the software archives available from the official JammaMia / VideoAmp releases:

- [VideoAmp stable release](https://github.com/njz3/jammamia/releases/tag/Videoamp_stable)
- [VideoAmp beta release](https://github.com/njz3/jammamia/releases/tag/Videoamp_beta)

Use the stable release unless you specifically need a newer beta feature or have been asked to test a beta build.

---

## 🧩 3D Printed Case Files

STL 3D files for a VideoAmp case enclosure are available here:

➡️ [VideoAmp STL case files](https://drive.google.com/file/d/1YUTl2u67dwrsd4I-dXCSrpOxB97NLclg/view?usp=drivesdk)

STL 3D files for a DP2VGA and VGA2S-Video/AV case enclosure are available here:

➡️ [Adapters STL case files](https://drive.google.com/file/d/1-CgrCP0XoyzC6A1r3VY8uWvZ0XcjxnUZ/view?usp=sharing)

---

## 📝 Notes

The older five-page CRT Emudriver guide has been replaced by the single combined page:

➡️ [VideoAmp with CRT Emudriver and Switchres on Windows ‐ Optional EDID Workflow](https://github.com/Redemp/VideoAmp_wiki/wiki/VideoAmp-with-CRT-Emudriver-and-Switchres-on-Windows-%E2%80%90-Optional-EDID-Workflow)

This keeps the wiki easier to maintain and avoids presenting the VideoAmp EDID feature as something that replaces **CRT Emudriver + VMMaker**.

VideoAmp is very useful hardware, especially for RGB amplification, sync handling, frequency protection, connector flexibility, and arcade-monitor workflows. Its EDID feature is powerful, but it should be treated as optional when the chosen software stack already handles EDID/modelines correctly.
