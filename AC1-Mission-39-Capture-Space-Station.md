> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Capture Space Station

# Mission 39: Capture Space Station

Retail mission briefing, payout details, and unlocks for *Capture Space Station*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Chrome |
| **Location** | Space Station Kaede |
| **Availability Window** | 32 |
| **Route** | Chrome |
| **Payout** | 0 C advance / 45,000 C reward (45,000 C total) |
| **Alignment Shift** | Neutral |
| **Ranking Points** | `+800` on clear |
| **Enemy Forces** | MTs (unknown no.) |
| **Objective** | Transport the supply materiel |
| **Music Track** | Dynamic / mission-scripted |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Objective Coordinates](#objective-coordinates) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> We have decided to carry out an operation intended to occupy the Murakumo's base of activities, the Space Station "Kaede".
>
> Since our single ship attack failed the other day, the pace of the Murakumo's activities in space have picked up extraordinarily.
>
> Large amounts of materiel have been carried off to space, and "Kaede" is rapidly becoming a fortress. If we leave this as is, it will only become more difficult to act later.
>
> Our First Division has already begun fighting. Your mission is to support the invasion troops. Bring materiel to the supply vehicles engaged in combat.
>
> The enemy forces are more numerous than expected and the supply materiel may not be in time. Place the materiel in the catapult.
>
> Capture the catapult and pass the materiel on to the supply corps. Murakumo is planning something in space. We must stop them before it is too late.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 0 C up front and 45,000 C upon completion (45,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+800` ranking points.<sup>[&#91;1&#93;](#references)</sup>
- **Route exclusivity:** Only appears on the **Chrome** branch (campaign window 26 and later).<sup>[&#91;2&#93;](#references)</sup>

---

## Objective Coordinates

Pick up the supply materiel (`OBJ[10]`, activates `AREA[60]`), then deliver it to the catapult loading point (`AREA[144]`, `deps=(60, 1)`, triggers `AREA[61]` → `cmd=5` mission clear).<sup>[&#91;3&#93;](#references)</sup>

| Point | Coordinates (`-Y` up) | Trigger Box / Details |
|---|---|---|
| Player Spawn | `(2, 2500, 12000)` | `yaw 180°` (entry airlock) |
| Supply Materiel Pickup (`OBJ[10]`) | `(-438, -438, 12940)` | Upper deck above the airlock (`2,938` units higher, ~`1,038` units horizontally from spawn) |
| Catapult Delivery Point (`AREA[144]`) | `(5000, 2500, -6875)` *(center `(4969, 2187, -6875)`)* | Trigger box `(4438, 1875, -8125)` to `(5500, 2500, -5625)`; ~`19,526` units south-southeast of spawn; clears once materiel is collected (`deps=(60, 1)`) |

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x29` |
| Overlay / Data File | `FDAT_082.BIN` / `FDAT_083.BIN` |
| Availability (`lo` / `hi`) | `32` / `32` |
| Route `kind` | `-2` |
| Alignment `rankTbl` | `0` |
| Ranking `payTbl` | `800` |
| BGM (`unkC04`) | Dynamic / mission-scripted — `0xFF` (scripted or none) |
| `MIS.T` Briefing Pages | `[656, 658, 660, 662, 664, 666, 668, 670]` |
| Player Spawn (`-Y` up) | `(2, 2500, 12000), yaw 180°` |
| Objective Triggers | Pickup `OBJ[10]` at `(-438, -438, 12940)` (`cmd=10` → `AREA[60]`); Delivery `AREA[144]` (`cmd=10`, `deps=(60, 1)` → `AREA[61]` `cmd=5`) |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[656, 658, 660, 662, 664, 666, 668, 670]`).
2. `func_80086F10` in `fdat201.c:20639-20647` filters `kind` when `count >= 0x1A` (`26`).
3. Player spawn, supply materiel `OBJ[10]`, and delivery zone `AREA[144]` extracted from `FDAT_083.BIN` (Chunks 7, 9, 12); area handlers in `fdat082.c`.

---

## See also

- Previous: [Mission 38: Destroy Intruders](AC1-Mission-38-Destroy-Intruders)
- Next: [Mission 40: Retake Air Cleaner](AC1-Mission-40-Retake-Air-Cleaner)
- [Missions](AC1-Missions) — Full campaign mission table
- [Progression and Endings](AC1-Progression-and-Endings) — Rankings, routes, and endings
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
