> [Home](Home) · Research

# Research and Primary Sources

Every mission record, hidden part location, mechanic, and port setting in this wiki is verified against retail *Armored Core* (`SCUS-94182` / `SLUS_013.23`) disc data, decompiled C overlays, or `armored-core-pc` host source files.

## Retail Disc Data and Decompiled Overlays

| Source | Contents Verified | Used In |
|---|---|---|
| `GG/MS/MIS.T` | Subfile 0 (`State3750 + 0xC4`) mission metadata table (`lo`, `hi`, `kind`, titles, `fee`, `deposit`, overlay index, `rankTbl`), briefing text entries (requesters, advance/success strings, theaters), and subfile `0x331` part shop descriptions (`func_80093C3C`) | [Missions](AC1-Missions), [Parts](AC1-Parts), [Progression and Endings](AC1-Progression-and-Endings) |
| `FDAT_201.BIN` / `fdat201.c` | Nest menus, part stat tables (`D_800B91F4`–`D_800BB540`), optional descriptions (`D_800B8A30`), initial owned/shop stock (`D_800B70D4`, `D_800B7174`), `k_hidden` list, mission-clear bonus parts, 11/21-mission shop unlocks, 15 ranked Ravens (`D_800BDFC8`, `D_800BE0C8`), Human Plus `-50,000 C` reset and `Rebel###` callsign generator, movie table (`D_800BDC68`), Overweight AC unlock (`D_80039D22`), retail `Overall %` formula, secret garage pilot rename combos, `CoreFit` table (`D_800BCFD8`), scalar weight and booster stat formulas (`func_8009C964`) | [Missions](AC1-Missions), [Parts](AC1-Parts), [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets), [Human Plus](AC1-Human-Plus), [Progression and Endings](AC1-Progression-and-Endings), [Movement and Kaze](AC1-Movement-and-Kaze) |
| `FDAT_202.BIN` / `fdat202.c` | In-mission event dispatcher (`func_8008A0B0`, `cmd` `5`/`6`/`7`), Human Plus combat checks (blade wave, kneeling cancel, energy efficiency), pause camera and HUD-off button combos, walk-start root motion and walk-to-skate handoff (`func_8004E22C`, `func_800766E0`, `func_8007EF94`, `func_8007B994`), stagger entry and recovery (`func_8007DB98`, `func_8007B868`), missile launch, spread, and homing tables (`func_8007CD74`, `func_8007D068`, `func_80084314`, `D_8008E610`, `D_8009019C`) | [Parts](AC1-Parts), [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets), [Human Plus](AC1-Human-Plus), [Movement and Kaze](AC1-Movement-and-Kaze) |
| `FDAT_203.BIN`, `FDAT_204.BIN` | Link / LAN VS (`0x5A`–`0x5E`) and Split-Screen VS (`0x50`–`0x54`) runtime overlays | [Progression and Endings](AC1-Progression-and-Endings), [PC Port Guide](AC1-PC-Port-Guide) |
| `FDAT_000.BIN`–`FDAT_120.BIN` and odd data files (`FDAT_001.BIN`–`FDAT_121.BIN`) | Hidden part pickup object coordinates and event commands (`cmd=6` and `cmd=7`), rival defeat triggers (`D_80049E74`, `D_80049E78`), player spawns and reach/escape/delivery objective trigger zones (Chunks 7, 9, 12) | [Missions](AC1-Missions), [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets), [Progression and Endings](AC1-Progression-and-Endings) |
| `GG/P0/PA00.T`–`GG/P3/PA71.T` | `MotionClip` / `MotionMark` walk-start root-motion tables across all 72 player skeleton archives; Kaze `mode 0x12` data in `PA11.T`, `PA13.T`, `PA27.T`; weapon TMD muzzle attachment pairs (`func_80055A24`) | [Parts](AC1-Parts), [Movement and Kaze](AC1-Movement-and-Kaze) |
| ACPP `fdat201.c`, MoA `fdat206.c` / `fdat209.c` | Cross-game `CoreFit` lookup (`D_800BC7B8` `XXA-S0` Core `3` alias to `0` in *Project Phantasma*; `D_800D4A64` and `func_8007FFF0` / `func_8008389C` / `func_800542D4` in *Master of Arena*) | [Movement and Kaze](AC1-Movement-and-Kaze) |

## PC Port Source (`armored-core-pc`)

| Module | Contents Verified | Used In |
|---|---|---|
| `host/config.h`, `host/config.c` | All `settings.ini` sections, keys, defaults, and ranges | [PC Port Guide](AC1-PC-Port-Guide) |
| `host/achievements.c` | All 27 offline achievements, IDs, descriptions, unlock checks, `opt_disable_hp`, and `Struggler` tracking | [Human Plus](AC1-Human-Plus), [PC Port Guide](AC1-PC-Port-Guide) |
| `host/card.c` | Playthrough-paged 99-slot save system and `.mcd` auto-import | [PC Port Guide](AC1-PC-Port-Guide) |
| `host/input.c`, `games/ac1/src/main/ovl_stub.c` | Keyboard defaults, `Analog` and `Original` presets, radial deadzone, `analog_360`, and proportional stick rescaling | [PC Port Guide](AC1-PC-Port-Guide), [Movement and Kaze](AC1-Movement-and-Kaze) |
| `host/music.c` | Companion/override music lookup and all 17 XA-slot OST title mappings | [PC Port Guide](AC1-PC-Port-Guide) |
| `host/cutscene.c` | Companion/override cutscene lookup and `.STR` stem matching | [PC Port Guide](AC1-PC-Port-Guide) |
| `host/cheats.c` | Single-player cheat flags, session achievement lockout, and VS/LAN guard | [PC Port Guide](AC1-PC-Port-Guide) |
| `host/sio_lan.h`, `host/sio_lan.c` | TCP sideband / lockstep LAN VS transport and port `19970` | [PC Port Guide](AC1-PC-Port-Guide) |
| `host/rollback.h`, `host/rollback.c` | UDP rollback netcode, wire v2 quantized analog packets, `AUTO` input delay, and `F3` netgraph telemetry | [PC Port Guide](AC1-PC-Port-Guide) |
| `host/emblem/*`, `docs/EMBLEM_TOOLS.md` | Garage emblem editor tools, `[Garage]` toggles, disc sample loading, and PNG save/import | [PC Port Guide](AC1-PC-Port-Guide) |
| `host/host.c`, `CHANGELOG.md` | Command-line flags, usage, and `v0.1.0`–`v0.2.0` release notes | [PC Port Guide](AC1-PC-Port-Guide) |

## Indexed Pages

- [Armored Core (1997)](Armored-Core-1997)
- [Missions](AC1-Missions)
- [Parts](AC1-Parts)
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets)
- [Human Plus](AC1-Human-Plus)
- [Progression and Endings](AC1-Progression-and-Endings)
- [Movement and Kaze](AC1-Movement-and-Kaze)
- [PC Port Guide](AC1-PC-Port-Guide)
