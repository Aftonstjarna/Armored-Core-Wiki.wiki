> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Destroy Unknown MTs

# Mission 03: Destroy Unknown MTs

Retail mission briefing, payout details, and unlocks for *Destroy Unknown MTs*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Isaac City Guard |
| **Location** | Isaac City Sewers |
| **Availability Window** | 2–4 |
| **Route** | Any |
| **Payout** | 0 C advance / 12,000 C reward (12,000 C total) |
| **Alignment Shift** | Neutral |
| **Ranking Points** | `+200` on clear |
| **Enemy Forces** | 8 MTs |
| **Objective** | Destroy all enemies |
| **Music Track** | Dynamic / mission-scripted |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> We just now discovered several unidentified MTs in the sewers. The MTs overwhelmed the Guards going to investigate and fled. I don't think they are ordinary citizens.
>
> Our reputation will be ruined if we let them go. We'll begin our search of the sewers at once, and drive them to you like cattle. You wait there and pound them.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 0 C up front and 12,000 C upon completion (12,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+200` ranking points.<sup>[&#91;1&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x20` |
| Overlay / Data File | `FDAT_064.BIN` / `FDAT_065.BIN` |
| Availability (`lo` / `hi`) | `2` / `4` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `0` |
| Ranking `payTbl` | `200` |
| BGM (`unkC04`) | Dynamic / mission-scripted — `0xFF` (scripted or none) |
| `MIS.T` Briefing Pages | `[512, 514, 516, 518]` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[512, 514, 516, 518]`).

---

## See also

- Previous: [Mission 02: Eliminate Strikers](AC1-Mission-02-Eliminate-Strikers)
- Next: [Mission 04: Reclaim Oil Facility](AC1-Mission-04-Reclaim-Oil-Facility)
- [Missions](AC1-Missions) — Full campaign mission table
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
