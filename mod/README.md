# Far Cry 2 VR

> ### ⏸️ Paused (2026-09-23)
>
> **There is already a VR mod for Far Cry 2: [FarCry2VR](https://github.com/Braxusx/FarCry2VR)** by Braxus. Use that one.
>
> Work on this project is paused. Everything here stays as it was for anyone who wants to read it.

A work-in-progress **VR support mod for Far Cry 2** (2008, Ubisoft Montreal —
**Dunia Engine**), aiming at full stereo rendering with head tracking in a PC VR
headset via SteamVR.

## ⚠️ What this mod is — and what it is not

**What it is (v0.1.x):** a developer alpha that proves the two hard parts work:

- **We control the game camera.** The mod intercepts the engine's camera
  matrices on the render path and can move the eye point per frame (visible as
  stereo "wiggle" test modes on the flat monitor).
- **The game reaches SteamVR.** The mod captures each rendered frame and
  submits it to the SteamVR compositor from inside the 32-bit game process, so
  the game screen appears in a connected headset.

**New in v0.2.0-alpha — the first headset run (2026-09-10):**

- It **is** stereoscopic 3D in the headset now: left and right eyes are
  submitted in matched pairs.
- **Head rotation works** — turning your head turns the picture.

**What it is NOT (yet):**

- **Nothing behind you is drawn.** The engine still decides what to draw from
  the mouse camera, so looking over your shoulder shows only ground and sky
  until you turn with the mouse. This is the number-one job.
- **The weapon has the wrong eye separation** — you see two guns at a realistic
  IPD — and world scale cannot be judged until that is fixed.
- It is **not a finished, playable VR experience**, and it does not change the
  game's controls, HUD, or comfort options in any way.

## 🤢 Caution: unfinished — may cause severe motion sickness

This mod is **unfinished** and in active development. Using it in a headset may
cause **severe motion sickness and discomfort**: anything behind you is simply
not drawn, so turning your head reveals empty ground and sky, and the weapon is
drawn at the wrong depth. Try it seated, take it off at the first sign of
discomfort, and treat every release as an experiment until this caution is
removed.

## Requirements

- A legitimate copy of **Far Cry 2** (tested: Steam build, patch 1.03).
  This mod contains and redistributes **no game files**.
- **SteamVR** and a PC VR headset (tested target: Quest 3 via Virtual Desktop).
- Windows 10/11.

## Install

1. Download the latest release ZIP from this repository's Releases page.
2. Copy `winmm.dll` and `openvr_api.dll` into the game's `bin` folder
   (next to `FarCry2.exe`), e.g.
   `...\Steam\steamapps\common\Far Cry 2\bin\`.
3. Start SteamVR.
4. **Launch `bin\FarCry2.exe` directly** (not through the Steam library — with
   SteamVR running, Steam's Desktop Game Theatre can hang the launch on the
   "Launching…" popup).
5. In the main menu or in game, press **F10**.

**Uninstall:** delete the two DLLs from the `bin` folder. The game is untouched
otherwise.

## Hotkeys

| Key | Action |
|---|---|
| **F10** | Toggle the SteamVR bridge (game screen in the headset) |
| **F5** | Toggle the stereo camera override (flat-monitor test) |
| **F6 / F7** | Decrease / increase eye separation |
| **F8** | Cycle eye mode: wiggle → left → right |
| **F9** | Experimental: also offset rigid view matrices |

Diagnostics are logged to `%LOCALAPPDATA%\FC2VR\fc2vr.log`.

## How it works (short version)

The mod is a `winmm.dll` proxy that loads inside the game, hooks the Direct3D 9
device, classifies the engine's shader-constant matrix uploads to find the
real camera every frame, and rewrites those uploads to move the eye. For the
headset path it copies the rendered backbuffer into a Direct3D 11 texture and
submits it to the SteamVR compositor through the OpenVR API. Full technical
detail lives in the sibling folders below.

## The folders for Far Cry 2 VR

Everything for this game lives in one repository, one folder per job — so you
always know where to look. You are in **`mod/`**.

| Folder | What lives here |
| --- | --- |
| **`mod/`** ← you are here | The mod itself — releases and install instructions. |
| [`dev-archive/`](../dev-archive/) | Full development history — snapshots, probes, dead ends, raw recon. |
| [`modding-notes/`](../modding-notes/) | Readable field notes / progress ledger. |
| [staging/far-cry-2-vr](https://github.com/TefMeister/staging/tree/main/far-cry-2-vr) 🔒 | **Private** — unverified WIP builds, cross-machine handoff. |
| [`engine-research/`](../engine-research/) | Distilled engine reference (dossier) + reusable VR RE playbook. |
| [`external-research/`](../external-research/) | Ongoing public-research leads, gathered separately from hands-on modding work. |

## Third-party components

- **MinHook** by Tsuda Kageyu and contributors (BSD-2-Clause) — function hooking.
- **OpenVR API** by Valve (BSD-3-Clause) — SteamVR interface; `openvr_api.dll`
  is redistributed in releases under its license.

License texts are included with every release. Everything **we** wrote is free
to use and modify with credit — see [CONTRIBUTING.md](CONTRIBUTING.md).

## Credits

See [CREDITS.md](CREDITS.md) — this project stands on community
reverse-engineering and open-source tools, and we credit everyone, including
inspirations. If you should be credited and aren't, open a GitHub issue and we
will fix it as soon as possible.

## Contributing & policy

See [CONTRIBUTING.md](CONTRIBUTING.md) for the project's rules: study-not-copy,
no game assets ever, credit everyone, and a no-questions removal policy for
rights holders.

## Legal

This is a non-commercial fan mod. It requires owning a legitimate copy of
Far Cry 2, includes no original game assets, and redistributes none. All rights
to Far Cry 2 and the Dunia Engine belong to Ubisoft.
