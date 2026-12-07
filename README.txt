# LARP AMD 4.5.1 — Unofficial RDNA 4 Fix

An unofficial community fix for **LARP AMD 4.5.1**, designed to address shader and pipeline compilation crashes on AMD RDNA 4 graphics cards (Radeon RX 9000 series).

**Tested GPU:** AMD Radeon RX 9060 XT 16GB  
**LARP version:** AMD 4.5.1  
**Operating system:** Windows 11 x64  
**Driver:** AMD Adrenalin 32.0.32029.2010

> ⚠️ This is an unofficial modified build. It is not developed, endorsed, or maintained by the official LARP developers.

## Table of Contents

- [The Problem](#the-problem)
- [Technical Details](#technical-details)
- [Download and Installation](#download-and-installation)
- [Updating an Existing Installation](#updating-an-existing-installation)
- [First Launch](#first-launch)
- [Compatibility and Testing](#compatibility-and-testing)
- [Reporting Issues](#reporting-issues)
- [Credits and License](#credits-and-license)

## The Problem

On some AMD RDNA 4 graphics cards, particularly Radeon RX 9000 GPUs, LARP AMD 4.5.1 can crash during shader or graphics pipeline compilation.

The observed crash:

- **Module:** `amdxc64.dll`
- **Exception:** `0xC0000005` (Access Violation)
- **Observed offset:** `0x861b9f`

This can cause the application to close unexpectedly while shaders are being compiled or while the game is loading.

## Technical Details

The fix modifies LARP's DXIL optimizer:

`crates/larp-shader/src/emit/bitcode/opt.rs`

The change prevents an incorrect optimization that merges the index of a non-uniform descriptor heap handle with the index of a uniform handle when both indices have the same value.

The fix was ported to version 4.5.1 from the upstream change:

- [gamingwithhomie/larp PR #1723](https://github.com/gamingwithhomie/larp/pull/1723)
- [Original LARP AMD repository](https://github.com/iceboerg00/larp-amd)

This is a shader compiler fix. It does not involve GPU overclocking, graphics settings, or AMD driver modifications.

## Download and Installation

1. Open this repository: https://github.com/L1xRyze/LARP-AMD-RDNA4-Fix
2. Click **Code → Download ZIP**.
3. Extract the entire archive into a folder of your choice.
4. Run `configure.cmd`.
5. Select the game folder containing `game_scarlett_master.exe`.
6. Run `launcher.cmd`.
7. Configure your settings and start the game.

You can also launch the game directly:

- `series-x.cmd` — launches using the Xbox Series X profile.
- `series-s.cmd` — launches using the Xbox Series S profile.

**Important:** Keep `bin\larp.exe` together with the `bin\shader-replace` folder. Both must come from the same package.

## Updating an Existing Installation

If you already have LARP AMD 4.5.1 installed:

1. Back up your existing `bin\larp.exe`.
2. Download the patched `bin\larp.exe` from this repository.
3. Replace your existing executable with the patched one.

Do not overwrite your entire existing installation if you want to preserve your settings. Your `options.ini` and `bindings.ini` files may otherwise be replaced.

## First Launch

After installing the fix, LARP may retranslate shaders and rebuild its pipelines.

This is expected because the shader cache depends on the translator's code.

- The first launch may take significantly longer.
- Avoid interrupting shader compilation.
- Subsequent launches should reuse the generated cache.

If you previously forced `wave_lanes=32` in `options.ini`, restore it to `default`.

## Compatibility and Testing

| Component | Tested configuration |
|---|---|
| GPU | Radeon RX 9060 XT 16GB |
| Architecture | AMD RDNA 4 |
| Driver | 32.0.32029.2010 |
| CPU | Ryzen 7 7800X3D |
| OS | Windows 11 x64, build 26300 |
| LARP | AMD 4.5.1 |

The patched executable was locally compiled on December 7, 2026, from upstream commit `f074d77`.

**SHA-256 of the patched executable:**

`cc42a990904a6df7a70b89c63437825644719757631905f9479ee4b990bb7793`

Other GPUs, including RX 9070, RX 9070 XT, RX 7000 and RX 6000 series, have not been validated with this build.

Compatibility with other graphics cards is therefore not guaranteed.

## Reporting Issues

If you still experience crashes or graphical problems, please [open a GitHub issue](https://github.com/L1xRyze/LARP-AMD-RDNA4-Fix/issues).

Please include:

- Exact GPU model.
- AMD driver version.
- CPU and Windows version.
- When the issue occurs.
- `logs\play.log`, if available.
- Crash error code or affected module.

Feedback from users with other RDNA 4 graphics cards is especially valuable.

## Credits and License

- **LARP AMD:** [iceboerg00/larp-amd](https://github.com/iceboerg00/larp-amd)
- **Reference fix:** [gamingwithhomie/larp#1723](https://github.com/gamingwithhomie/larp/pull/1723)
- **Source project license:** GPL-3.0-or-later.

This repository is an unofficial community adaptation intended to document and share the RDNA 4 fix. It is not affiliated with the game developers, AMD, or the official LARP maintainers.

Third-party components remain subject to their respective licenses.

---

**If this fix works for you, please share your GPU model, driver version and results. Your feedback can help validate compatibility with additional graphics cards.**
