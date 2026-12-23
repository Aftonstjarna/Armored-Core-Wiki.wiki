> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · Missions

# Armored Core (1997) — Missions

Complete mission table verified directly against retail `GG/MS/MIS.T` (subfile 0 and briefing entries) and `FDAT_201.BIN` (`fdat201.c`).

| At a Glance | Details |
|---|---|
| **Introductory Test** | Raven Test (`0x00` / `FDAT_000`) |
| **Playable Campaign Slots** | 47 (`0x01`–`0x32`, excluding omitted `0x10`, `0x1D`, `0x27`) |
| **Omitted / Cut Slots** | 3 (`0x10`, `0x1D`, `0x27`) |
| **Alignment Branches** | Positive = Murakumo (`kind` `1`/`2`), Negative = Chrome (`kind` `-1`/`-2`) |
| **Primary Data Source** | `GG/MS/MIS.T` (`State3750 + 0xC4`), `FDAT_201.BIN` |

**Contents:** [Raven Test](#raven-test) · [Campaign Missions](#campaign-missions) · [Cut and Omitted Mission Slots](#cut-and-omitted-mission-slots) · [Notes and quirks](#notes-and-quirks) · [See also](#see-also)

---

## Raven Test

Before entering the Nest on a new save, the player runs the introductory **Raven Test** (`FDAT_000.BIN`). Its briefing text is stored at `MIS.T` entry `1` (associated with slot `0x00`):

- **Requester:** Ravens' Nest
- **Objective:** Survive for 3 minutes against the test MTs and destroy targets.
- **Payout text vs. table:** The briefing reads `Advance: 0 C` / `Upon success: 180000 C`, while the `MIS.T` metadata table stores `deposit = 200000 C` under slot `0x00` (`Dummy00`).

---

## Campaign Missions

All 47 playable campaign entries (`0x01`–`0x32`, omitting `0x10`, `0x1D`, and `0x27`), sorted by campaign availability order (`Lo`, then `Hi`, then `ID`, with `0x31` placed immediately after `0x30` as the final-sequence continuation). `Lo–Hi` is the internal campaign counter (`count`) availability window. `Kind` restricts late-campaign branching when `count >= 26` (`0x1A`): `1`/`2` require positive alignment (Murakumo), `-1`/`-2` require negative alignment (Chrome), and `0` appears on either route. `Align` (`rankTbl`) adds to alignment on success and subtracts on failure.

| ID | Title | Requester | Theater | Lo–Hi | Kind | Advance | Reward | Total | Align | Overlay | Special |
|---|---|---|---|---:|---:|---:|---:|---:|---:|---|---|
| `0x1E` | Eliminate Squatters | Zam City Guard | Old Factory, East Zam City | 1–3 | 0 | 0 | 14,000 | 14,000 | 0 | `FDAT_060` | — |
| `0x22` | Eliminate Strikers | Chrome | Doan Bridge, Avalon Valley | 1–3 | 0 | 0 | 13,000 | 13,000 | -1 | `FDAT_068` | Hidden: `WR-L24` |
| `0x20` | Destroy Unknown MTs | Isaac City Guard | Isaac City Sewers | 2–4 | 0 | 0 | 12,000 | 12,000 | 0 | `FDAT_064` | — |
| `0x25` | Reclaim Oil Facility | Chrome | Oil Extraction Facility "Tide" | 2–8 | 0 | 0 | 18,000 | 18,000 | -2 | `FDAT_074` | — |
| `0x23` | Stop Security MTs | Fortgarden Guard | — | 3–6 | 0 | 0 | 17,000 | 17,000 | 0 | `FDAT_070` | — |
| `0x21` | Rescue Transport Truck | Chrome | Inside Nassau Tunnel | 4–6 | 0 | 0 | 20,000 | 20,000 | -2 | `FDAT_066` | — |
| `0x1F` | Eliminate Squatters | Zam City Guard | Old Factory, East Zam City | 6–9 | 0 | 0 | 19,000 | 19,000 | 0 | `FDAT_062` | — |
| `0x02` | Remove Gun Emplacement | Murakumo Millennium | Chrome Gun Emplacement | 6–10 | 0 | 0 | 0 | 0 | +2 | `FDAT_004` | Free part: `LN-SSVT` |
| `0x05` | Worker Robot Removal | Murakumo Millennium | Isaac City Power Plant No. 7 | 7–9 | 0 | 7,000 | 10,000 | 17,000 | 0 | `FDAT_010` | — |
| `0x01` | Stop Terrorist Threat | Isaac City Guard | Isaac City Sewer | 7–11 | 0 | 0 | 22,000 | 22,000 | +1 | `FDAT_002` | — |
| `0x03` | Rescue Survey Team | Earth Environment | Old Military Facility | 9–13 | 0 | 0 | 25,000 | 25,000 | +1 | `FDAT_006` | — |
| `0x04` | Terrorist Pursuit | Isaac City Guard | Isaac City Parking Garage | 10–11 | 0 | 0 | 23,000 | 23,000 | -1 | `FDAT_008` | — |
| `0x1C` | Attack Urban Center | Chrome | Gal City Office District | 11–14 | 0 | 0 | 0 | `------` | 0 | `FDAT_056` | Defeats Losvaize; briefing reads `Based on results` |
| `0x09` | Destroy Fuel Depot | Murakumo Millennium | Chemical-Dyne Lab Fuel Depot | 11–15 | 0 | 0 | 21,000 | 21,000 | +2 | `FDAT_018` | Hidden: `WG-1-KARASAWA` |
| `0x08` | Guard Freight Train | Murakumo Millennium | Heavensrock Supply Depot No. 6 | 12–14 | 0 | 12,000 | 20,000 | 32,000 | +2 | `FDAT_016` | Hidden: `HD-X1487`; failure swaps `0x1B` for `0x32` |
| `0x0A` | Prototype MT Test | Chrome | Chrome Weapons Lab | 13–15 | 0 | 0 | 28,000 | 28,000 | -1 | `FDAT_020` | — |
| `0x06` | Secret Factory Recon | Murakumo Millennium | Whiteland Area Snowy Region | 16 | 0 | 0 | 32,000 | 32,000 | +3 | `FDAT_012` | Hidden: `WM-S60/4` |
| `0x28` | Guard Factory Entrance | Chrome | Snowy Region, Whiteland Area | 16 | 0 | 0 | 32,000 | 32,000 | -3 | `FDAT_080` | Hidden: `B-T001` |
| `0x24` | Stop Gang, "Dark Soul" | Murakumo Millennium | Zahm Desert | 17–20 | 0 | 0 | 0 | 0 | 0 | `FDAT_072` | Free part: `SP-AXL` |
| `0x11` | Guard Wharf Warehouse | Murakumo Millennium | Warehouse No. 5 | 17–21 | 0 | 0 | 32,000 | 32,000 | +2 | `FDAT_034` | Hidden: `RZT-333` (pickup ends mission as failure) |
| `0x2D` | Stop Security MT | Earth Environment | Old Military Facility | 17–21 | 0 | 0 | 38,000 | 38,000 | +1 | `FDAT_090` | — |
| `0x18` | Destroy Plus Escapee | Murakumo Millennium | Old Jiriera City Building | 19–20 | 0 | 0 | 5,000 | 5,000 | 0 | `FDAT_048` | Hidden: `GBG-XR` |
| `0x0E` | Repulse Enemy Attack | Murakumo Millennium | Murakumo Transport Blimp | 19–22 | 0 | 0 | 32,000 | 32,000 | +2 | `FDAT_028` | — |
| `0x07` | Exterminate Organisms | Gal City Guard | Gal City Office District | 19–23 | 0 | 0 | 30,000 | 30,000 | 0 | `FDAT_014` | Hidden: `QX-AF` |
| `0x26` | Recover Capsules | Chrome | Murakumo Human Plus Lab | 20–24 | 0 | 0 | 30,000 | 30,000 | -2 | `FDAT_076` | — |
| `0x0D` | Prototype MT Test | Chrome | Test Track No. 6 | 22–25 | 0 | 0 | 0 | 0 | -1 | `FDAT_026` | Free part: `SP-SAP` |
| `0x1A` | Destroy Plane Computer | Chrome | Giant Crater "Big Hit" | 22–25 | 0 | 15,000 | 25,000 | 40,000 | -2 | `FDAT_052` | Defeats Mizuho Kamui |
| `0x0B` | Guard Airplane | Murakumo Millennium | — | 23–25 | 0 | 0 | 34,000 | 34,000 | +1 | `FDAT_022` | — |
| `0x2E` | Destroy Base Computer | Chrome | Old Military Facility | 23–25 | 0 | 13,000 | 25,000 | 38,000 | -2 | `FDAT_092` | — |
| `0x1B` | AC Battle | Ravens' Nest | — | 26–28 | 0 | 0 | 42,000 | 42,000 | 0 | `FDAT_054` | Defeats Barutazaru |
| `0x2A` | Release Organisms | Murakumo Millennium | Chemical-Dyne Lab No. 4 | 26–28 | +1 | 0 | 32,000 | 32,000 | 0 | `FDAT_084` | — |
| `0x32` | AC Battle | Ravens' Nest | — | 26–28 | 0 | 0 | 42,000 | 42,000 | 0 | `FDAT_120` | Replaces `0x1B` when `0x08` failed without clearing |
| `0x2C` | Kill "Struggle" Leader | Chrome | Ruins of Vaella, Dragna Region | 26–29 | -1 | 18,000 | 20,000 | 38,000 | 0 | `FDAT_088` | Hidden: `LS-99-MOONLIGHT` |
| `0x12` | Remove Base Occupants | Boss Savage | Undersea Base Off Agrea Island | 27–29 | 0 | 35,000 | 0 | 35,000 | 0 | `FDAT_036` | — |
| `0x0C` | Stop Gas Exposure | Ravens' Nest | Old Chemical Weapons Factory | 28–31 | 0 | 20,000 | 25,000 | 45,000 | 0 | `FDAT_024` | — |
| `0x0F` | Exterminate Organisms | Chemical-Dyne | Chemical-Dyne Lab No. 4 | 29–31 | 0 | 0 | 40,000 | 40,000 | 0 | `FDAT_030` | — |
| `0x13` | Destroy Space Catapult | Chrome | Space Station Kaede | 29–31 | -1 | 0 | 35,000 | 35,000 | 0 | `FDAT_038` | — |
| `0x19` | Destroy Intruders | Earth Environment | Reclamation Plant Blast Furnace | 29–31 | +1 | 12,000 | 30,000 | 42,000 | 0 | `FDAT_050` | Hidden: `WG-FG99` |
| `0x29` | Capture Space Station | Chrome | Space Station Kaede | 32 | -2 | 0 | 45,000 | 45,000 | 0 | `FDAT_082` | — |
| `0x2B` | Retake Air Cleaner | Murakumo Millennium | Isaac City Air Cleaner | 32 | +1 | 0 | 46,000 | 46,000 | 0 | `FDAT_086` | Hidden: `WX-S800-GF` |
| `0x14` | Destroy Base Generator | Chrome | Lunar Base Roa | 33 | -2 | 20,000 | 28,000 | 48,000 | 0 | `FDAT_040` | — |
| `0x17` | Chrome Uprising | Murakumo Millennium | — | 33 | +1 | 20,000 | 28,000 | 48,000 | 0 | `FDAT_046` | — |
| `0x15` | Mop Up Chrome Remnants | Murakumo Millennium | Avalon Valley Military Base | 34 | +1 | 0 | 50,000 | 50,000 | 0 | `FDAT_042` | Ending branch (`ACED5` on failure) |
| `0x16` | Destroy "Justice" | Chrome | Giant Gun "Justice" | 34 | -2 | 0 | 50,000 | 50,000 | 0 | `FDAT_044` | Ending branch (`ACED5` on failure) |
| `0x2F` | Mop Up Chrome Remnants | Ravens' Nest | Old Chrome Military Facility | 35 | 0 | 0 | 48,000 | 48,000 | 0 | `FDAT_094` | Defeats Boss Savage; `ACED5` on failure |
| `0x30` | Destroy Floating Mines | Ravens' Nest | Ravens' Nest HQ | 36 | 0 | 0 | 50,000 | 50,000 | 0 | `FDAT_096` | Final sequence; sets clear/fail flags for `0x30` and `0x31` |
| `0x31` | Destruction of Ravens | — | — | — | 0 | 0 | 0 | 0 | 0 | `FDAT_098` | Defeats Hustler One (Nine-Ball) |

---

## Cut and Omitted Mission Slots

`MIS.T` retains metadata and briefing text for one dummy slot and three cut missions that are excluded from normal rotation (`Lo = -1`, `Hi = -1`) and from `func_80086750()` / `func_800867C4()`.

| ID | Slot Title | Requester | Briefing Advance / Reward | Theater | Overlay |
|---|---|---|---|---|---|
| `0x00` | Dummy00 | Ravens' Nest | `0 C` / `180,000 C` (table: `200,000 C`) | — | `FDAT_000` |
| `0x10` | 16 Omitted | Chrome | `22,000 C` / `30,000 C` | Murakumo AC Test Center | `FDAT_032` |
| `0x1D` | 29 Omitted | Chrome | `0 C` / `87,000 C` | — | `FDAT_058` |
| `0x27` | 39 Omitted | Chrome | `20,000 C` / `25,000 C` | Coastline of Devon Region | `FDAT_078` |

---

## Notes and quirks

- **Mission-clear free parts:** Clearing `0x02` awards `LN-SSVT`, clearing `0x0D` awards `SP-SAP`, and clearing `0x24` awards `SP-AXL` (if not already owned or stocked in the shop).
- **Shop unlocks by mission count:** Reaching `count >= 11` adds 4 parts to shop stock; reaching `count >= 21` adds 3 dual-mountable weapon parts (stock `2` each). See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets#campaign-milestone-shop-unlocks-7).
- **`0x1C` display quirk:** `func_80087EB8` prints `------` instead of a credit total for *Attack Urban Center*, because payout depends on performance in the mission.
- **`0x11` availability lock:** *Guard Wharf Warehouse* is skipped in normal rotation once `RZT-333` (`0x7A`) is owned or present in shop stock (`D_80031A94[0x7A]` or `D_80031B34[0x7A]`).
- **Final sequence flags:** Completing or failing `0x30` (*Destroy Floating Mines*) or `0x31` (*Destruction of Ravens*) sets both `flags[0x30]` and `flags[0x31]` together (`fdat201.c:20449-20451`, `20490-20492`).
- **`0x1B` vs. `0x32`:** Failing `0x08` (*Guard Freight Train*) without later clearing it switches the rank `26–28` *AC Battle* from `0x1B` (`FDAT_054`, Barutazaru) to `0x32` (`FDAT_120`).
- **Free Play and Overweight unlock:** Clearing all 47 playable slots (`func_800867C4()`) unlocks Free Play replay and sets `D_80039D22 = 1`, permitting overweight ACs to sortie.

---

## See also

- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets) — Exact pickup coordinates for all 11 hidden parts
- [Progression and Endings](AC1-Progression-and-Endings) — Alignment branching, ranked Ravens, and endings
