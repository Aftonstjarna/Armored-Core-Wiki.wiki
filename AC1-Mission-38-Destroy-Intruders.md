> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Destroy Intruders

# Mission 38: Destroy Intruders

Retail mission briefing, payout details, and unlocks for *Destroy Intruders*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Earth Environment |
| **Location** | Reclamation Plant Blast Furnace |
| **Availability Window** | 29–31 |
| **Route** | Murakumo |
| **Payout** | 12,000 C advance / 30,000 C reward (42,000 C total) |
| **Alignment Shift** | Neutral |
| **Ranking Points** | `+680` on clear |
| **Enemy Forces** | 6 Battle MTs |
| **Objective** | Destroy all intruders |
| **Music Track** | Dynamic / mission-scripted |
| **Unlocks & Notes** | Hidden part: [WG-FG99](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11) |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> Several armed MTs have broken into a resource reclamation plant owned by the Committee.
>
> They are probably terrorists employed by those who want to distort our activities.
>
> We have taken out several MTs but with heavy damage. So we are asking the Ravens for help.
>
> We have closed the gates within the plant to push them gradually into a large blast furnace in the center. We want you to pound them there.
>
> Naturally, the blast furnace is very hot. If you fall, your AC cannot survive. Making good use of the geography will be the key to the battle. Good luck.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 12,000 C up front and 30,000 C upon completion (42,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+680` ranking points.<sup>[&#91;1&#93;](#references)</sup>
- **Route exclusivity:** Only appears on the **Murakumo** branch (campaign window 26 and later).<sup>[&#91;3&#93;](#references)</sup>
- **Hidden part — [WG-FG99](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11) (Right Arm Flamethrower):** Located in the west side furnace bay: turn west (at your 9 when spawned, ~`3,435` units horizontally) from your starting position inside the blast furnace and drop down `1,250` units into the adjacent side bay. Inside a destructible low rectangular rusty-brown paneled crate (`1,000 HP`) with `WG-FG99` stenciled across its long side, flush against the far west wall. Press Activate against the crate to collect the part through its wall, or destroy it to uncover the part sitting inside. Coordinates: `(-3597, 2500, -10)`. The mission continues normally after pickup, and selling the part moves it into shop stock.<sup>[&#91;2&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x19` |
| Overlay / Data File | `FDAT_050.BIN` / `FDAT_051.BIN` |
| Availability (`lo` / `hi`) | `29` / `31` |
| Route `kind` | `1` |
| Alignment `rankTbl` | `0` |
| Ranking `payTbl` | `680` |
| BGM (`unkC04`) | Dynamic / mission-scripted — `0xFF` (scripted or none) |
| `MIS.T` Briefing Pages | `[400, 402, 404, 406, 408, 410, 412]` |
| Hidden Part Slot / Event | `0x88` (`WG-FG99`), `cmd=7`, pos `(-3597, 2500, -10)` |
| Player Spawn (`-Y` up) | `(-164, 1250, 59), yaw 0°` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[400, 402, 404, 406, 408, 410, 412]`).
2. Hidden part `WG-FG99` (`0x88`) and player spawn extracted from `FDAT_051.BIN` (Chunks 7, 9, 12); event `cmd=7` (`func_8008A0B0` in `fdat202.c:24648-24651`).
3. `func_80086F10` in `fdat201.c:20639-20647` filters `kind` when `count >= 0x1A` (`26`).

---

## See also

- Previous: [Mission 37: Destroy Space Catapult](AC1-Mission-37-Destroy-Space-Catapult)
- Next: [Mission 39: Capture Space Station](AC1-Mission-39-Capture-Space-Station)
- [Missions](AC1-Missions) — Full campaign mission table
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets) — Full unlockables list
- [Progression and Endings](AC1-Progression-and-Endings) — Rankings, routes, and endings
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
