# LARP AMD 4.5.1 — RDNA 4 Crash Fix

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11-blue)](https://www.microsoft.com/windows)
[![GPU](https://img.shields.io/badge/GPU-AMD%20RDNA%204-red)](https://www.amd.com/)
[![Version](https://img.shields.io/badge/LARP-4.5.1-informational)](https://github.com/iceboerg00/larp-amd)
[![License](https://img.shields.io/badge/License-GPL--3.0--or--later-green)](https://www.gnu.org/licenses/gpl-3.0.html)

**Unofficial community fix for AMD RDNA 4 (Radeon RX 9000) shader compilation crashes in LARP AMD 4.5.1.**

This repository contains a modified LARP executable intended to fix an access violation occurring inside the AMD shader compiler during pipeline compilation.

> [!WARNING]
> This is an unofficial community modification. It is not affiliated with or endorsed by AMD, the game developers, or the official LARP maintainers.

---

## Table of Contents

- [Overview](#overview)
- [The Problem](#the-problem)
- [Technical Fix](#technical-fix)
- [Installation](#installation)
- [Updating an Existing Installation](#updating-an-existing-installation)
- [First Launch](#first-launch)
- [Compatibility and Testing](#compatibility-and-testing)
- [File Verification](#file-verification)
- [Reporting Issues](#reporting-issues)
- [Credits and License](#credits-and-license)

## Overview

| Component | Details |
|---|---|
| Base version | LARP AMD 4.5.1 |
| Target architecture | AMD RDNA 4 |
| Tested GPU | Radeon RX 9060 XT 16GB |
| Driver | Adrenalin 32.0.32029.2010 |
| Operating system | Windows 11 x64 |
| Build date | December 7, 2026 |

## The Problem

On some AMD RDNA 4 graphics cards, LARP AMD 4.5.1 can crash during shader translation or graphics pipeline compilation.

Observed crash information:

| Field | Value |
|---|---|
| Module | `amdxc64.dll` |
| Exception | `0xC0000005` (Access Violation) |
| Observed offset | `0x861b9f` |

The crash can cause LARP to close unexpectedly during shader or pipeline compilation.

## Technical Fix

The modification targets the DXIL optimizer:

```text
crates/larp-shader/src/emit/bitcode/opt.rs
```

It prevents an incorrect optimization that merges a non-uniform descriptor heap handle index with a uniform handle index when both indices have the same value.

The fix was ported to LARP 4.5.1 from the upstream change:

- [gamingwithhomie/larp — PR #1723](https://github.com/gamingwithhomie/larp/pull/1723)
- [Original LARP AMD repository](https://github.com/iceboerg00/larp-amd)

This is a shader compiler correction. It does not modify AMD drivers, GPU frequencies, or graphics settings.

## Installation

1. Download this repository using **Code → Download ZIP**.
2. Extract the archive into a folder of your choice.
3. Run `configure.cmd`.
4. Select the game directory containing `game_scarlett_master.exe`.
5. Run `launcher.cmd`.
6. Configure your settings and start the game.

### Available launch scripts

| File | Description |
|---|---|
| `launcher.cmd` | Opens the graphical launcher |
| `configure.cmd` | Configures the game directory |
| `series-x.cmd` | Launches using the Xbox Series X profile |
| `series-s.cmd` | Launches using the Xbox Series S profile |

> [!IMPORTANT]
> Keep `bin\larp.exe` and `bin\shader-replace` together. They must come from the same package.

## Updating an Existing Installation

If you already have LARP AMD 4.5.1 installed:

1. Back up your existing `bin\larp.exe`.
2. Download the patched executable from this repository.
3. Replace only the existing `bin\larp.exe`.

**Do not overwrite your entire installation.** Doing so may replace your existing `options.ini` and `bindings.ini` configuration files.

## First Launch

After installing the fix, LARP may retranslate shaders and rebuild graphics pipelines.

This is expected because the shader cache depends on the translator's code.

- The first launch may take considerably longer.
- Do not interrupt shader compilation.
- Subsequent launches should reuse the generated cache.

If you previously forced `wave_lanes=32` in `options.ini`, restore it to `default`.

## Compatibility and Testing

### Tested configuration

| Component | Configuration |
|---|---|
| GPU | AMD Radeon RX 9060 XT 16GB |
| Architecture | RDNA 4 |
| CPU | AMD Ryzen 7 7800X3D |
| Driver | 32.0.32029.2010 |
| OS | Windows 11 x64 — Build 26300 |
| LARP | AMD 4.5.1 |

The patched executable was compiled locally on December 7, 2026, from upstream commit `f074d77`.

### Untested hardware

The following GPU families have not been validated with this build:

- Radeon RX 9070 / RX 9070 XT
- Radeon RX 7000 series
- Radeon RX 6000 series
- NVIDIA GPUs

Compatibility with other configurations is not guaranteed.

## File Verification

**Patched executable SHA-256:**

```text
cc42a990904a6df7a70b89c63437825644719757631905f9479ee4b990bb7793
```

You can verify the downloaded executable on Windows with:

```powershell
Get-FileHash ".\bin\larp.exe" -Algorithm SHA256
```

The resulting hash should match the value above.

## Reporting Issues

If you encounter crashes, graphical glitches, or unexpected behavior, please [open a GitHub issue](https://github.com/L1xRyze/LARP-AMD-RDNA4-Fix/issues).

Include the following information:

- Exact GPU model.
- AMD driver version.
- CPU model.
- Windows version and build.
- When the crash occurs.
- `logs\play.log`, if available.
- Crash code and affected module, if known.

Feedback from other RDNA 4 users is particularly appreciated.

## Credits and License

### Credits

- [iceboerg00/larp-amd](https://github.com/iceboerg00/larp-amd) — Original LARP AMD project.
- [gamingwithhomie/larp#1723](https://github.com/gamingwithhomie/larp/pull/1723) — Reference shader optimizer fix.

### License

The upstream LARP source project is licensed under **GPL-3.0-or-later**.

This repository contains an unofficial modification. Third-party binaries and libraries remain subject to their respective licenses and redistribution terms.

---

**Found this fix useful?** Please share your hardware configuration and test results. Additional feedback helps determine whether the fix works across other AMD RDNA 4 graphics cards.
