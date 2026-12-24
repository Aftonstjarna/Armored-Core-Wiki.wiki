> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Eliminate Strikers

# Mission 02: Eliminate Strikers

Retail mission briefing, payout details, and unlocks for *Eliminate Strikers*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Chrome |
| **Location** | Doan Bridge, Avalon Valley |
| **Availability Window** | 1–3 |
| **Route** | Any |
| **Payout** | 0 C advance / 13,000 C reward (13,000 C total) |
| **Alignment Shift** | Chrome +1 |
| **Ranking Points** | `+250` on clear |
| **Enemy Forces** | Worker MTs, MTs |
| **Objective** | Eliminate bridge occupants |
| **Music Track** | Air |
| **Unlocks & Notes** | Hidden part: [WR-L24](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11) |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> Workers in the Avalon Valley development area, demonstrating for better working conditions, have taken over the "Doan Bridge".
>
> They have erected a barricade on the bridge and completely halted traffic. There is no sign of their giving in to the Guards. They persist in demanding to see the HQ.
>
> We told them that we have no time to deal with such trifling matters, but they don't seem to understand.
>
> Anyway, we can't leave this as is. In a drawn-out battle, collateral damage would become a problem, so forcibly eliminate them now.
>
> Several Worker MTs are on the bridge, but this should be no problem at all for you Ravens. Our armored division is also deployed. Should be an easy job, so go to it.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 0 C up front and 13,000 C upon completion (13,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Alignment shift:** Clearing shifts alignment toward **Chrome** (`+1`); failing shifts it toward **Murakumo** (`-1`).<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+250` ranking points.<sup>[&#91;1&#93;](#references)</sup>
- **Hidden part — [WR-L24](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11) (Back Large Rocket):** Located at the far south end of Doan Bridge: turn around and head south (at your 6 when spawned, ~`1,123` units back at deck level), past three road barricades and three parked armored trucks at the starting end of the bridge. Sits in the open on the bridge deck. Coordinates: `(-11, -1625, -14423)`. The mission continues normally after pickup, and selling the part moves it into shop stock.<sup>[&#91;2&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x22` |
| Overlay / Data File | `FDAT_068.BIN` / `FDAT_069.BIN` |
| Availability (`lo` / `hi`) | `1` / `3` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `-1` |
| Ranking `payTbl` | `250` |
| BGM (`unkC04`) | Air — `BGM01_06` (`unkC04=22`) |
| `MIS.T` Briefing Pages | `[544, 546, 548, 550, 552, 554, 556]` |
| Hidden Part Slot / Event | `0x6D` (`WR-L24`), `cmd=7`, pos `(-11, -1625, -14423)` |
| Player Spawn (`-Y` up) | `(0, -1630, -13300), yaw 0°` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[544, 546, 548, 550, 552, 554, 556]`).
2. Hidden part `WR-L24` (`0x6D`) and player spawn extracted from `FDAT_069.BIN` (Chunks 7, 9, 12); event `cmd=7` (`func_8008A0B0` in `fdat202.c:24648-24651`).

---

## See also

- Previous: [Mission 01: Eliminate Squatters](AC1-Mission-01-Eliminate-Squatters)
- Next: [Mission 03: Destroy Unknown MTs](AC1-Mission-03-Destroy-Unknown-MTs)
- [Missions](AC1-Missions) — Full campaign mission table
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets) — Full unlockables list
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
