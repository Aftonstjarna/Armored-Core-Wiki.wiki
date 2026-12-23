> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Destroy Base Computer

# Mission 29: Destroy Base Computer

Retail mission briefing, payout details, and unlocks for *Destroy Base Computer*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Chrome |
| **Location** | Old Military Facility |
| **Availability Window** | 23–25 |
| **Route** | Any |
| **Payout** | 13,000 C advance / 25,000 C reward (38,000 C total) |
| **Alignment Shift** | Chrome +2 |
| **Ranking Points** | `+680` on clear |
| **Enemy Forces** | Unknown |
| **Objective** | Destroy the main computer |
| **Music Track** | High Fever |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> We have a mission for you regarding the old military facility southwest of Isaac City. It is now occupied by the Earth Environment Reclamation Committee.
>
> The group purports to survey the above-ground environment, but this seems questionable.
>
> The reason given for their entering the facility is said to be the peaceful dismantling of residual military facilities, but they are taking too long for that.
>
> We are studying their background, but we must do something about this group quickly.
>
> According to surveys, this facility functioned as a military data bank before the Great Destruction. The main computer may still have records from that time.
>
> If their true target is this data, this is no trifling matter. Heaven forbid for that to be it. We want you to break into the facility and destroy the main computer.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 13,000 C up front and 25,000 C upon completion (38,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Alignment shift:** Clearing shifts alignment toward **Chrome** (`+2`); failing shifts it toward **Murakumo** (`-2`).<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+680` ranking points.<sup>[&#91;1&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x2E` |
| Overlay / Data File | `FDAT_092.BIN` / `FDAT_093.BIN` |
| Availability (`lo` / `hi`) | `23` / `25` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `-2` |
| Ranking `payTbl` | `680` |
| BGM (`unkC04`) | High Fever — `BGM00_05` (`unkC04=5`) |
| `MIS.T` Briefing Pages | `[736, 738, 740, 742, 744, 746, 748, 750]` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[736, 738, 740, 742, 744, 746, 748, 750]`).

---

## See also

- Previous: [Mission 28: Guard Airplane](AC1-Mission-28-Guard-Airplane)
- Next: [Mission 30: AC Battle](AC1-Mission-30-AC-Battle)
- [Missions](AC1-Missions) — Full campaign mission table
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
