> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · PC Port Guide

# Armored Core (1997) — PC Port Guide

User guide for [`armored-core-pc`](https://github.com/Aftonstjarna/Armored-Core-PC), covering setup, controls, settings, saves, custom media, LAN VS, cheats, and offline achievements.<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Repository** | [Aftonstjarna/Armored-Core-PC](https://github.com/Aftonstjarna/Armored-Core-PC) |
| **Reference Game** | *Armored Core* (1997) USA |
| **Platform Layer** | Native SDL3, Vulkan GPU / Software HD renderer |
| **Framerate Modes** | `Original` / `30` / `60` / `120` / `Unlocked` (22 Hz retail simulation rate) |
| **Control Presets** | `Analog` (twin-stick), `Original` (PS1), `Custom` + dual analog/digital strafe |
| **Memory Cards** | Virtual slots + auto-import for `.mcd`, `.gme`, and `.vmp` |
| **Offline Achievements** | 27 (per-save-slot + global *Arena Contender*) |

**Contents:** [Setup and Disc Assets](#setup-and-disc-assets) · [Controls and Presets](#controls-and-presets) · [In-Game Settings](#in-game-settings) · [Saves and Memory Card Import](#saves-and-memory-card-import) · [Custom Music and Custom Cutscenes](#custom-music-and-custom-cutscenes) · [LAN Versus Play](#lan-versus-play) · [Single-Player Cheats](#single-player-cheats) · [In-Game Achievements (27)](#in-game-achievements-27) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Setup and Disc Assets

Download or build the port from [Aftonstjarna/Armored-Core-PC](https://github.com/Aftonstjarna/Armored-Core-PC). Extract assets from a retail USA *Armored Core* disc image with `extract_rom.py`, and pass `--assets DIR` if you store the extracted files outside the default folder.<sup>[&#91;8&#93;](#references)</sup>

### Portable Mode

Launch with `--portable` (or enable `portable=1` in `settings.ini`) to store settings, saves, achievements, and companion `music/` and `cutscenes/` folders directly next to the executable.

---

## Controls and Presets

Starting a new game offers three control presets:

- **Analog** *(first option)*: Modern twin-stick layout with swapped bumpers and triggers.
- **Original:** Retail PlayStation shoulder-strafe layout.
- **Custom:** Preserves any changes made in the title-screen Settings menu before starting the new game.

### Gamepad Preset Mapping

| Action | Analog (Twin-Stick) | Original (PS1) |
|---|---|---|
| Go Forward / Back | Left Stick Up / Down | D-Pad Up / Down |
| Turn Left / Right | Right Stick Left / Right | D-Pad Left / Right |
| Strafe Left / Right | Left Stick Left / Right (`Analog Strafe`) | `L1` / `R1` |
| Look Up / Down | Right Stick Up / Down | `L2` / `R2` |
| Action / Sword | `L2` | `Circle` |
| Boost | `L1` | `Cross` |
| Change Weapon | `R1` | `Triangle` |
| Fire Weapon | `R2` | `Square` |

Both **Analog Strafe** and optional alternate **Digital Strafe** bindings can be set at the same time in the remapper menu, letting you switch between proportional stick strafing and a digital strafe button on the fly. All stick bindings scale proportionally with configurable deadzone and response curve.<sup>[&#91;3&#93;](#references)</sup>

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

## In-Game Settings

Settings are available from both the **Title Screen** and the **Nest System** menu, grouped into Audio, Control Config, **Graphics**, and **Gameplay**.<sup>[&#91;1&#93;](#references)</sup>

- **Renderer & Scaling:** Choose Vulkan GPU or Software CPU, set resolution scale (`1x`–`8x`), scaling filter (`Nearest`, `Pixel Art`, `Linear`), aspect ratio (`4:3` / `16:9`), sharpening, and scanlines (`Off`, `Light`, `Medium`, `Strong`).
- **3D Cleanup:** Toggle PGXP geometry precision, perspective-correct textures (fixes PS1 texture warping), and reversed-Z depth buffering (reduces overlap flicker).
- **Framerate:** `Original`, `30`, `60`, `120`, or `Unlocked` (defaults to `60`). Combat simulation remains locked to the retail 22 Hz tick rate with continuous interpolation between ticks.
- **Movies & Startup:** Skip startup intro FMVs only (keeps title idle and ending FMVs), skip the entire startup sequence straight to the menu, or skip all FMVs.
- **Gameplay & Saves:** Adjust chase camera distance (`100%`–`200%`), toggle autosave when returning to the Nest, and toggle per-save [Disable Human+](AC1-Human-Plus#pc-port-toggle-and-struggler-challenge).

Full `settings.ini` key names, defaults, and ranges are listed in [Technical Data](#settingsini-reference).

---

## Saves and Memory Card Import

Virtual memory card slots are stored under `saves/slot0/` and `saves/slot1/`.<sup>[&#91;2&#93;](#references)</sup>

To import an existing PlayStation memory card image (`.mcd`, `.gme`, or `.vmp`), copy it into:
- `saves/mcd/` (imports into the default slot), or
- `saves/mcd/slot0/` / `saves/mcd/slot1/` for a specific slot.

On startup, the port checks checksums, converts the save blocks, and skips duplicates automatically.

---

## Custom Music and Custom Cutscenes

### Custom Music

Supported formats: `.wav`, `.mp3`, `.flac`, `.ogg`.<sup>[&#91;4&#93;](#references)</sup> When enabled, place tracks in a companion `music/` folder next to the binary, `<save_dir>/music/`, or a custom folder set in `settings.ini`. Tracks match by official OST title (`Circulation`, `Dotted Line`, `Junk Mail`, `Integrity`, `Fall Pipe`, `High Fever`, `A Pacifist`, `Hoggishness`, `Complete Physical`, `Insurance Money`, `Mai Tai`, `Mercury`, `Air`, and `Shape Memory Alloys` for the Nest/Garage). Two short jingles keep their retail audio. See the full [slot mapping](#custom-music-xa-slot-mapping) in Technical Data.

### Custom Cutscenes

Supported formats: `.mp4`, `.mkv`, `.webm`, `.mov`, `.avi`.<sup>[&#91;4&#93;](#references)</sup> Place replacement videos in a companion `cutscenes/` folder next to the binary, `<save_dir>/cutscenes/`, or a custom folder set in `settings.ini`. Name each file using its disc stem: `ACOPA`, `ACOPB`, `DEMOPLAY`, `ACED1`, `ACED2`, `ACED3`, `ACED4`, `ACED5`, or `STAFF` (see [Story Cutscenes and Endings](AC1-Progression-and-Endings#story-cutscenes-and-endings)).

---

## LAN Versus Play

Link VS runs over TCP (default port `19970`).<sup>[&#91;5&#93;](#references)</sup>

- **Host:** Launch with `--lan-host` (or `--lan-host PORT`).
- **Join:** Launch with `--lan-join HOST` (or `--lan-join HOST:PORT`).
- Cheats are automatically disabled whenever LAN VS or Split-Screen VS is active.

---

## Single-Player Cheats

Single-player cheats are controlled under `[Cheats]` in `settings.ini` and all default to off. Enabling any cheat disables achievement unlocks for that session and is blocked in VS and LAN play.<sup>[&#91;6&#93;](#references)</sup>

- **Max Credits:** Sets credits to `9,999,999 C`.
- **Infinite AP / Energy / Ammo:** Locks player AP, generator energy, and weapon magazines at maximum during missions.
- **Unlock All Parts:** Grants all 138 obtainable AC parts.
- **Human Plus:** Sets [Human Plus](AC1-Human-Plus) level to at least `1`.
- **Unlimited Time:** Prevents mission countdown timers from expiring.
- **Weak Enemies:** Drops enemy AP to `4` in missions.

---

## In-Game Achievements (27)

Press Confirm on the completion percentage in the Nest to open the native Achievements list. All achievements track per save slot except *Arena Contender*, which is shared globally.<sup>[&#91;7&#93;](#references)</sup>

| Title | Description | Scope |
|---|---|---|
| Raven Certified | Clear the [Raven Test](AC1-Missions#raven-test) into the Nest | Per-save |
| First Sortie | Complete your first mission | Per-save |
| Contract Regular | Complete 5 missions | Per-save |
| Veteran Pilot | Complete 10 missions | Per-save |
| Ace Raven | Complete 25 missions | Per-save |
| Full Roster | Clear every campaign [mission](AC1-Missions) | Per-save |
| Top Ten | Reach Top 10 in [Raven rankings](AC1-Progression-and-Endings#raven-rankings) | Per-save |
| Elite Five | Reach Top 5 in [Raven rankings](AC1-Progression-and-Endings#raven-rankings) | Per-save |
| Top of the Nest | Claim Rank 1 in [Raven rankings](AC1-Progression-and-Endings#raven-rankings) | Per-save |
| Rival Down | Defeat a ranked Raven | Per-save |
| Apex Predator | Defeat all 15 ranked Ravens *(currently checks for 15 defeated rivals, though retail AC1 only has 5 defeatable rivals)*<sup>[&#91;7&#93;](#references)</sup> | Per-save |
| Field Salvage | Acquire a [hidden part](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11) | Per-save |
| Scavenger | Acquire 5 [hidden parts](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11) | Per-save |
| Relic Hunter | Acquire all 11 [hidden parts](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11) | Per-save |
| Hangar Expansion | Own 25 AC parts | Per-save |
| Quartermaster | Own 75 AC parts | Per-save |
| Full Armory | Own all 138 AC parts | Per-save |
| Mercenary Payday | Hold 100,000 C or more | Per-save |
| Corporate Favorite | Hold 500,000 C or more | Per-save |
| Drowning in Debt | Drop to -50,000 C or lower | Per-save |
| Full Human Plus | Reach max [Human Plus](AC1-Human-Plus) (level 6) | Per-save |
| Untouchable | Clear a mission with 95%+ AP | Per-save |
| Blade Master | Clear a mission using 0 ammo | Per-save |
| Nine-Ball Down | Clear the final campaign mission | Per-save |
| Arena Contender | Start a Split-Screen or [LAN VS](#lan-versus-play) | Global |
| Struggler | All missions with [H+ off](AC1-Human-Plus#pc-port-toggle-and-struggler-challenge) (1 run) | Per-save |
| Core Pride | Unlock all other achievements | Per-save |

---

## Technical Data

### `settings.ini` Reference

| Section | Key | Default | Values / Description |
|---|---|---:|---|
| `[System]` | `portable` | `0` | `0`/`1` — Store config, saves, achievements, and companion media next to the binary |
| `[System]` | `autosave` | `0` | `0`/`1` — Autosave active slot when returning to the Nest |
| `[Display]` | `gpu_renderer` | `1` | `1` = Vulkan GPU (when available), `0` = Software CPU |
| `[Display]` | `scale` | `1` | `1`–`8` (UI stepper: `1, 2, 3, 4, 6, 8`) |
| `[Display]` | `scale_filter` | `0` | `0` = Nearest, `1` = Pixel Art, `2` = Linear |
| `[Display]` | `wide` | `0` | `0` = `4:3`, `1` = `16:9` |
| `[Display]` | `pgxp` | `1` | `0`/`1` — PGXP geometry precision |
| `[Display]` | `pgxp_tex` | `1` | `0`/`1` — Perspective-correct 3D textures |
| `[Display]` | `pgxp_zbuf` | `1` | `0`/`1` — Reversed-Z depth buffer for opaque 3D polygons |
| `[Display]` | `sharpen` | `0` | `0`–`100` |
| `[Display]` | `scanlines` | `0` | `0` = Off, `1` = Light, `2` = Medium, `3` = Strong |
| `[Display]` | `framerate` | `2` | `0` = Original, `1` = 30, `2` = 60, `3` = 120, `4` = Unlocked |
| `[Display]` | `fullscreen` | `0` | `0`/`1` |
| `[Display]` | `vsync` | `1` | `0`/`1` |
| `[Display]` | `skip_startup_fmvs` | `0` | `0`/`1` — Skip startup intro FMVs only |
| `[Display]` | `skip_startup_all` | `0` | `0`/`1` — Skip splash, startup FMVs, and Push Start |
| `[Display]` | `skip_fmvs` | `0` | `0`/`1` — Skip all FMVs |
| `[Display]` | `custom_cutscenes` | `0` | `0`/`1` — Load replacement videos |
| `[Display]` | `cutscenes_dir` | *(empty)* | Override folder for custom cutscenes |
| `[Display]` | `camera_step` | `0` | `0`–`4` (`100%`–`200%` chase camera distance) |
| `[Controls]` | `deadzone_pct` | `10` | `0`–`50` — Stick deadzone percentage |
| `[Controls]` | `analog_curve` | `1` | `0` = Linear, `1` = Blended quadratic |
| `[Audio]` | `master_volume` | `100` | `0`–`100` |
| `[Audio]` | `custom_music` | `0` | `0`/`1` — Load replacement music tracks |
| `[Audio]` | `music_volume` | `100` | `0`–`100` |
| `[Audio]` | `music_shuffle` | `0` | `0`/`1` — Shuffle multi-track music pools |
| `[Audio]` | `music_loop` | `1` | `0`/`1` — Loop custom music tracks |
| `[Audio]` | `music_dir` | *(empty)* | Override folder for custom music |
| `[Cheats]` | `cheats_enabled` | `0` | `0`/`1` — Master toggle (disabled in VS/LAN) |
| `[Cheats]` | `cheat_max_credits` | `0` | `0`/`1` — Credits to `9,999,999 C` |
| `[Cheats]` | `cheat_infinite_ap` | `0` | `0`/`1` — Player AP locked to max |
| `[Cheats]` | `cheat_infinite_energy` | `0` | `0`/`1` — Generator energy locked to max |
| `[Cheats]` | `cheat_infinite_ammo` | `0` | `0`/`1` — Weapon ammo locked to capacity |
| `[Cheats]` | `cheat_unlock_all_parts` | `0` | `0`/`1` — All 138 obtainable parts |
| `[Cheats]` | `cheat_human_plus` | `0` | `0`/`1` — Human Plus level `>= 1` |
| `[Cheats]` | `cheat_unlimited_time` | `0` | `0`/`1` — Mission timer locked |
| `[Cheats]` | `cheat_weak_enemies` | `0` | `0`/`1` — Enemy AP set to `4` |
| `[LinkVS]` | `lan_port` | `19970` | `1`–`65535` — Default TCP port |
| `[LinkVS]` | `lan_host_ip` | `127.0.0.1` | Default LAN host address |

### Custom Music XA Slot Mapping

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

### Achievement Internal IDs and Storage

Stored in `achievements/slot<N>_BASCUS-94182<L>.txt` (per-save) and `achievements/global.txt` (`vs_contender`).

| Title | Internal ID |
|---|---|
| Raven Certified | `raven_certified` |
| First Sortie | `first_sortie` |
| Contract Regular | `five_wins` |
| Veteran Pilot | `ten_wins` |
| Ace Raven | `twenty_five_wins` |
| Full Roster | `all_missions` |
| Top Ten | `rank_top10` |
| Elite Five | `rank_top5` |
| Top of the Nest | `rank_1` |
| Rival Down | `ranked_rival` |
| Apex Predator | `all_rivals` |
| Field Salvage | `first_hidden` |
| Scavenger | `five_hidden` |
| Relic Hunter | `all_hidden` |
| Hangar Expansion | `armory_25` |
| Quartermaster | `armory_75` |
| Full Armory | `armory_all` |
| Mercenary Payday | `credits_100k` |
| Corporate Favorite | `credits_500k` |
| Drowning in Debt | `in_the_red` |
| Full Human Plus | `human_plus_max` |
| Untouchable | `untouchable` |
| Blade Master | `blade_master` |
| Nine-Ball Down | `final_clear` |
| Arena Contender | `vs_contender` |
| Struggler | `struggler` |
| Core Pride | `core_pride` |

### Command-Line Options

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

## References

1. `armored-core-pc` `host/config.h` and `host/config.c` (all INI sections, defaults, ranges, and settings menu mapping).
2. `host/card.c` (virtual memory card dirs and `.mcd`/`.gme`/`.vmp` auto-import).
3. `host/input.c` and `games/ac1/src/main/ovl_stub.c:601-616` (`Ac1_ApplyControlPreset`, keyboard defaults, proportional stick scaling).
4. `host/music.c:30-48` (17 XA-slot OST title mappings) and `host/cutscene.c` (`.STR` stem matching).
5. `host/sio_lan.h` and `host/sio_lan.c` (TCP serial-link LAN VS, default port `19970`).
6. `host/cheats.c` (cheat flags, session achievement lockout, VS/LAN guard).
7. `host/achievements.c` (27 achievements, storage paths, and `rivals_defeated >= 15` check at line `442`).
8. `host/host.c:1079` (command-line flag usage).

---

## See also

- [Aftonstjarna/Armored-Core-PC](https://github.com/Aftonstjarna/Armored-Core-PC) — PC port repository
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
- [Human Plus](AC1-Human-Plus#pc-port-toggle-and-struggler-challenge) — How *Disable Human+* and *Struggler* work
- [Progression and Endings](AC1-Progression-and-Endings) — Retail completion percentage vs. PC port achievements
