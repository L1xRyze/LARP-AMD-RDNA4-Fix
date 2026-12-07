# LARP AMD 4.5.1 — RDNA 4 Fix

An unofficial patched build of LARP AMD 4.5.1 addressing AMD RDNA 4 shader compilation crashes.

This project provides a modified executable and the complete runtime package required to run LARP.

> **Important:** This is an unofficial community fix. It is not affiliated with or endorsed by AMD, the game developers, or the original LARP maintainers.

---

## Documentation Hub

| Resource | Description |
|---|---|
| [Build Information](BUILD.txt) | Patch details, compiler information, source commit and SHA-256 |
| [Original LARP AMD](https://github.com/iceboerg00/larp-amd) | Upstream project |
| [Reference Fix — PR #1723](https://github.com/gamingwithhomie/larp/pull/1723) | Original optimizer correction |
| [Issue #371](https://github.com/iceboerg00/larp-amd/issues/371) | Related AMD RDNA 4 crash report |
| [GitHub Issues](https://github.com/L1xRyze/LARP-AMD-RDNA4-Fix/issues) | Report problems with this build |

---

## Overview

| Component | Configuration |
|---|---|
| LARP version | AMD 4.5.1 |
| Target GPUs | AMD RDNA 4 — Radeon RX 9000 |
| Tested GPU | Radeon RX 9060 XT 16GB |
| CPU | Ryzen 7 7800X3D |
| Driver | Adrenalin 32.0.32029.2010 |
| OS | Windows 11 x64 |
| Build date | December 7, 2026 |

---

## The Problem

Some AMD RDNA 4 graphics cards can experience crashes during shader or graphics pipeline compilation.

Observed crash:

| Field | Value |
|---|---|
| Module | `amdxc64.dll` |
| Exception | `0xC0000005` |
| Offset | `0x861b9f` |

The crash can occur during shader compilation or game startup.

## Quick Start

> **Important:** This repository contains the complete LARP runtime package. Do not extract only `larp.exe` into an empty folder.

1. Download the repository using **Code → Download ZIP**.
2. Extract the archive.
3. Run `configure.cmd`.
4. Select the game folder containing `game_scarlett_master.exe`.
5. Run `launcher.cmd`.
6. Configure your settings and launch the game.

### Direct launch

| Script | Profile |
|---|---|
| `series-x.cmd` | Xbox Series X |
| `series-s.cmd` | Xbox Series S |

Keep the entire package together, especially:

- `bin\larp.exe`
- `bin\shader-replace`
- Other runtime dependencies inside `bin\`

Do not mix files from different LARP packages.

---

## Fast Self-Diagnosis

| Symptom | Explanation |
|---|---|
| `0xC0000005` in `amdxc64.dll` | AMD shader compiler crash addressed by this patch |
| Crash during first shader compilation | Check whether the patched executable is installed correctly |
| Missing replacement shaders | Make sure `larp.exe` is inside the complete runtime package |
| Long first launch | Shader translation and pipeline cache regeneration may be required |

If the crash persists, collect the logs before reporting the issue.

---

## Technical Details

The patch modifies the DXIL optimizer:

`crates/larp-shader/src/emit/bitcode/opt.rs`

It prevents an incorrect optimization that merges a non-uniform descriptor heap handle index with an equal uniform handle index.

The correction is based on:

- [gamingwithhomie/larp — PR #1723](https://github.com/gamingwithhomie/larp/pull/1723)
- Original AMD implementation: [iceboerg00/larp-amd](https://github.com/iceboerg00/larp-amd)

The patched executable was compiled from upstream commit `f074d77`.

---

## Existing Installation

If you already have LARP AMD 4.5.1 installed:

1. Back up your existing `bin\larp.exe`.
2. Replace it with the patched executable.
3. Keep your existing configuration files.

Do not overwrite your entire installation if you want to preserve `options.ini` and `bindings.ini`.

---

## First Launch and Shader Cache

The first launch after applying the patch may take longer than usual.

LARP may need to:

- Retranslate shaders.
- Rebuild graphics pipelines.
- Regenerate its shader cache.

Do not interrupt this process.

If `wave_lanes=32` was previously forced in `options.ini`, restore the default value.

---

## Compatibility

**Confirmed test configuration:**

- AMD Radeon RX 9060 XT 16GB
- AMD Adrenalin 32.0.32029.2010
- AMD Ryzen 7 7800X3D
- Windows 11 x64

Other Radeon RX 9000 cards have not yet been independently validated with this build.

Compatibility with other GPUs is not guaranteed.

## File Verification

Patched executable SHA-256:

```text
CC42A990904A6DF7A70B89C63437825644719757631905F9479EE4B990BB7793
```

Verify using PowerShell:

```powershell
Get-FileHash ".\bin\larp.exe" -Algorithm SHA256
```

---

## Reporting Bugs

If you experience a crash or unexpected behavior, open a [GitHub Issue](https://github.com/L1xRyze/LARP-AMD-RDNA4-Fix/issues).

Please include:

- GPU model
- Driver version
- CPU
- Windows version
- Error code and affected module
- `logs\play.log`, if available

Testing feedback from other RDNA 4 users is welcome.

---

## Credits and License

- [iceboerg00/larp-amd](https://github.com/iceboerg00/larp-amd) — Original LARP AMD project and maintenance.
- [gamingwithhomie/larp#1723](https://github.com/gamingwithhomie/larp/pull/1723) — Original DXIL optimizer fix.
- **L1xRyze** — RDNA4 patch integration, compilation, packaging, and testing of the unofficial community build.

The upstream source project is licensed under GPL-3.0-or-later. Third-party components remain subject to their respective licenses.

---

**Community testing is welcome.** Please share your GPU and driver version if you successfully use this fix.
