> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Eliminate Squatters

# Mission 07: Eliminate Squatters

Retail mission briefing, payout details, and unlocks for *Eliminate Squatters*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Zam City Guard |
| **Location** | Old Factory, East Zam City |
| **Availability Window** | 6–9 |
| **Route** | Any |
| **Payout** | 0 C advance / 19,000 C reward (19,000 C total) |
| **Alignment Shift** | Neutral |
| **Ranking Points** | `+320` on clear |
| **Enemy Forces** | Worker MTs, MTs |
| **Objective** | Eliminate illegal squatters |
| **Music Track** | Dynamic / mission-scripted |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> Remnants of the squatters who occupied the abandoned factory on the east side of the City have reappeared.
>
> They have brought together 12 MTs from somewhere, and have again amassed inside the factory.
>
> Clamoring for us to bring out the guys who hurt them before, they are on a rampage. Our Guard weaponry is useless. Any Raven will do, just do something.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 0 C up front and 19,000 C upon completion (19,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+320` ranking points.<sup>[&#91;1&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x1F` |
| Overlay / Data File | `FDAT_062.BIN` / `FDAT_063.BIN` |
| Availability (`lo` / `hi`) | `6` / `9` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `0` |
| Ranking `payTbl` | `320` |
| BGM (`unkC04`) | Dynamic / mission-scripted — `0xFF` (scripted or none) |
| `MIS.T` Briefing Pages | `[496, 498, 500, 502, 504]` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[496, 498, 500, 502, 504]`).

---

## See also

- Previous: [Mission 06: Rescue Transport Truck](AC1-Mission-06-Rescue-Transport-Truck)
- Next: [Mission 08: Remove Gun Emplacement](AC1-Mission-08-Remove-Gun-Emplacement)
- [Missions](AC1-Missions) — Full campaign mission table
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
