# LARP AMD 4.5.1 — RDNA 4 Fix

An unofficial patched build of LARP AMD 4.5.1 that fixes a crash of AMD Radeon RX 9000 (RDNA 4) cards while shaders and pipelines are compiled.

> **Important:** This is an unofficial community fix. It is not affiliated with or endorsed by AMD, the game developers, or the LARP AMD maintainers.
>
> **Tested only on an RX 9060 XT 16 GB.** Other RX 9000 cards have not been validated yet.

---

## Documentation Hub

| Resource | Description |
|---|---|
| [Latest release](https://github.com/L1xRyze/LARP-AMD-RDNA4-Fix/releases/latest) | Download the ready-to-run package |
| [BUILD.txt](BUILD.txt) | Patch details, compiler, source commit, SHA-256 (English and French) |
| [rdna4-fix.diff](rdna4-fix.diff) | The source change (apply on `iceboerg00/larp-amd` commit `f074d77`) |
| [LICENSE](LICENSE) | GNU GPL version 3 (the project is GPL-3.0-or-later) |
| [Original LARP AMD](https://github.com/iceboerg00/larp-amd) | Upstream project |
| [Reference fix — PR #1723](https://github.com/gamingwithhomie/larp/pull/1723) | Original optimizer correction |
| [larp-amd#371](https://github.com/iceboerg00/larp-amd/issues/371) | Write-up of the RDNA 4 crash and of this fix |
| [larp-amd#377](https://github.com/iceboerg00/larp-amd/issues/377) | Announcement and test reports |
| [Issues](https://github.com/L1xRyze/LARP-AMD-RDNA4-Fix/issues) | Report problems with this build |

---

## The Problem

On Radeon RX 9000 cards, LARP AMD 4.5.1 can close itself while it builds pipelines, within the first minutes after start, with exit code `-1073741819`. `logs\play.log` and `data\7952987A\crashes.log` show:

```text
larp: unhandled exception 0xc0000005 at amdxc64.dll+0x861b9f (read 0x8: nothing mapped there)
```

Clearing the shader cache does not help.

**Cause:** LARP's DXIL optimizer merged two equal descriptor heap indices, one used by a handle marked non-uniform and one used by a uniform handle, in one compute program (`#c1eee35dbc50a9ef`). The DXIL is valid, but AMD's shader compiler (`amdxc64.dll`) crashes on it. The patch keeps the two indices apart. Nothing is turned off.

**Cost:** every shader of the game (25,692 programs, 64-lane waves) was translated with the official 4.5.1 code and with the patch. 24,312 come out byte-identical. The other 1,380 get +0.07% instructions on average (at most +1.7%, on a few small pixel shaders), and the 1,076 mixed heap indices of the original are all gone. In the game, this build runs within about 1% of LARP AMD 4.5 with the same settings, which is the noise level (see [Performance](#performance)).

---

## Quick Start (new installation)

1. Download `larp-amd-4.5.1-rdna4-fix-v1.0.3.zip` from the [latest release](https://github.com/L1xRyze/LARP-AMD-RDNA4-Fix/releases/latest). Do not use **Code → Download ZIP**.
2. Extract the archive.
3. Run `configure.cmd` and select the game folder containing `game_scarlett_master.exe`.
4. Run `launcher.cmd`, or start directly with `series-x.cmd` / `series-s.cmd`.

Keep the whole package together (`bin\larp.exe`, `bin\shader-replace`, the other files of `bin\`). Do not mix files from different LARP packages.

## Existing 4.5.1 installation

1. Close the game.
2. Rename your `bin\larp.exe` to `larp.exe.4.5.1-original` (your backup).
3. Copy the patched `bin\larp.exe` from the release into your `bin` folder.
4. In your `options.ini`, set `gpu_debug = off` (or launcher → **Troubleshooting** → **GPU crash data: Off**). The package does this for a new installation; see [Performance](#performance).
5. Check the executable (next section).

Do not extract the whole package over your installation: `options.ini` and `bindings.ini` would be replaced. Saves and settings are not touched.

## Check the executable

```powershell
Get-FileHash .\bin\larp.exe -Algorithm SHA256
```

Expected:

```text
CC42A990904A6DF7A70B89C63437825644719757631905F9479EE4B990BB7793
```

---

## First Launch

Because the shader translator changed, LARP translates every shader again and builds every pipeline again, once. This took about 18 minutes on the tested RX 9060 XT; later starts take seconds. The game may stay on its start screen meanwhile: this is expected. You do not need to delete the cache.

If you had set `wave_lanes = 32` in `options.ini` as a workaround, set it back to `default`.

---

## Performance

Measured in the game on the tested PC (RX 9060 XT 16 GB, Ryzen 7 7800X3D, 2560x1440, FSR balanced, same save and same view, one setting changed at a time). Game frames a second:

| Settings | fps |
|---|---|
| Defaults of the official 4.5.1: frame-rate cap 30, `gpu_debug = on` | 29.7 |
| + frame-rate cap 60 | 32.0 and 31.5 (two runs) |
| + `gpu_debug = off` (**the default from v1.0.3**) | **36.3 and 36.6** (two runs) |
| LARP AMD 4.5 with its own defaults (cap 60, `gpu_debug = off`) | 36.8 |

- **GPU crash data** (`gpu_debug`) is on in the official 4.5.1. It puts a marker before each of the game's draws and dispatches, and cost about 13% on this card (about 4.3 ms a frame). From v1.0.3 it is **off by default**. Turn it on only to report a GPU crash (`device removed`, `device hung`): then `play.log` names the shader the card stopped in, and the RX 6000 world-entry crash fix can learn from the crash.
- **Frame-rate cap**: the game's own cap is 30. `options.ini` leaves it to the game's settings (`frame_rate = default`): F10, or the launcher's **Game** tab → **Frame-rate cap**, which offers 60. If your card has headroom above 30, set 60.
- **4.5 against this build**: 4.5's `larp.exe` and shaders ran within about 1% of this build's with the same settings. The patch costs nothing measurable.
- **FSR frame generation 2x** (cap 60, `gpu_debug = off`): paced by larp (`fg_proxy = off`, the 4.5.1 default), 31.5 game frames a second; through AMD's swap chain (`fg_proxy = on`: launcher → **Troubleshooting** → **Frame generation pacing**), 34.7. The 4.5.1 notes say AMD's swap chain can stutter or flicker on some PCs. On this PC, 4.5's FSR 4.0 frame generation through AMD's swap chain lost the card twice; 4.5.1 uses FSR 3.1 there.

One PC, about a minute of the same view per run; two runs of the same setting differ by 0.5 fps at most.

---

## Fast Self-Diagnosis

| What you see | What it means |
|---|---|
| `0xc0000005 at amdxc64.dll+0x861b9f`, and `crashes.log` shows `larp.exe+0x3f58f6`, `+0x3b5320`, `+0x3ee1e3`, `+0x337e08` | These are addresses of the **original** 4.5.1 `larp.exe`: the patched executable is not the one that ran. Check the SHA-256 above. |
| `0xc0000005 at amdxc64.dll+0x861b9f` with the patched executable (SHA-256 checked) | Not expected: please open an issue with your logs. |
| A crash at an address in `larp.exe` itself | A different problem: please report it with `crashes.log`. |
| Long first launch | Normal: shaders and pipelines are rebuilt once. |
| Fewer fps than with LARP AMD 4.5 | Mostly two defaults of the official 4.5.1: GPU crash data on (`gpu_debug = on`, about −13% on the tested card) and a frame-rate cap of 30. Set `gpu_debug = off` (the default from v1.0.3) and a cap of 60 if your card has headroom. See [Performance](#performance). |
| F10 says *Intel XeSS frame generation is on (chosen in the launcher), waiting for the upscaler's frames*, F9 shows *XeSS (waiting)*, F10's frame generation does nothing | Not caused by the patch, same in the official 4.5.1. XeSS frame generation is on by default (`options.ini`: `xess_fg = 2`) and takes its frames from larp's upscaler: with the upscaler set to the game's own (`Off`), or to DLSS on an AMD card, it waits forever. Pick **FSR** as upscaler (F10, or the launcher's Game tab), or set `xess_fg = off` to use F10's FSR frame generation. From v1.0.2, the console window warns about it at start. |
| `device removed` / `device hung` (`0x887A0005`, `0x887A0006`) | To report it, set `gpu_debug = on` first (launcher → Troubleshooting → GPU crash data: On), make the crash happen again, then **Zip logs for a report**: only then does `play.log` name the shader. |
| Crashes in a different place each time (`SDL3.dll`, `larp.exe`, a blue screen in `dxgmms2.sys`) | Not the RDNA 4 crash. Check the system's stability under a long all-core load (Windows' WHEA-Logger events, BIOS defaults without XMP/EXPO or overclock, `compile_threads = 4` in `options.ini`) and report it with the logs. |

---

## Compatibility

| Card | Status |
|---|---|
| RX 9060 XT 16 GB, Adrenalin 32.0.32029.2010, Windows 11 | Tested: the crash is gone; all 25,697 pipelines of the game build offline; first start and a 50-minute session without a recorded crash; frame rate measured (see [Performance](#performance)) |
| RX 9070 / 9070 XT | Not validated yet. In larp-amd#377, one RX 9070 XT report came from the original `larp.exe`; with the patched one, the same PC crashed in its gamepad thread (`SDL3.dll`), not in shader compilation, which does not tell whether the patch works there |
| RX 7000, RX 6000, NVIDIA | Not tested |

This fix does not address DXGI errors (`0x887A0004`, `0x887A0001`), device-removed crashes or other GPU problems.

---

## Source, building and license

The patched `larp.exe` is built from [iceboerg00/larp-amd](https://github.com/iceboerg00/larp-amd) commit `f074d77` (tag `v2026.12.06-amd-4.5.1`) plus [`rdna4-fix.diff`](rdna4-fix.diff), which changes one file: `crates/larp-shader/src/emit/bitcode/opt.rs`.

```powershell
git clone https://github.com/iceboerg00/larp-amd
cd larp-amd
git checkout f074d77
git apply path\to\rdna4-fix.diff
cargo build --release -p larp --locked
```

Built with Rust 1.98.1 and MSVC on Windows x64. The project is licensed under GPL-3.0-or-later ([LICENSE](LICENSE)). Third-party components in `bin\` remain under their own licenses.

The package's other changes to the official 4.5.1 are scripts and settings only (`options.ini`, `bin\launch.ps1`, `bin\launcher.ps1`): [BUILD.txt](BUILD.txt) lists them.

---

## Reporting Bugs

Open an [issue](https://github.com/L1xRyze/LARP-AMD-RDNA4-Fix/issues) with:

- GPU model, driver version, CPU, Windows version;
- the SHA-256 of `bin\larp.exe` (command above);
- `data\7952987A\crashes.log` and `logs\play.log` (the launcher's **Zip logs for a report** gathers them);
- for a GPU crash (`device removed`): logs made with `gpu_debug = on`.

`play.log` is written anew at every start: copy it before you start the game again.

---

## Credits

- [iceboerg00/larp-amd](https://github.com/iceboerg00/larp-amd) — LARP AMD project and maintenance.
- [gamingwithhomie/larp#1723](https://github.com/gamingwithhomie/larp/pull/1723) — Original DXIL optimizer fix.
- **L1xRyze** — RDNA 4 patch integration, build, packaging and testing of this community build.
