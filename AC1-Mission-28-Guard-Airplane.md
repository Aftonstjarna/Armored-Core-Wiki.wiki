> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Guard Airplane

# Mission 28: Guard Airplane

Retail mission briefing, payout details, and unlocks for *Guard Airplane*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Murakumo Millennium |
| **Location** | Kuwote Plateau Airport |
| **Availability Window** | 23–25 |
| **Route** | Any |
| **Payout** | 0 C advance / 34,000 C reward (34,000 C total) |
| **Alignment Shift** | Murakumo +1 |
| **Ranking Points** | `+560` on clear |
| **Enemy Forces** | Unknown |
| **Objective** | Airplane takes off safely |
| **Music Track** | Dynamic / mission-scripted |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> We want you to guard Dr. M. Okamura, an authority on genetic engineering. One of his experiments was grossly misunderstood and he has received many death threats in the past.
>
> A terrorist group has also threatened to attack him during his next visit to Isaac City.
>
> Dr. Okamura is now at our lab, but he will leave for Isaac City in a couple of days. He plans to travel by airplane. We want you to serve as a guard at the time of takeoff.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 0 C up front and 34,000 C upon completion (34,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Alignment shift:** Clearing shifts alignment toward **Murakumo** (`+1`); failing shifts it toward **Chrome** (`-1`).<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+560` ranking points.<sup>[&#91;1&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x0B` |
| Overlay / Data File | `FDAT_022.BIN` / `FDAT_023.BIN` |
| Availability (`lo` / `hi`) | `23` / `25` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `+1` |
| Ranking `payTbl` | `560` |
| BGM (`unkC04`) | Dynamic / mission-scripted — `0xFF` (scripted or none) |
| `MIS.T` Briefing Pages | `[176, 178, 180, 182, 184]` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[176, 178, 180, 182, 184]`).

---

## See also

- Previous: [Mission 27: Destroy Plane Computer](AC1-Mission-27-Destroy-Plane-Computer)
- Next: [Mission 29: Destroy Base Computer](AC1-Mission-29-Destroy-Base-Computer)
- [Missions](AC1-Missions) — Full campaign mission table
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
