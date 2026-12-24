> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Guard Wharf Warehouse

# Mission 20: Guard Wharf Warehouse

Retail mission briefing, payout details, and unlocks for *Guard Wharf Warehouse*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Murakumo Millennium |
| **Location** | Warehouse No. 5 |
| **Availability Window** | 17–21 |
| **Route** | Any |
| **Payout** | 0 C advance / 32,000 C reward (32,000 C total) |
| **Alignment Shift** | Murakumo +2 |
| **Ranking Points** | `+430` on clear |
| **Enemy Forces** | Unknown |
| **Objective** | Protect the radar |
| **Music Track** | Dynamic / mission-scripted |
| **Unlocks & Notes** | Hidden part: [RZT-333](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11) *(pickup fails mission)* |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> We want you to guard a new type of radar for ACs that we have developed.
>
> A prototype model is now stored in a warehouse at the wharf, but for some reason the security system does not function at all.
>
> There is a good chance that someone intentionally sabotaged the system. It is probably the work of Chrome agents.
>
> You must protect the radar for your mission to succeed. We do not know the enemy's target, but you must not let them steal or destroy the radar.
>
> Do not let anyone near the warehouse until the system is restored. We are counting on you, Raven.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 0 C up front and 32,000 C upon completion (32,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Alignment shift:** Clearing shifts alignment toward **Murakumo** (`+2`); failing shifts it toward **Chrome** (`-2`).<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+430` ranking points.<sup>[&#91;1&#93;](#references)</sup>
- **Hidden part — [RZT-333](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11) (Back Radar):** Located in Warehouse No. 5 in the southeast section of the wharf, directly north of your spawn: turn around and head north (at your 6 when spawned, ~`1,765` units back), destroy the dark rusted metal blast door (`2,000 HP`) sealing the south-facing warehouse entrance, and step inside. Sits in the open on a low stepped dark-gray pedestal with riveted brown side panels (`63` units above floor level). Coordinates: `(-1933, -63, 2650)`. Collecting this radar grants the part and **immediately ends the mission as a failure**. Once owned or present in shop stock, this mission leaves the normal campaign rotation.<sup>[&#91;2&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x11` |
| Overlay / Data File | `FDAT_034.BIN` / `FDAT_035.BIN` |
| Availability (`lo` / `hi`) | `17` / `21` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `+2` |
| Ranking `payTbl` | `430` |
| BGM (`unkC04`) | Dynamic / mission-scripted — `0xFF` (scripted or none) |
| `MIS.T` Briefing Pages | `[272, 274, 276, 278, 280, 282, 284]` |
| Hidden Part Slot / Event | `0x7A` (`RZT-333`), `cmd=6`, pos `(-1933, -63, 2650)` |
| Player Spawn (`-Y` up) | `(-1924, 0, 885), yaw 180°` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[272, 274, 276, 278, 280, 282, 284]`).
2. Hidden part `RZT-333` (`0x7A`) and player spawn extracted from `FDAT_035.BIN` (Chunks 7, 9, 12); event `cmd=6` (`fdat202.c:24641-24647`), mission hidden once owned or stocked (`fdat201.c:20629`).

---

## See also

- Previous: [Mission 19: Stop Gang, "Dark Soul"](AC1-Mission-19-Stop-Gang-Dark-Soul)
- Next: [Mission 21: Stop Security MT](AC1-Mission-21-Stop-Security-MT)
- [Missions](AC1-Missions) — Full campaign mission table
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets) — Full unlockables list
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
