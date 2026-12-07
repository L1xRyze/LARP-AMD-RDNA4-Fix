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

---

## Quick Start (new installation)

1. Download `larp-amd-4.5.1-rdna4-fix-v1.0.1.zip` from the [latest release](https://github.com/L1xRyze/LARP-AMD-RDNA4-Fix/releases/latest). Do not use **Code → Download ZIP**.
2. Extract the archive.
3. Run `configure.cmd` and select the game folder containing `game_scarlett_master.exe`.
4. Run `launcher.cmd`, or start directly with `series-x.cmd` / `series-s.cmd`.

Keep the whole package together (`bin\larp.exe`, `bin\shader-replace`, the other files of `bin\`). Do not mix files from different LARP packages.

## Existing 4.5.1 installation

1. Close the game.
2. Rename your `bin\larp.exe` to `larp.exe.4.5.1-original` (your backup).
3. Copy the patched `bin\larp.exe` from the release into your `bin` folder.
4. Check it (next section).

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

## Fast Self-Diagnosis

| What you see | What it means |
|---|---|
| `0xc0000005 at amdxc64.dll+0x861b9f`, and `crashes.log` shows `larp.exe+0x3f58f6`, `+0x3b5320`, `+0x3ee1e3`, `+0x337e08` | These are addresses of the **original** 4.5.1 `larp.exe`: the patched executable is not the one that ran. Check the SHA-256 above. |
| `0xc0000005 at amdxc64.dll+0x861b9f` with the patched executable (SHA-256 checked) | Not expected: please open an issue with your logs. |
| A crash at an address in `larp.exe` itself | A different problem: please report it with `crashes.log`. |
| Long first launch | Normal: shaders and pipelines are rebuilt once. |

---

## Compatibility

| Card | Status |
|---|---|
| RX 9060 XT 16 GB, Adrenalin 32.0.32029.2010, Windows 11 | Tested: the crash is gone; all 25,697 pipelines of the game build offline; first start and a 50-minute session without a recorded crash |
| RX 9070 / 9070 XT | Not validated yet. The first RX 9070 XT report in larp-amd#377 was made with the original `larp.exe`, so it does not tell whether the patch works there |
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

---

## Reporting Bugs

Open an [issue](https://github.com/L1xRyze/LARP-AMD-RDNA4-Fix/issues) with:

- GPU model, driver version, CPU, Windows version;
- the SHA-256 of `bin\larp.exe` (command above);
- `data\7952987A\crashes.log` and `logs\play.log`.

`play.log` is written anew at every start: copy it before you start the game again.

---

## Credits

- [iceboerg00/larp-amd](https://github.com/iceboerg00/larp-amd) — LARP AMD project and maintenance.
- [gamingwithhomie/larp#1723](https://github.com/gamingwithhomie/larp/pull/1723) — Original DXIL optimizer fix.
- **L1xRyze** — RDNA 4 patch integration, build, packaging and testing of this community build.
