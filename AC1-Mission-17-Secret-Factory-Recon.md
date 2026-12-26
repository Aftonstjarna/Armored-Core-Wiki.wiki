> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Secret Factory Recon

# Mission 17: Secret Factory Recon

Retail mission briefing, payout details, and unlocks for *Secret Factory Recon*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Murakumo Millennium |
| **Location** | Whiteland Area Snowy Region |
| **Availability Window** | 16 |
| **Route** | Any |
| **Payout** | 0 C advance / 32,000 C reward (32,000 C total) |
| **Alignment Shift** | Murakumo +3 |
| **Ranking Points** | `+500` on clear |
| **Enemy Forces** | Unknown |
| **Objective** | Find entrance, destroy lock |
| **Music Track** | Integrity |
| **Unlocks & Notes** | Hidden part: [WM-S60/4](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11) |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Objective Coordinates](#objective-coordinates) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> Our intelligence has determined that Chrome has an underground factory in the snowy region of Whiteland. We plan to send our Special Forces to destroy the factory.
>
> We are looking for someone to scout out the entrance to the factory in advance of the attack. Your mission is to find the point of entry and destroy the door lock system.
>
> There is no particular need to engage the enemy, but we will pay an 800 C bonus per enemy MT destroyed.
>
> The main force will attack 6 minutes after you start, so your executing the mission within this time limit is absolutely necessary for the surprise attack to succeed.
>
> Due to its nature, this mission will be a night maneuver.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 0 C up front and 32,000 C upon completion (32,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Alignment shift:** Clearing shifts alignment toward **Murakumo** (`+3`); failing shifts it toward **Chrome** (`-3`).<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+500` ranking points.<sup>[&#91;1&#93;](#references)</sup>
- **Hidden part — [WM-S60/4](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11) (Back Small Missile):** Located in the far southwest section of the snowy plain outside the base perimeter: from the high drop-in spawn, head west-southwest (at your 11 when spawned, ~`19,240` units) and descend `4,775` units to the snowfield. Inside a lone destructible snow-dusted gray metal crate (`1,000 HP`) with `WM-S60/4` stenciled in red lettering on its side, west-northwest of the nearby outer enemy emplacements. Press Activate against the crate to collect the part through its wall, or destroy it to uncover the part sitting inside. Coordinates: `(-15307, -625, -14663)`. The mission continues normally after pickup, and selling the part moves it into shop stock.<sup>[&#91;2&#93;](#references)</sup>

---

## Objective Coordinates

Locate the underground factory entrance and destroy the door lock system (`AREA[254]`, `cmd=9, b=0` → `func_801C791C` clears the mission) within the 6-minute limit.<sup>[&#91;2&#93;](#references)</sup>

| Point | Coordinates (`-Y` up) | Trigger Box / Details |
|---|---|---|
| Player Spawn | `(3000, -5400, -8750)` | `yaw 90°` (elevated drop-in point) |
| Factory Entrance Lock (`AREA[254]`) | `(7500, -500, 7500)` | Box `(6250, -625, 6250)` to `(8750, -375, 8750)`; ~`16,862` units north-northeast horizontally, `4,900` units lower than spawn |

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x06` |
| Overlay / Data File | `FDAT_012.BIN` / `FDAT_013.BIN` |
| Availability (`lo` / `hi`) | `16` / `16` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `+3` |
| Ranking `payTbl` | `500` |
| BGM (`unkC04`) | Integrity — `BGM00_03` (`unkC04=3`) |
| `MIS.T` Briefing Pages | `[96, 98, 100, 102, 104, 106, 108]` |
| Hidden Part Slot / Event | `0x5F` (`WM-S60/4`), `cmd=7`, pos `(-15307, -625, -14663)` |
| Player Spawn (`-Y` up) | `(3000, -5400, -8750), yaw 90°` |
| Objective Trigger | `AREA[254]`, `cmd=9` (`b=0` → `func_801C791C`), box `(6250, -625, 6250)..(8750, -375, 8750)` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[96, 98, 100, 102, 104, 106, 108]`).
2. Hidden part `WM-S60/4` (`0x5F`), player spawn, and lock target `AREA[254]` extracted from `FDAT_013.BIN` (Chunks 7, 9, 12); event `cmd=7` (`func_8008A0B0` in `fdat202.c:24648-24651`) and clear handler `func_801C791C` in `fdat012.c`.

---

## See also

- Previous: [Mission 16: Prototype MT Test](AC1-Mission-16-Prototype-MT-Test)
- Next: [Mission 18: Guard Factory Entrance](AC1-Mission-18-Guard-Factory-Entrance)
- [Missions](AC1-Missions) — Full campaign mission table
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets) — Full unlockables list
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
