> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Worker Robot Removal

# Mission 09: Worker Robot Removal

Retail mission briefing, payout details, and unlocks for *Worker Robot Removal*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Murakumo Millennium |
| **Location** | Isaac City Power Plant No. 7 |
| **Availability Window** | 7–9 |
| **Route** | Any |
| **Payout** | 7,000 C advance / 10,000 C reward (17,000 C total) |
| **Alignment Shift** | Neutral |
| **Ranking Points** | `+240` on clear |
| **Enemy Forces** | 12 Worker Robots |
| **Objective** | Destroy all worker robots |
| **Music Track** | Dynamic / mission-scripted |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> A problem occurred in the No. 7 power plant of Isaac City. Due to security system trouble, the worker robots are out of control.
>
> Most of the robots have already been captured or destroyed, but some of them have entered the grounds of the power plant.
>
> Luckily, no major accident has occurred so far, but we cannot leave the situation as is. Because of the location, ordinary measures are useless.
>
> This is where we need your help. We want you to destroy all of the robots within the power plant, but do not damage the generators or you risk causing a major explosion.
>
> If you destroy a generator, we will deduct compensation for the damages from your pay. The worker robots have no attack capability at all, but you must move cautiously.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 7,000 C up front and 10,000 C upon completion (17,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+240` ranking points.<sup>[&#91;1&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x05` |
| Overlay / Data File | `FDAT_010.BIN` / `FDAT_011.BIN` |
| Availability (`lo` / `hi`) | `7` / `9` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `0` |
| Ranking `payTbl` | `240` |
| BGM (`unkC04`) | Dynamic / mission-scripted — `0xFF` (scripted or none) |
| `MIS.T` Briefing Pages | `[80, 82, 84, 86, 88, 90, 92]` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[80, 82, 84, 86, 88, 90, 92]`).

---

## See also

- Previous: [Mission 08: Remove Gun Emplacement](AC1-Mission-08-Remove-Gun-Emplacement)
- Next: [Mission 10: Stop Terrorist Threat](AC1-Mission-10-Stop-Terrorist-Threat)
- [Missions](AC1-Missions) — Full campaign mission table
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
