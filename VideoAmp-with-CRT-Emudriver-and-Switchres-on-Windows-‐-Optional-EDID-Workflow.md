# VideoAmp with CRT Emudriver and Switchres on Windows - Optional EDID Workflow

> **Important note:** This page describes an **optional VideoAmp EDID workflow** for Windows users who want to use VideoAmp together with **CRT Emudriver**, **Switchres**, **RetroArch**, **GroovyMAME**, or manually launched Windows games.
>
> This is **not** the normal recommended replacement for **VMMaker**. For standard CRT Emudriver setups, **VMMaker is still the recommended tool** for EDID emulation, modelist generation, and CRT-safe mode installation at the Windows/software level.
>
> VideoAmp is very useful hardware, but its EDID feature should be treated as optional when CRT Emudriver and VMMaker are available.

---

## Table of Contents

<details>
<summary><strong>📚 Table of Contents (click to expand)</strong></summary>

- [What This Page Covers](#what-this-page-covers)
- [Recommended Method vs Optional VideoAmp EDID Method](#recommended-method-vs-optional-videoamp-edid-method)
  - [Recommended CRT Emudriver Method](#recommended-crt-emudriver-method)
  - [Optional VideoAmp EDID Method](#optional-videoamp-edid-method)
- [What VideoAmp Adds in a CRT Emudriver Setup](#what-videoamp-adds-in-a-crt-emudriver-setup)
- [Before You Start](#before-you-start)
- [1. Install CRT Emudriver](#1-install-crt-emudriver)
- [2. Optional: Configure a Minimal VideoAmp EDID](#2-optional-configure-a-minimal-videoamp-edid)
- [3. Install and Configure Switchres CLI](#3-install-and-configure-switchres-cli)
- [4. Make Switchres Easier to Launch](#4-make-switchres-easier-to-launch)
  - [Option A: Add Switchres to the Windows PATH](#option-a-add-switchres-to-the-windows-path)
  - [Option B: Use the Windows App Paths Registry Key](#option-b-use-the-windows-app-paths-registry-key)
- [5. Use One Shared switchres.ini](#5-use-one-shared-switchresini)
  - [Option A: Copy switchres.ini Manually](#option-a-copy-switchresini-manually)
  - [Option B: Use Symbolic Links](#option-b-use-symbolic-links)
- [6. Configure RetroArch CRT SwitchRes](#6-configure-retroarch-crt-switchres)
- [7. Configure GroovyMAME](#7-configure-groovymame)
- [8. Use Switchres CLI to Launch Windows Games](#8-use-switchres-cli-to-launch-windows-games)
  - [Example 1: Switch Resolution and Launch a Game](#example-1-switch-resolution-and-launch-a-game)
  - [Example 2: Switch Resolution, Launch Game, Wait, Then Switch Again](#example-2-switch-resolution-launch-game-wait-then-switch-again)
- [9. Batch File Quoting Notes](#9-batch-file-quoting-notes)
- [Troubleshooting](#troubleshooting)
- [Quick FAQ](#quick-faq)
- [Availability and Ordering](#availability-and-ordering)
- [External Links](#external-links)

</details>

---

## What This Page Covers

This guide combines the old five-part VideoAmp Windows setup notes into one page:

```text
1. CRT Emudriver installation
2. Switchres CLI setup
3. RetroArch CRT SwitchRes setup
4. GroovyMAME setup
5. Using Switchres CLI to launch Windows games
```

Important point:

> **CRT Emudriver + VMMaker already provides EDID emulation, modelist generation, and CRT-safe mode installation at the software level.**

Because of that, the VideoAmp EDID method should be presented as an **optional workflow**, not as the normal recommended replacement for VMMaker.

---

## Recommended Method vs Optional VideoAmp EDID Method

### Recommended CRT Emudriver Method

For most Windows CRT Emudriver users, the recommended path is:

```text
CRT Emudriver + VMMaker + Switchres / GroovyMAME / RetroArch
```

In this setup:

```text
VMMaker handles EDID emulation / monitor setup
VMMaker generates and installs the modelist
CRT Emudriver exposes the CRT-safe modes to Windows
Switchres / GroovyMAME / RetroArch select and switch modes
VideoAmp handles analog RGB, sync, amplification, and protection
```

This is the normal and safest path for CRT Emudriver users.

### Optional VideoAmp EDID Method

VideoAmp includes its own EDID emulator. You can use it if you deliberately want VideoAmp to provide monitor-detection data to Windows.

However, when using CRT Emudriver, this should be treated as optional because VMMaker already handles the same type of software-side work.

A reasonable optional VideoAmp EDID use case is:

```text
Flash one safe/default desktop resolution to VideoAmp
Use that as a simple default Windows display mode
Let Switchres / RetroArch / GroovyMAME handle actual mode switching
```

This can be useful for a personal workflow, testing setup, or default boot/display state, but it is not required or better than VMMaker.

---

## What VideoAmp Adds in a CRT Emudriver Setup

For Windows CRT Emudriver users, VideoAmp is useful mainly as hardware.

It can provide:

```text
RGB video amplification
Monitor/load detection convenience
H/V sync to combined sync handling
Selectable sync polarity
Optional horizontal frequency protection
SCART RGB output
RGBS output
VGA pass-through output
GunCon / GunCon2 sync support
Other hardware convenience features
```

The EDID feature is useful in some workflows, but it is not the main reason to use VideoAmp with CRT Emudriver.

---

## Before You Start

You need:

- A supported AMD GPU for CRT Emudriver.
- A CRT display or arcade monitor that matches the scan rate you intend to use.
- VideoAmp configured for the correct output path and sync filter.
- CRT Emudriver and CRT Tools.
- Switchres for Windows.
- RetroArch, GroovyMAME, or Windows games you want to launch through Switchres.

> **Safety reminder:** Always use CRT-safe modes and monitor presets that match your display. VideoAmp can help with sync protection, but it does not replace correct modelines, correct monitor profiles, or common CRT safety precautions.

---

## 1. Install CRT Emudriver

Start with a clean GPU driver setup.

Download and install [Display Driver Uninstaller (DDU)](https://www.guru3d.com/download/display-driver-uninstaller-download/).

DDU is used from Windows Safe Mode to remove old GPU drivers completely. This is useful when:

- Switching GPU drivers.
- Switching to a different GPU.
- Cleaning up old registry entries or driver files.
- Avoiding conflicts with previous AMD driver installations.

Recommended basic process:

```text
1. Boot Windows into Safe Mode.
2. Run Display Driver Uninstaller.
3. Remove the old AMD GPU driver.
4. Reboot.
5. Install CRT Emudriver and CRT Tools using Setup.exe.
6. Reboot again.
7. Install the Radeon Settings control panel if needed.
8. Reboot once more.
```

CRT Emudriver and CRT Tools are available from Calamity's forum thread:

- [CRT Emudriver & CRT Tools](http://geedorah.com/eiusdemmodi/forum/viewtopic.php?id=295)

For newer GCN cards, some users use the updated CRT Emudriver builds based on newer AMD drivers, such as the Adrenalin 21.5.2 based package for Windows 10 64-bit GCN cards.

Credit to [psakhis](https://github.com/psakhis) for updated CRT Emudriver builds.

> **Important:** For a normal CRT Emudriver setup, use **VMMaker** to handle EDID emulation, modelist generation, and mode installation. Do not treat the VideoAmp EDID feature as a replacement for VMMaker unless you deliberately want to experiment with that optional workflow.

---

## 2. Optional: Configure a Minimal VideoAmp EDID

This step is optional.

If you are using the normal CRT Emudriver + VMMaker workflow, you can skip this and let VMMaker handle EDID/modelist generation.

If you deliberately want to use VideoAmp EDID in a simple way, a safe approach is to flash only one default resolution to VideoAmp.

Example idea:

```text
15 kHz setup: one safe 15 kHz Windows desktop mode
31 kHz setup: one safe 31 kHz Windows desktop mode
```

This gives Windows a basic default display mode through VideoAmp, while other tools can still handle game-specific switching.

This is **not** a required upgrade over VMMaker. It is only an optional VideoAmp-specific workflow.

---

## 3. Install and Configure Switchres CLI

Download the latest Windows build of Switchres from the official GitHub releases page:

- [Switchres releases](https://github.com/antonioginer/switchres/releases)

Example release archive:

```text
switchres-v2.2.1-windows_mingw-x86_64.7z
```

Extract it to:

```text
C:\switchres
```

Then edit:

```text
C:\switchres\switchres.ini
```

Set the monitor profile that matches your CRT.

Example for a 15 kHz arcade monitor:

```ini
monitor                   arcade_15
```

Make sure hardware refresh is enabled:

```ini
allow_hardware_refresh    1
```

Save the file.

> Use the monitor preset that matches your real CRT or arcade monitor. Do not use `arcade_15` unless your display really supports that range.

---

## 4. Make Switchres Easier to Launch

Once Switchres is installed in `C:\switchres`, you can make it easier to launch from batch files or other folders.

### Option A: Add Switchres to the Windows PATH

The simplest method is to add this folder to your Windows system PATH:

```text
C:\switchres
```

After doing that, you can call:

```cmd
switchres.exe
```

from any Command Prompt or batch file.

### Option B: Use the Windows App Paths Registry Key

Another method is to add an App Paths registry entry for `switchres.exe`.

Example registry structure:

```text
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\App Paths\switchres.exe
```

Default value:

```text
C:\switchres\switchres.exe
```

Optional `Path` value:

```text
C:\switchres\
```

Example `.reg` style content:

```reg
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\App Paths\switchres.exe]
@="C:\\switchres\\switchres.exe"
"Path"="C:\\switchres\\"
```

Or use this helper file:

- [swichres_global_path.reg](https://github.com/Redemp/VideoAmp_wiki/blob/main/wiki_page_files/switchres/swichres_global_path.reg)

Check the file before importing it and edit paths if needed.

---

## 5. Use One Shared switchres.ini

RetroArch, GroovyMAME, and manual Switchres batch files may all need access to the same `switchres.ini`.

To avoid maintaining several different copies, keep one main configuration file and reuse it.

Recommended main file:

```text
C:\switchres\switchres.ini
```

### Option A: Copy switchres.ini Manually

You can manually copy the same `switchres.ini` to the folders where RetroArch or GroovyMAME expects it.

This is simple, but it is easy to forget which copy is the newest.

### Option B: Use Symbolic Links

A cleaner method is to create symbolic links from the emulator folders back to the main file.

Example idea:

```text
RetroArch switchres.ini -> C:\switchres\switchres.ini
GroovyMAME switchres.ini -> C:\switchres\switchres.ini
```

Create symbolic links from an Administrator Command Prompt.

Example:

```cmd
mklink "C:\RetroArch\switchres.ini" "C:\switchres\switchres.ini"
mklink "C:\GroovyMAME\switchres.ini" "C:\switchres\switchres.ini"
```

Adjust the paths to match your actual RetroArch and GroovyMAME folders.

A graphical tool such as [Link Shell Extension](https://schinagl.priv.at/nt/hardlinkshellext/linkshellextension.html) can also be used if you prefer.

---

## 6. Configure RetroArch CRT SwitchRes

In RetroArch, go to:

```text
Main Menu -> Settings -> Video -> CRT SwitchRes
```

Enable and configure CRT SwitchRes according to your setup.

![RetroArch CRT SwitchRes Windows Settings](https://github.com/Redemp/VideoAmp_wiki/blob/main/wiki_page_files/images/CRT_Swichres_Windows_Settings.png)

Notes:

- RetroArch CRT SwitchRes can use Switchres logic for mode selection.
- Your GPU/driver still needs to expose or allow the required modes.
- If you use CRT Emudriver, the normal path is still to let VMMaker handle mode/modelist generation.
- If you intentionally use VideoAmp EDID instead, keep the setup simple and understand that this is an optional workflow.

---

## 7. Configure GroovyMAME

Open your `mame.ini` file.

Find:

```ini
# OSD FULL SCREEN OPTIONS
```

Change:

```ini
switchres_ini             0
```

To:

```ini
switchres_ini             1
```

This allows GroovyMAME to use the external `switchres.ini` configuration.

You can also use a symbolic link so GroovyMAME uses the same shared `switchres.ini` as the rest of your setup:

```cmd
mklink "C:\GroovyMAME\switchres.ini" "C:\switchres\switchres.ini"
```

Adjust the path to your real GroovyMAME folder.

Recommended approach for Windows CRT Emudriver users:

```text
Use VMMaker / CRT Emudriver for EDID and modelist generation
Use GroovyMAME / Switchres for game-specific mode selection
Use VideoAmp for analog RGB output, amplification, sync handling, and protection
```

---

## 8. Use Switchres CLI to Launch Windows Games

Switchres CLI can also be used in batch files to switch resolution before launching a Windows game.

This is useful for games that do not have native CRT mode switching support.

### Example 1: Switch Resolution and Launch a Game

Create a text file and rename it to `.bat` when finished.

Example:

```bat
@echo off

REM Change to the game directory
cd /d "C:\Program Files (x86)\Steam\steamapps\common\Andro Dunos II"

REM Switch resolution and launch the game
C:\switchres\switchres.exe 320 240 60 -f 320x240@60 -i C:\switchres\switchres.ini -s -l "\"C:\Program Files (x86)\Steam\steamapps\common\Andro Dunos II\andro dunos ii.EXE\""
```

Notes:

- `-s` switches the resolution.
- `-l` launches a command after switching.
- Keep paths quoted if they contain spaces.

### Example 2: Switch Resolution, Launch Game, Wait, Then Switch Again

Some games may need one mode at launch and another mode after the game window appears.

Examples where this kind of workaround may be useful:

```text
Teenage Mutant Ninja Turtles: Shredder's Revenge
Shadow of the Ninja - Reborn
Fallen Leaf
```

Example batch file:

```bat
@echo off

REM Change to the game directory
cd /d "C:\Games\KAGE Shadow of the Ninja"

REM Set the initial resolution
C:\switchres\switchres.exe 480 270 60 -f 480x270@60 -i C:\switchres\switchres.ini -s

REM Start the game in a separate process
start "" "C:\Games\KAGE Shadow of the Ninja\KAGE Shadow of the Ninja.exe"

REM Wait 20 seconds before switching again
timeout /t 20 /nobreak >nul

REM Switch to the final resolution
C:\switchres\switchres.exe 480 240 60 -f 480x240@60 -i C:\switchres\switchres.ini -s

REM Optional: keep the command window open for debugging
REM pause
```

Alternative using Switchres with `-l` and `start`:

```bat
@echo off

cd /d "C:\Games\KAGE Shadow of the Ninja"

REM Start the game through Switchres
start "" C:\switchres\switchres.exe 480 270 60 -f 480x270@60 -i C:\switchres\switchres.ini -s -l "\"C:\Games\KAGE Shadow of the Ninja\KAGE Shadow of the Ninja.exe\""

REM Wait 20 seconds before switching again
timeout /t 20 /nobreak >nul

REM Switch to final resolution
C:\switchres\switchres.exe 480 240 60 -f 480x240@60 -i C:\switchres\switchres.ini -s

REM pause
```

---

## 9. Batch File Quoting Notes

Windows batch files are sensitive to spaces and special characters in paths.

Correct use of quotes:

```bat
start "" "C:\Program Files (x86)\Steam\steamapps\common\KAGE Shadow of the Ninja\KAGE Shadow of the Ninja.exe"
```

The empty quotes after `start` are the window title:

```bat
start "" "path-to-program.exe"
```

Special characters such as `&`, `#`, `@`, and `$` can also cause problems in batch files.

The `&` character is especially important because it is used to chain commands.

Example folder name:

```text
Pampas & Selene
```

In a batch file, escape it like this if needed:

```text
Pampas ^& Selene
```

Using quotes around full paths usually solves most issues, but some special characters may still need escaping depending on where they appear.

---

## Troubleshooting

### Windows does not show the expected CRT modes

Check:

- Did CRT Emudriver install correctly?
- Did VMMaker generate and install the modelist?
- Is the correct monitor preset selected?
- Is the GPU supported by the CRT Emudriver version you installed?
- Are you using the correct output connector?
- Is VideoAmp EDID disabled or intentionally configured?

For normal CRT Emudriver setups, troubleshoot VMMaker first.

### VideoAmp EDID is enabled but modes are confusing

Avoid having multiple systems manage modes at the same time.

Do not mix all of these unless you know why:

```text
VideoAmp EDID modelines
VMMaker EDID emulation
VMMaker modelist generation
Custom Windows modes
Multiple switchres.ini files
```

For most CRT Emudriver users, the cleaner setup is:

```text
VMMaker handles EDID/modelist/modes
VideoAmp handles analog output/sync/protection
```

### RetroArch or GroovyMAME does not use the expected switchres.ini

Check:

- Is `switchres_ini` enabled in `mame.ini`?
- Is RetroArch pointing to the expected configuration?
- Did you copy or symlink the correct `switchres.ini`?
- Are there multiple conflicting `switchres.ini` files?

### A Windows game launches in the wrong resolution

Check:

- Did the batch file switch to the correct mode before launching?
- Does the game force its own resolution after launch?
- Does the game need a delayed second switch?
- Are the paths quoted correctly?
- Is the game running borderless/windowed instead of exclusive fullscreen?

---

## Quick FAQ

### Is this the recommended CRT Emudriver setup?

No. The recommended CRT Emudriver setup is still to use **VMMaker** for EDID emulation, modelist generation, and mode installation.

This page documents an optional VideoAmp EDID / Switchres workflow for users who deliberately want it.

### Should I avoid VMMaker when using VideoAmp?

No. For CRT Emudriver users, VMMaker is normally the correct tool to use.

VideoAmp EDID can be useful in some special cases, but it should not be treated as a replacement for VMMaker.

### What should VideoAmp do in a CRT Emudriver setup?

VideoAmp is mainly useful for:

```text
RGB amplification
Combined sync handling
Sync polarity selection
Frequency protection
SCART RGB / RGBS / VGA output options
GunCon / GunCon2 sync support
```

### Can I flash only one resolution to VideoAmp?

Yes, if you intentionally want VideoAmp to provide one safe/default display mode.

This can be useful for a simple default Windows desktop mode, but it is not required when VMMaker is handling the display setup.

### Can I still use Switchres CLI with VMMaker?

Yes. VMMaker and Switchres are not enemies.

A normal workflow can be:

```text
VMMaker installs the correct CRT modes
Switchres / GroovyMAME / RetroArch select modes when launching content
```

---

## Availability and Ordering

**njz3** and **Bandicoot** design and build the VideoAmp.

| Model | Price in Europe (excluding shipping) |
|---|---:|
| VideoAmp V5.2 (standard) | **€45** |
| VideoAmp V5.2 Pro | **€55** |

**njz3** confirmed these prices on **22 December 2026**.

### How to Order

To place an order, contact **njz3** using either of the [methods he lists on Arcade-Projects](https://www.arcade-projects.com/threads/vga-video-amplifier-board-for-arcade-monitor-with-sync-filter.24936/post-511211).

- **Discord** · Send a private message to `njz3`.
- **Email** · Write to `videoamp dot info at gmail.com`.

Include your country and the model you want. Ask njz3 to confirm availability and the total cost including shipping. If you live outside the EU, check whether import fees or customs duties apply.

> [!IMPORTANT]
> If you plan to use **SCART OUT and VGA pass-through at the same time**, explicitly request the **VideoAmp V5.2 Pro** when ordering. Only the Pro has the extra amplification for both outputs. With the regular **V5.2**, leave SCART OUT disconnected when using VGA pass-through.

---

## External Links

- [CRT Emudriver & CRT Tools](http://geedorah.com/eiusdemmodi/forum/viewtopic.php?id=295)
- [Switchres releases](https://github.com/antonioginer/switchres/releases)
- [Link Shell Extension](https://schinagl.priv.at/nt/hardlinkshellext/linkshellextension.html)
- [VideoAmp Wiki Home](https://github.com/Redemp/VideoAmp_wiki/wiki)
- [VideoAmp internal EDID emulator usage](https://github.com/Redemp/VideoAmp_wiki/wiki/VideoAmp's-internal-EDID-emulator-usage)
- [VideoAmp - VGA / Analog RGB CRT Interface with Sync Protection and Optional EDID](https://github.com/Redemp/VideoAmp_wiki/wiki/VideoAmp-%E2%80%90-VGA---Analog-RGB-CRT-Interface-with-Sync-Protection-and-Optional-EDID)
