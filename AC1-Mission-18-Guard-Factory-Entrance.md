> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Guard Factory Entrance

# Mission 18: Guard Factory Entrance

Retail mission briefing, payout details, and unlocks for *Guard Factory Entrance*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Chrome |
| **Location** | Snowy Region, Whiteland Area |
| **Availability Window** | 16 |
| **Route** | Any |
| **Payout** | 0 C advance / 32,000 C reward (32,000 C total) |
| **Alignment Shift** | Chrome +3 |
| **Ranking Points** | `+500` on clear |
| **Enemy Forces** | Unknown |
| **Objective** | Guard the lock system |
| **Music Track** | Dynamic / mission-scripted |
| **Unlocks & Notes** | Hidden part: [B-T001](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11) |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> We have uncovered a plan to destroy our underground factory in the Whiteland area. We think that Murakumo is behind it.
>
> We are not sure of the specific details, but since the factory is underground, they can't do anything unless they get inside.
>
> So we want someone to guard the entrance of the factory. The gate cannot be opened from outside as long as the lock system is not destroyed.
>
> We will need several days to put up a full-scale security system. Of course we will pay you during that period whether or not there is an attack.
>
> Not a bad job, huh? Do it well.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 0 C up front and 32,000 C upon completion (32,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Alignment shift:** Clearing shifts alignment toward **Chrome** (`+3`); failing shifts it toward **Murakumo** (`-3`).<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+500` ranking points.<sup>[&#91;1&#93;](#references)</sup>
- **Hidden part — [B-T001](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11) (Booster):** Located in the northeast section of the snowy plain: turn northeast (at your 7–8 when spawned) and cross ~`18,300` units at roughly spawn elevation (`55` units higher). Inside a lone destructible snow-dusted dark gray metal crate (`1,000 HP`) with `B-T001` stenciled in dark lettering on its side, sitting on the open snowfield surrounded by snow ridges. Press Activate against the crate to collect the part through its wall, or destroy it to uncover the part sitting inside. Coordinates: `(14687, -625, 12772)`. The mission continues normally after pickup, and selling the part moves it into shop stock.<sup>[&#91;2&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x28` |
| Overlay / Data File | `FDAT_080.BIN` / `FDAT_081.BIN` |
| Availability (`lo` / `hi`) | `16` / `16` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `-3` |
| Ranking `payTbl` | `500` |
| BGM (`unkC04`) | Dynamic / mission-scripted — `0xFF` (scripted or none) |
| `MIS.T` Briefing Pages | `[640, 642, 644, 646, 648, 650, 652]` |
| Hidden Part Slot / Event | `0x59` (`B-T001`), `cmd=7`, pos `(14687, -625, 12772)` |
| Player Spawn (`-Y` up) | `(210, -570, 1586), yaw 180°` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[640, 642, 644, 646, 648, 650, 652]`).
2. Hidden part `B-T001` (`0x59`) and player spawn extracted from `FDAT_081.BIN` (Chunks 7, 9, 12); event `cmd=7` (`func_8008A0B0` in `fdat202.c:24648-24651`).

---

## See also

- Previous: [Mission 17: Secret Factory Recon](AC1-Mission-17-Secret-Factory-Recon)
- Next: [Mission 19: Stop Gang, "Dark Soul"](AC1-Mission-19-Stop-Gang-Dark-Soul)
- [Missions](AC1-Missions) — Full campaign mission table
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets) — Full unlockables list
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
