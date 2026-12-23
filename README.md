# jeanreng/mgba-splitscreen

**Fork of** [Spuds0588/mgba-splitscreen](https://github.com/Spuds0588/mgba-splitscreen) focused on the **RetroArch (libretro) core**.

This is **not** a rework of the web app or the standalone desktop/Android apps. Those live upstream. This fork adds RetroArch-oriented multiplayer save and link-cable behavior on top of the original splitscreen core (base commit `a8cb708`).

## Download a core

Prebuilt from this tree (per-player saves + live link mask). Drop the file into RetroArch's `cores/` folder and restart RetroArch. These builds are **not** in the official Core Downloader.

| Platform | Download | Install into |
|----------|----------|----------------|
| Linux x86_64 | [mgba_splitscreen_libretro.so](https://github.com/jeanreng/mgba-splitscreen/raw/refs/heads/master/cores/linux-x86_64/mgba_splitscreen_libretro.so) | `~/.config/retroarch/cores/` (Flatpak: `~/.var/app/org.libretro.RetroArch/config/retroarch/cores/`) |
| Linux aarch64 (ARM64, Pi 4/5, etc.) | [mgba_splitscreen_libretro.so](https://github.com/jeanreng/mgba-splitscreen/raw/refs/heads/master/cores/linux-aarch64/mgba_splitscreen_libretro.so) | same as Linux above |
| Windows x86_64 | [mgba_splitscreen_libretro.dll](https://github.com/jeanreng/mgba-splitscreen/raw/refs/heads/master/cores/windows-x86_64/mgba_splitscreen_libretro.dll) | `cores\` next to `retroarch.exe` |
| Android arm64 (most phones) | [mgba_splitscreen_libretro_android.so](https://github.com/jeanreng/mgba-splitscreen/raw/refs/heads/master/cores/android-arm64-v8a/mgba_splitscreen_libretro_android.so) | `Android/data/com.retroarch/files/cores/` |
| Android armeabi-v7a (older phones) | [mgba_splitscreen_libretro_android.so](https://github.com/jeanreng/mgba-splitscreen/raw/refs/heads/master/cores/android-armeabi-v7a/mgba_splitscreen_libretro_android.so) | same as Android above |
| Android x86_64 (Chromebooks, emulators) | [mgba_splitscreen_libretro_android.so](https://github.com/jeanreng/mgba-splitscreen/raw/refs/heads/master/cores/android-x86_64/mgba_splitscreen_libretro_android.so) | same as Android above |
| iOS arm64 (iPhone / iPad) | [mgba_splitscreen_libretro_ios.dylib](https://github.com/jeanreng/mgba-splitscreen/raw/refs/heads/master/cores/ios-arm64/mgba_splitscreen_libretro_ios.dylib) | RetroArch `cores/` folder (Files app → On My iPhone → RetroArch → cores) |

**Windows x86_64** is the desktop RetroArch DLL. It also works in **RetroArch on Xbox Dev Mode** (tested). Copy the same `.dll` into that RetroArch's cores folder the same way you would on Windows.

Android builds are named `mgba_splitscreen_libretro_android.so`, which is the filename RetroArch on Android expects. The iOS build is `mgba_splitscreen_libretro_ios.dylib` (arm64, iOS 12 or newer). It is not codesigned here; if the device refuses to load it, sign it with the same identity as the RetroArch app. Linux and Windows keep the usual `mgba_splitscreen_libretro.so` / `.dll` names. macOS is not in this drop (no Mac SDK in the build used here); build it locally with the cmake flags below if you need a Mac `.dylib`.

1. Restart RetroArch, then **Load Content** → pick a `.gba` → **mGBA Splitscreen**.
2. On boot, pick **how many players** (Left/Right, confirm with A/Start).
3. **Quick Menu → Core Options**:
   - `splitscreen_layout` — auto / 2x1 / 1x2 / 2x2 / speaker / focus / overlay
   - `splitscreen_focus_player` — which seat is large in speaker/focus/overlay
   - `splitscreen_overlays` — outlines + P badges
   - `splitscreen_link_mask` — which seats stay on the virtual cable (can change live)

Files live in the [`cores/`](https://github.com/jeanreng/mgba-splitscreen/tree/master/cores) folder of this repository.

## What this fork changes

One feature commit on top of the upstream splitscreen snapshot:

**[libretro-splitscreen: per-player saves and live link mask](https://github.com/jeanreng/mgba-splitscreen/commit/8878f6d4afaf7257ecbc24332577283e8d15de80)**

| Change | Behavior |
|--------|----------|
| **Per-player batteries** | Seat 1 → `.sav`, seat 2 → `.sav2`, seat 3 → `.sav3`, seat 4 → `.sav4` |
| **Save location** | RetroArch **Save Files** directory first; if missing, beside the ROM |
| **Autosave** | Flush each seat every **10 seconds** and on unload / core deinit |
| **Load Content (boot menu)** | After you pick 2–4 players, each seat loads its own sidecar save automatically |
| **Optional +Saves subsystems** | `gba_link_2p_saves` / `3p` / `4p` — one ROM + optional save per player (`srm`/`sav`/`sav2`/`sav3`/`sav4`) |
| **Live link mask** | Core option **Link cable (live)** Reconfigures the virtual cable without forcing a core reset. Many games still need a soft reset or to re-enter their multiplayer menu to detect the new link. |
| **Safer unplug** | Lockstep driver deinit no longer assumes a live coordinator when a seat is removed |

### Saves

| Seat | Filename |
|------|----------|
| P1 | `<rom basename>.sav` |
| P2 | `<rom basename>.sav2` |
| P3 | `<rom basename>.sav3` |
| P4 | `<rom basename>.sav4` |

Written to **Settings → Directory → Save Files** when that directory is set; otherwise beside the ROM. On load, the core tries the save directory first, then beside the ROM.

Optional subsystems (Load Content → **Start Subsystem**):

| Ident | Type | Files |
|-------|------|-------|
| `gba_link_2p_saves` | `0x211` | ROM + optional save × 2 |
| `gba_link_3p_saves` | `0x212` | ROM + optional save × 3 |
| `gba_link_4p_saves` | `0x213` | ROM + optional save × 4 |

Existing plain link subsystems (`gba_link_2p` / `3p` / `4p`) still load one ROM per seat without interleaved saves.

## Changed source files

Only these four files differ from the original splitscreen tree:

| File | Role | Download |
|------|------|----------|
| [`src/gba/sio/lockstep.c`](https://github.com/jeanreng/mgba-splitscreen/blob/master/src/gba/sio/lockstep.c) | NULL-safe lockstep driver deinit when a seat is unplugged | [raw](https://raw.githubusercontent.com/jeanreng/mgba-splitscreen/master/src/gba/sio/lockstep.c) |
| [`src/platform/libretro-splitscreen/instances.h`](https://github.com/jeanreng/mgba-splitscreen/blob/master/src/platform/libretro-splitscreen/instances.h) | `seatIndex`, `linkMask`, `needsBoot`, `sp_boot`, `sp_set_link_mask`, `sp_load_roms` | [raw](https://raw.githubusercontent.com/jeanreng/mgba-splitscreen/master/src/platform/libretro-splitscreen/instances.h) |
| [`src/platform/libretro-splitscreen/instances.c`](https://github.com/jeanreng/mgba-splitscreen/blob/master/src/platform/libretro-splitscreen/instances.c) | Deferred boot, per-seat cable mask, save wiring before reset | [raw](https://raw.githubusercontent.com/jeanreng/mgba-splitscreen/master/src/platform/libretro-splitscreen/instances.c) |
| [`src/platform/libretro-splitscreen/libretro.c`](https://github.com/jeanreng/mgba-splitscreen/blob/master/src/platform/libretro-splitscreen/libretro.c) | Sidecar saves, +Saves subsystems, link-mask option, autosave | [raw](https://raw.githubusercontent.com/jeanreng/mgba-splitscreen/master/src/platform/libretro-splitscreen/libretro.c) |

Diff: https://github.com/jeanreng/mgba-splitscreen/commit/8878f6d4afaf7257ecbc24332577283e8d15de80

## Build from source

The libretro target already defines `COLOR_16_BIT` and `COLOR_5_6_5`.

```bash
git clone https://github.com/jeanreng/mgba-splitscreen.git
cd mgba-splitscreen
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release \
  -DLIBMGBA_ONLY=ON -DBUILD_LIBRETRO_SPLITSCREEN=ON -DSKIP_LIBRARY=ON
cmake --build build --target mgba_splitscreen_libretro -j"$(nproc)"
```

Output: `build/mgba_splitscreen_libretro.so` (or `.dll` / `.dylib`).

## Upstream

- Original splitscreen project: [Spuds0588/mgba-splitscreen](https://github.com/Spuds0588/mgba-splitscreen)
- Emulation engine: [mGBA](https://mgba.io/) / [mgba-emu/mgba](https://github.com/mgba-emu/mgba)

This fork does **not** ship the web WASM build or the standalone Tauri desktop/Android packages. Use the upstream project for those.

## License

Same terms as mGBA / mgba-splitscreen: [Mozilla Public License 2.0](https://www.mozilla.org/MPL/2.0/). See [`LICENSE`](LICENSE).

Emulation core **mGBA**, Copyright © 2013 – 2026 Jeffrey Pfau.
