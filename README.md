# jeanreng/mgba-splitscreen

**Fork of** [Spuds0588/mgba-splitscreen](https://github.com/Spuds0588/mgba-splitscreen) focused on the **RetroArch (libretro) core**.

This is **not** a rework of the web app or the standalone desktop/Android apps. Those live upstream. This fork adds RetroArch-oriented multiplayer save and link-cable behavior on top of the original splitscreen core (base commit `a8cb708`).

## What this fork changes

One commit on top of the upstream splitscreen snapshot:

**[libretro-splitscreen: per-player saves and live link mask](https://github.com/jeanreng/mgba-splitscreen/commit/8878f6d4afaf7257ecbc24332577283e8d15de80)**

| Change | Behavior |
|--------|----------|
| **Per-player batteries** | Seat 1 → `.sav`, seat 2 → `.sav2`, seat 3 → `.sav3`, seat 4 → `.sav4` |
| **Save location** | RetroArch **Save Files** directory first; if missing, beside the ROM |
| **Autosave** | Flush each seat every **10 seconds** and on unload / core deinit |
| **Load Content (boot menu)** | After you pick 2–4 players, each seat loads its own sidecar save automatically |
| **Optional +Saves subsystems** | `gba_link_2p_saves` / `3p` / `4p` — one ROM + optional save per player (`srm`/`sav`/`sav2`/`sav3`/`sav4`) |
| **Live link mask** | Core option **Link cable (live)** can plug/unplug seats without resetting the games |
| **Safer unplug** | Lockstep driver deinit no longer assumes a live coordinator when a seat is removed |

Build flags used for the core (same idea as upstream libretro CI):

```text
-DLIBMGBA_ONLY=ON -DBUILD_LIBRETRO_SPLITSCREEN=ON -DSKIP_LIBRARY=ON
-DCOLOR_16_BIT -DCOLOR_5_6_5
```

## Changed source files (download / view)

Only these four files differ from the original splitscreen tree. Use **Raw** on GitHub or the direct links below to download each file.

| File | Role | Download |
|------|------|----------|
| [`src/gba/sio/lockstep.c`](https://github.com/jeanreng/mgba-splitscreen/blob/master/src/gba/sio/lockstep.c) | NULL-safe lockstep driver deinit when a seat is unplugged | [raw](https://raw.githubusercontent.com/jeanreng/mgba-splitscreen/master/src/gba/sio/lockstep.c) |
| [`src/platform/libretro-splitscreen/instances.h`](https://github.com/jeanreng/mgba-splitscreen/blob/master/src/platform/libretro-splitscreen/instances.h) | `seatIndex`, `linkMask`, `needsBoot`, `sp_boot`, `sp_set_link_mask`, `sp_load_roms` | [raw](https://raw.githubusercontent.com/jeanreng/mgba-splitscreen/master/src/platform/libretro-splitscreen/instances.h) |
| [`src/platform/libretro-splitscreen/instances.c`](https://github.com/jeanreng/mgba-splitscreen/blob/master/src/platform/libretro-splitscreen/instances.c) | Deferred boot, per-seat cable mask, save wiring before reset | [raw](https://raw.githubusercontent.com/jeanreng/mgba-splitscreen/master/src/platform/libretro-splitscreen/instances.c) |
| [`src/platform/libretro-splitscreen/libretro.c`](https://github.com/jeanreng/mgba-splitscreen/blob/master/src/platform/libretro-splitscreen/libretro.c) | Sidecar saves, +Saves subsystems, link-mask option, autosave | [raw](https://raw.githubusercontent.com/jeanreng/mgba-splitscreen/master/src/platform/libretro-splitscreen/libretro.c) |

Full diff of the feature commit:

- https://github.com/jeanreng/mgba-splitscreen/commit/8878f6d4afaf7257ecbc24332577283e8d15de80

## RetroArch core — how to use

The core is **not** in RetroArch’s official Core Downloader yet. Build from this repo (or drop a pre-built `mgba_splitscreen_libretro` binary into your cores folder).

### Install a built core

| Platform | Typical cores folder |
|----------|----------------------|
| Linux | `~/.config/retroarch/cores/` (Flatpak: `~/.var/app/org.libretro.RetroArch/config/retroarch/cores/`) |
| Windows | `cores\` next to `retroarch.exe` |
| Android | `Android/data/com.retroarch/files/cores/` |
| macOS | `~/Library/Application Support/RetroArch/cores/` |

1. Copy `mgba_splitscreen_libretro.so` / `.dll` / `.dylib` into the cores folder.
2. Restart RetroArch → **Load Content** → pick a `.gba` → choose **mGBA Splitscreen**.
3. On boot, pick **how many players** (Left/Right, A/Start).
4. **Quick Menu → Core Options**:
   - `splitscreen_layout` — auto / 2x1 / 1x2 / 2x2 / speaker / focus / overlay
   - `splitscreen_focus_player` — which seat is large in speaker/focus/overlay
   - `splitscreen_overlays` — outlines + P badges
   - `splitscreen_link_mask` — which seats stay on the virtual cable (live)

### Saves

| Seat | Filename |
|------|----------|
| P1 | `<rom basename>.sav` |
| P2 | `<rom basename>.sav2` |
| P3 | `<rom basename>.sav3` |
| P4 | `<rom basename>.sav4` |

Written to **Settings → Directory → Save Files** when set; otherwise beside the ROM. On load, the core tries the save directory first, then beside the ROM.

Optional subsystems (Load Content → **Start Subsystem**):

| Ident | Type | Files |
|-------|------|-------|
| `gba_link_2p_saves` | `0x211` | ROM + optional save × 2 |
| `gba_link_3p_saves` | `0x212` | ROM + optional save × 3 |
| `gba_link_4p_saves` | `0x213` | ROM + optional save × 4 |

Existing plain link subsystems (`gba_link_2p` / `3p` / `4p`) still load one ROM per seat without interleaved saves.

### Build the core from source

```bash
git clone https://github.com/jeanreng/mgba-splitscreen.git
cd mgba-splitscreen
mkdir build && cd build
cmake .. \
  -DCMAKE_BUILD_TYPE=Release \
  -DLIBMGBA_ONLY=ON \
  -DBUILD_LIBRETRO_SPLITSCREEN=ON \
  -DSKIP_LIBRARY=ON \
  -DCOLOR_16_BIT=ON \
  -DCOLOR_5_6_5=ON
cmake --build . --target mgba_splitscreen_libretro -j"$(nproc)"
# output: mgba_splitscreen_libretro.so (or .dll / .dylib)
```

More detail on the libretro target lives under upstream docs in this tree (`mgba-splitscreen/RETROARCH_CORE.md` when present).

## Upstream

- Original splitscreen project: [Spuds0588/mgba-splitscreen](https://github.com/Spuds0588/mgba-splitscreen)
- Emulation engine: [mGBA](https://mgba.io/) / [mgba-emu/mgba](https://github.com/mgba-emu/mgba)

This fork intentionally does **not** document or redistribute the web WASM build or the standalone Tauri desktop/Android packages. Use the upstream project for those.

## License

Same terms as mGBA / mgba-splitscreen: [Mozilla Public License 2.0](https://www.mozilla.org/MPL/2.0/). See [`LICENSE`](LICENSE).

Emulation core **mGBA**, Copyright © 2013 – 2026 Jeffrey Pfau.
