> [Home](Home) · Research

# Research and Primary Sources

Every mission record, hidden part location, mechanic, and port setting in this wiki is verified against retail *Armored Core* (`SCUS-94182` / `SLUS_013.23`) disc data, decompiled C overlays, or `armored-core-pc` host source files.

## Retail Disc Data and Decompiled Overlays

| Source | Contents Verified | Used In |
|---|---|---|
| `GG/MS/MIS.T` | Subfile 0 (`State3750 + 0xC4`) mission metadata table (`lo`, `hi`, `kind`, titles, `fee`, `deposit`, overlay index, `rankTbl`) and briefing text entries (requesters, advance/success strings, theaters) | [Missions](AC1-Missions), [Progression and Endings](AC1-Progression-and-Endings) |
| `FDAT_201.BIN` / `fdat201.c` | Nest menus, `k_hidden` list, mission-clear bonus parts, 11/21-mission shop unlocks, 15 ranked Ravens (`D_800BDFC8`, `D_800BE0C8`), Human Plus `-50,000 C` reset and `Rebel###` callsign generator, movie table (`D_800BDC68`), Overweight AC unlock (`D_80039D22`), retail `Overall %` formula, secret garage pilot rename combos | [Missions](AC1-Missions), [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets), [Human Plus](AC1-Human-Plus), [Progression and Endings](AC1-Progression-and-Endings) |
| `FDAT_202.BIN` / `fdat202.c` | In-mission event dispatcher (`func_8008A0B0`, `cmd` `5`/`6`/`7`), Human Plus combat checks (blade wave, kneeling cancel, energy efficiency), pause camera/HUD-off/map/abort button combos | [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets), [Human Plus](AC1-Human-Plus) |
| `FDAT_203.BIN`, `FDAT_204.BIN` | Link / LAN VS (`0x5A`–`0x5E`) and Split-Screen VS (`0x50`–`0x54`) runtime overlays | [Progression and Endings](AC1-Progression-and-Endings), [PC Port Guide](AC1-PC-Port-Guide) |
| `FDAT_000.BIN`–`FDAT_120.BIN` and odd data files (`FDAT_001.BIN`–`FDAT_121.BIN`) | Hidden part pickup object coordinates and event commands (`cmd=6` and `cmd=7`), rival defeat triggers (`D_80049E74`, `D_80049E78`) | [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets), [Progression and Endings](AC1-Progression-and-Endings) |

## PC Port Source (`armored-core-pc`)

| Module | Contents Verified | Used In |
|---|---|---|
| `host/config.h`, `host/config.c` | All `settings.ini` sections, keys, defaults, and ranges | [PC Port Guide](AC1-PC-Port-Guide) |
| `host/achievements.c` | All 27 offline achievements, IDs, descriptions, unlock checks, `opt_disable_hp`, and `Struggler` tracking | [Human Plus](AC1-Human-Plus), [PC Port Guide](AC1-PC-Port-Guide) |
| `host/card.c` | Virtual memory card directories (`slot0`, `slot1`) and `.mcd`/`.gme`/`.vmp` auto-import | [PC Port Guide](AC1-PC-Port-Guide) |
| `host/input.c`, `games/ac1/src/main/ovl_stub.c` | Keyboard defaults, `Analog` and `Original` presets, proportional stick rescaling, deadzone and curve | [PC Port Guide](AC1-PC-Port-Guide) |
| `host/music.c` | Companion/override music lookup and all 17 XA-slot OST title mappings | [PC Port Guide](AC1-PC-Port-Guide) |
| `host/cutscene.c` | Companion/override cutscene lookup and `.STR` stem matching | [PC Port Guide](AC1-PC-Port-Guide) |
| `host/cheats.c` | Single-player cheat flags, session achievement lockout, and VS/LAN guard | [PC Port Guide](AC1-PC-Port-Guide) |
| `host/sio_lan.h`, `host/sio_lan.c` | TCP serial-link LAN VS host/join defaults and port `19970` | [PC Port Guide](AC1-PC-Port-Guide) |
| `host/host.c` | Command-line flags and usage | [PC Port Guide](AC1-PC-Port-Guide) |

## Indexed Pages

- [Armored Core (1997)](Armored-Core-1997)
- [Missions](AC1-Missions)
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets)
- [Human Plus](AC1-Human-Plus)
- [Progression and Endings](AC1-Progression-and-Endings)
- [PC Port Guide](AC1-PC-Port-Guide)
