> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Rescue Survey Team

# Mission 11: Rescue Survey Team

Retail mission briefing, payout details, and unlocks for *Rescue Survey Team*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Earth Environment |
| **Location** | Old Military Facility |
| **Availability Window** | 9–13 |
| **Route** | Any |
| **Payout** | 0 C advance / 25,000 C reward (25,000 C total) |
| **Alignment Shift** | Murakumo +1 |
| **Ranking Points** | `+250` on clear |
| **Enemy Forces** | Security MTs |
| **Objective** | Rescue the survey team |
| **Music Track** | High Fever |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> We want you to break into an old military facility remaining above- ground to the southwest of Isaac City.
>
> This facility has been completely abandoned, but we have reason to believe it had been used as a testing ground for prototype weapons prior to the Great Destruction.
>
> If any of the Companies get wind of this, a fight for this facility is inevitable. We immediately sent a survey team to find out the truth, but they ran into trouble.
>
> A gate within the facility suddenly closed and scrapped security MTs began operating. After barely making it back to the 1st floor, the team is stranded behind the locked gate.
>
> The security MTs have been repulsed for now, but we don't know how long this will last. We want you to rescue the team ASAP.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 0 C up front and 25,000 C upon completion (25,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Alignment shift:** Clearing shifts alignment toward **Murakumo** (`+1`); failing shifts it toward **Chrome** (`-1`).<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+250` ranking points.<sup>[&#91;1&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x03` |
| Overlay / Data File | `FDAT_006.BIN` / `FDAT_007.BIN` |
| Availability (`lo` / `hi`) | `9` / `13` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `+1` |
| Ranking `payTbl` | `250` |
| BGM (`unkC04`) | High Fever — `BGM00_05` (`unkC04=5`) |
| `MIS.T` Briefing Pages | `[48, 50, 52, 54, 56, 58, 60]` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[48, 50, 52, 54, 56, 58, 60]`).

---

## See also

- Previous: [Mission 10: Stop Terrorist Threat](AC1-Mission-10-Stop-Terrorist-Threat)
- Next: [Mission 12: Terrorist Pursuit](AC1-Mission-12-Terrorist-Pursuit)
- [Missions](AC1-Missions) — Full campaign mission table
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
