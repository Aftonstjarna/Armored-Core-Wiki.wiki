> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · PC Port Guide

# Armored Core (1997) — PC Port Guide

User reference for `armored-core-pc`, verified directly against `host/config.c`, `host/input.c`, `host/card.c`, `host/music.c`, `host/cutscene.c`, `host/cheats.c`, `host/achievements.c`, `host/sio_lan.h`, and `host/host.c`.

| At a Glance | Details |
|---|---|
| **Reference Game** | *Armored Core* (1997) USA (`SCUS-94182`) |
| **Platform Layer** | Native SDL3, Vulkan GPU / Software HD renderer |
| **Framerate Modes** | `Original` / `30` / `60` / `120` / `Unlocked` (22 Hz retail simulation rate) |
| **Control Presets** | `Analog` (twin-stick), `Original` (PS1), `Custom` + dual analog/digital strafe |
| **Memory Cards** | Virtual `saves/slot0/` and `saves/slot1/` + auto-import `.mcd`/`.gme`/`.vmp` |
| **Offline Achievements** | 27 (per-save-slot + global `Arena Contender`) |

**Contents:** [Setup and Disc Assets](#setup-and-disc-assets) · [Controls and Presets](#controls-and-presets) · [In-Game Settings and settings.ini](#in-game-settings-and-settingsini) · [Saves and Memory Card Import](#saves-and-memory-card-import) · [Custom Music and Custom Cutscenes](#custom-music-and-custom-cutscenes) · [LAN Versus Play](#lan-versus-play) · [Single-Player Cheats](#single-player-cheats) · [In-Game Achievements (27)](#in-game-achievements-27) · [Command-Line Options](#command-line-options) · [See also](#see-also)

---

## Setup and Disc Assets

Extract assets from a retail USA *Armored Core* (`SCUS-94182`) disc image using `extract_rom.py`, and point the executable at the extracted folder with `--assets DIR` if it is not placed in the default location.

### Portable Mode

Passing `--portable` on launch (or setting `portable=1` under `[System]` in `settings.ini`) stores `settings.ini`, `saves/`, `achievements/`, and companion `music/` and `cutscenes/` folders directly next to the executable (`<exe_dir>/`).

---

## Controls and Presets

Starting a new game prompts you to choose between three control presets:

- **Analog** (first option presented): Modern twin-stick layout with swapped bumpers and triggers (`L1`/`R1` vs. `L2`/`R2`).
- **Original:** Retail PlayStation shoulder-strafe layout.
- **Custom:** Keeps any bindings edited inside the title-screen Settings menu before starting the new game.

### Gamepad Preset Mapping

| Action | Analog (Twin-Stick) | Original (PS1) |
|---|---|---|
| Go Forward / Back | Left Stick Up / Down | D-Pad Up / Down |
| Turn Left / Right | Right Stick Left / Right | D-Pad Left / Right |
| Strafe Left / Right | Left Stick Left / Right (`Analog Strafe`) | `L2` / `R2` |
| Look Up / Down | Right Stick Up / Down | `L1` / `R1` |
| Action / Sword | `L2` | `Cross` |
| Boost | `L1` | `Circle` |
| Change Weapon | `R1` | `Square` |
| Fire Weapon | `R2` | `Triangle` |

Both **Analog Strafe** and optional alternate **Digital Strafe** bindings can be configured at the same time in the remapper menu, allowing you to use proportional stick strafing and a separate digital strafe button on the fly. All analog stick bindings use proportional scaling with configurable deadzone (`deadzone_pct`) and response curve (`analog_curve`).

### Default Keyboard Bindings

| Input | Key(s) |
|---|---|
| D-Pad | Arrow keys |
| Cross / Circle / Square / Triangle | `Z` / `X` / `A` / `S` |
| `L1` / `R1` | `Q` / `E` |
| `L2` / `R2` | `1` or `Tab` / `3` or `Left Shift` |
| Start / Select | `Enter` / `Space` or `Backspace` |
| Right Stick (Turn / Look) | `I` / `J` / `K` / `L` |

---

## In-Game Settings and settings.ini

Settings are accessible from both the **Title Screen** and the **Nest System** menu, including Audio, Control Config, **Graphics**, and **Gameplay**. All port options are stored in `settings.ini`:

### `[System]`

| Key | Default | Values / Description |
|---|---:|---|
| `portable` | `0` | `0`/`1` — Store config, saves, achievements, and companion media next to the binary |
| `autosave` | `0` | `0`/`1` — Autosave active slot when returning to the Nest from submenus or missions |

### `[Display]`

| Key | Default | Values / Description |
|---|---:|---|
| `gpu_renderer` | `1` | `1` = Vulkan GPU (when available), `0` = Software CPU |
| `scale` | `1` | `1`–`8` (UI stepper: `1, 2, 3, 4, 6, 8`) |
| `scale_filter` | `0` | `0` = Nearest, `1` = Pixel Art, `2` = Linear |
| `wide` | `0` | `0` = `4:3`, `1` = `16:9` |
| `pgxp` | `1` | `0`/`1` — PGXP geometry precision |
| `pgxp_tex` | `1` | `0`/`1` — Perspective-correct 3D textures (removes PS1 texture warping) |
| `pgxp_zbuf` | `1` | `0`/`1` — Reversed-Z depth buffer for opaque 3D polygons |
| `sharpen` | `0` | `0`–`100` |
| `scanlines` | `0` | `0` = Off, `1` = Light, `2` = Medium, `3` = Strong |
| `framerate` | `2` | `0` = Original, `1` = 30 FPS, `2` = 60 FPS, `3` = 120 FPS, `4` = Unlocked (combat simulation stays at retail 22 Hz with sub-tick interpolation) |
| `fullscreen` | `0` | `0`/`1` |
| `vsync` | `1` | `0`/`1` |
| `skip_startup_fmvs` | `0` | `0`/`1` — Skip startup intro FMVs only; title idle and ending FMVs still play |
| `skip_startup_all` | `0` | `0`/`1` — Skip Agetec splash, startup FMVs, and Push Start screen |
| `skip_fmvs` | `0` | `0`/`1` — Skip all FMVs |
| `custom_cutscenes` | `0` | `0`/`1` — Load replacement videos |
| `cutscenes_dir` | *(empty)* | Optional override folder (empty = companion `<exe_dir>/cutscenes/` or `<save_dir>/cutscenes/`) |
| `camera_step` | `0` | `0`–`4` (`100%`, `125%`, `150%`, `175%`, `200%` chase camera distance) |

### `[Controls]`

| Key | Default | Values / Description |
|---|---:|---|
| `deadzone_pct` | `10` | `0`–`50` — Stick deadzone percentage |
| `analog_curve` | `1` | `0` = Linear, `1` = Blended quadratic |

### `[Audio]`

| Key | Default | Values / Description |
|---|---:|---|
| `master_volume` | `100` | `0`–`100` |
| `custom_music` | `0` | `0`/`1` — Load replacement music tracks |
| `music_volume` | `100` | `0`–`100` |
| `music_shuffle` | `0` | `0`/`1` — Shuffle multi-track music pools |
| `music_loop` | `1` | `0`/`1` — Loop custom music tracks |
| `music_dir` | *(empty)* | Optional override folder (empty = companion `<exe_dir>/music/` or `<save_dir>/music/`) |

### `[LinkVS]`

| Key | Default | Values / Description |
|---|---:|---|
| `lan_port` | `19970` | `1`–`65535` — Default TCP port for LAN VS |
| `lan_host_ip` | `127.0.0.1` | Default host IP address for joining LAN VS |

---

## Saves and Memory Card Import

Virtual memory card slots are stored under `saves/slot0/` and `saves/slot1/`.

To import an existing PlayStation memory card image (`.mcd`, `.gme`, or `.vmp`), place it in:
- `saves/mcd/` (imports into default slot), or
- `saves/mcd/slot0/` / `saves/mcd/slot1/` for a specific slot.

On startup, `host/card.c` validates checksums, converts the save blocks, and skips duplicates automatically.

---

## Custom Music and Custom Cutscenes

### Custom Music (`custom_music=1`)

Supported formats: `.wav`, `.mp3`, `.flac`, `.ogg`. Folder lookup order checks `music_dir`, then companion `<exe_dir>/music/` (in portable mode or if present), then `<save_dir>/music/`.

Track matching uses the audio-verified mapping below from `host/music.c`:

| XA Slot | Disc Tag | Official OST Track Title |
|---:|---|---|
| `0` | `BGM00_00` | Circulation |
| `1` | `BGM00_01` | Dotted Line |
| `2` | `BGM00_02` | Junk Mail |
| `3` | `BGM00_03` | Integrity |
| `4` | `BGM00_04` | Fall Pipe |
| `5` | `BGM00_05` | High Fever |
| `6` | `BGM00_06` | A Pacifist |
| `7` | `BGM00_07` | Hoggishness |
| `8` | `BGM01_00` | Complete Physical |
| `9` | `BGM01_01` | Insurance Money |
| `10` | `BGM01_02` | Mai Tai |
| `11` | `BGM01_03` | Mercury |
| `12` | `BGM01_04` | *(Short jingle — keeps retail XA)* |
| `13` | `BGM01_05` | Circulation |
| `14` | `BGM01_06` | Air |
| `15` | `BGM01_07` | *(Short jingle — keeps retail XA)* |
| `16` | `BGM02_00` | Shape Memory Alloys *(Nest / Garage)* |

### Custom Cutscenes (`custom_cutscenes=1`)

Supported formats: `.mp4`, `.mkv`, `.webm`, `.mov`, `.avi`. Folder lookup checks `cutscenes_dir`, then companion `<exe_dir>/cutscenes/`, then `<save_dir>/cutscenes/`. Name replacement files using the disc `.STR` stem:

- `ACOPA`, `ACOPB`, `DEMOPLAY`, `ACED1`, `ACED2`, `ACED3`, `ACED4`, `ACED5`, `STAFF`.

---

## LAN Versus Play

Link VS (`FDAT_203.BIN`) runs over TCP via `host/sio_lan.c` (default port `19970`):

- **Host:** Launch with `--lan-host` (or `--lan-host PORT`).
- **Join:** Launch with `--lan-join HOST` (or `--lan-join HOST:PORT`).
- Cheats are automatically disabled whenever LAN VS or Split-Screen VS is active.

---

## Single-Player Cheats

Controlled under `[Cheats]` in `settings.ini` (all default to `0`). Enabling any cheat disables achievement unlocks for that session and is blocked in VS/LAN.

| INI Key | Effect |
|---|---|
| `cheats_enabled` | Master toggle for single-player cheats |
| `cheat_max_credits` | Sets credits to `9,999,999 C` |
| `cheat_infinite_ap` | Locks player AP at maximum in missions |
| `cheat_infinite_energy` | Locks generator energy at maximum |
| `cheat_infinite_ammo` | Locks weapon magazines/ammo at capacity |
| `cheat_unlock_all_parts` | Grants all 138 obtainable AC parts |
| `cheat_human_plus` | Sets Human Plus level to at least `1` |
| `cheat_unlimited_time` | Prevents mission countdown timer from expiring |
| `cheat_weak_enemies` | Drops enemy AP to `4` in missions |

---

## In-Game Achievements (27)

Achievements are stored offline per save slot in `achievements/slot<N>_BASCUS-94182<L>.txt`, except `Arena Contender`, which is stored globally in `achievements/global.txt`. Press Confirm on the completion percentage in the Nest to open the native Achievements list.

| Title | ID | Description | Scope |
|---|---|---|---|
| Raven Certified | `raven_certified` | Clear the Raven Test into the Nest | Per-save |
| First Sortie | `first_sortie` | Complete your first mission | Per-save |
| Contract Regular | `five_wins` | Complete 5 missions | Per-save |
| Veteran Pilot | `ten_wins` | Complete 10 missions | Per-save |
| Ace Raven | `twenty_five_wins` | Complete 25 missions | Per-save |
| Full Roster | `all_missions` | Clear every campaign mission | Per-save |
| Top Ten | `rank_top10` | Reach Top 10 in Raven rankings | Per-save |
| Elite Five | `rank_top5` | Reach Top 5 in Raven rankings | Per-save |
| Top of the Nest | `rank_1` | Claim Rank 1 in Raven rankings | Per-save |
| Rival Down | `ranked_rival` | Defeat a ranked Raven | Per-save |
| Apex Predator | `all_rivals` | Defeat all 15 ranked Ravens *(checks `rivals_defeated >= 15` in `host/achievements.c:442`; note retail AC1 only has 5 defeatable rivals)* | Per-save |
| Field Salvage | `first_hidden` | Acquire a hidden part | Per-save |
| Scavenger | `five_hidden` | Acquire 5 hidden parts | Per-save |
| Relic Hunter | `all_hidden` | Acquire all 11 hidden parts | Per-save |
| Hangar Expansion | `armory_25` | Own 25 AC parts | Per-save |
| Quartermaster | `armory_75` | Own 75 AC parts | Per-save |
| Full Armory | `armory_all` | Own all 138 AC parts | Per-save |
| Mercenary Payday | `credits_100k` | Hold 100,000 C or more | Per-save |
| Corporate Favorite | `credits_500k` | Hold 500,000 C or more | Per-save |
| Drowning in Debt | `in_the_red` | Drop to -50,000 C or lower | Per-save |
| Full Human Plus | `human_plus_max` | Reach max Human Plus (level 6) | Per-save |
| Untouchable | `untouchable` | Clear a mission with 95%+ AP | Per-save |
| Blade Master | `blade_master` | Clear a mission using 0 ammo | Per-save |
| Nine-Ball Down | `final_clear` | Clear the final campaign mission | Per-save |
| Arena Contender | `vs_contender` | Start a Split-Screen or LAN VS | Global |
| Struggler | `struggler` | All missions with H+ off (1 run) | Per-save |
| Core Pride | `core_pride` | Unlock all other achievements | Per-save |

---

## Command-Line Options

Common user flags accepted by `armored-core-pc` (`host/host.c:1079`):

| Flag | Purpose |
|---|---|
| `--assets DIR` | Path to extracted retail game assets |
| `--save-dir DIR` | Override directory for saves, settings, and achievements |
| `--portable` | Store settings, saves, achievements, and media next to the binary |
| `--renderer gpu\|soft` | Select Vulkan GPU or Software CPU renderer |
| `--scale 1..8` | Resolution scale multiplier |
| `--filter nearest\|pixelart\|linear` | Output scaling filter |
| `--wide` / `--no-wide` | Toggle `16:9` widescreen |
| `--pgxp` / `--no-pgxp` | Toggle PGXP geometry precision |
| `--pgxp-tex` / `--no-pgxp-tex` | Toggle perspective-correct 3D textures |
| `--pgxp-zbuf` / `--no-pgxp-zbuf` | Toggle reversed-Z depth buffer |
| `--sharpen 0..100` | Sharpening filter strength |
| `--scanlines 0..3` | Scanline intensity |
| `--fps original\|30\|60\|120\|unlocked` | Framerate target |
| `--camera-dist 100..200` | Chase camera distance percentage |
| `--deadzone 0..50` | Analog stick deadzone percentage |
| `--volume 0..100` | Master volume percentage |
| `--skip-startup-movies` | Skip startup intro FMVs only |
| `--skip-startup-all` | Skip splash, startup FMVs, and Push Start screen |
| `--skip-movies` | Skip all FMVs |
| `--custom-music` / `--music-dir DIR` | Enable custom music and optionally override folder |
| `--custom-cutscenes` / `--cutscenes-dir DIR` | Enable custom cutscenes and optionally override folder |
| `--split-pads` | Map two connected gamepads to P1 and P2 for Split-Screen VS |
| `--lan-host [PORT]` | Host a LAN VS match over TCP (default port `19970`) |
| `--lan-join HOST[:PORT]` | Join a LAN VS match over TCP |

---

## See also

- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
- [Human Plus](AC1-Human-Plus#pc-port-toggle-and-struggler-challenge) — How *Disable Human+* and *Struggler* work
- [Progression and Endings](AC1-Progression-and-Endings) — Retail `Overall %` vs. PC port achievement percentage
