> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Stop Security MT

# Mission 21: Stop Security MT

Retail mission briefing, payout details, and unlocks for *Stop Security MT*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Earth Environment |
| **Location** | Old Military Facility |
| **Availability Window** | 17–21 |
| **Route** | Any |
| **Payout** | 0 C advance / 38,000 C reward (38,000 C total) |
| **Alignment Shift** | Murakumo +1 |
| **Ranking Points** | `+490` on clear |
| **Enemy Forces** | Security MTs |
| **Objective** | Destroy the control panels |
| **Music Track** | Dynamic / mission-scripted |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> We have a mission for you regarding the old military facility where we previously sent a survey team.
>
> The survey of the first basement level is complete, but a passage thought to lead to the lower levels was found during the survey.
>
> However, just past it was an extremely powerful security MT that we could not defeat with our weapons.
>
> Oddly, it never comes out of the passage to attack us. It seems to be protecting something. Anyway, this facility still has many mysteries.
>
> According to a structural diagram of the place found on the first floor, there are several control panels for the Security MTs in the back. We want you to destroy them.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 0 C up front and 38,000 C upon completion (38,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Alignment shift:** Clearing shifts alignment toward **Murakumo** (`+1`); failing shifts it toward **Chrome** (`-1`).<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+490` ranking points.<sup>[&#91;1&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x2D` |
| Overlay / Data File | `FDAT_090.BIN` / `FDAT_091.BIN` |
| Availability (`lo` / `hi`) | `17` / `21` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `+1` |
| Ranking `payTbl` | `490` |
| BGM (`unkC04`) | Dynamic / mission-scripted — `0xFF` (scripted or none) |
| `MIS.T` Briefing Pages | `[720, 722, 724, 726, 728, 730, 732]` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[720, 722, 724, 726, 728, 730, 732]`).

---

## See also

- Previous: [Mission 20: Guard Wharf Warehouse](AC1-Mission-20-Guard-Wharf-Warehouse)
- Next: [Mission 22: Destroy Plus Escapee](AC1-Mission-22-Destroy-Plus-Escapee)
- [Missions](AC1-Missions) — Full campaign mission table
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
