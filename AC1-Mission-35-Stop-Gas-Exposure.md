> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Stop Gas Exposure

# Mission 35: Stop Gas Exposure

Retail mission briefing, payout details, and unlocks for *Stop Gas Exposure*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Ravens' Nest |
| **Location** | Old Chemical Weapons Factory |
| **Availability Window** | 28–31 |
| **Route** | Any |
| **Payout** | 20,000 C advance / 25,000 C reward (45,000 C total) |
| **Alignment Shift** | Neutral |
| **Ranking Points** | `+750` on clear |
| **Enemy Forces** | Unknown |
| **Objective** | Plant all detonation devices |
| **Music Track** | Dynamic / mission-scripted |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> This mission is extremely dangerous. A problem has occurred at one of the ruins from the Old Generation. Namely, a military facility.
>
> This facility was used to develop chemical weapons, and it seems that someone has secretly entered and tampered with the control panels. It is now full of some kind of gas.
>
> The gas corrodes metal, so naturally your AC will take damage. Unluckily, all of the equipment within the base is resistant to the gas, so the defense mechanisms are operating.
>
> Of the five control panels, only one appears to be working. Even so, just destroy all of them. We will provide the detonation devices. Just plant them on all five panels.
>
> When you are finished, get out of the base immediately. If you dawdle within the facility, your AC will suffer a dangerous level of damage. Be careful!

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 20,000 C up front and 25,000 C upon completion (45,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+750` ranking points.<sup>[&#91;1&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x0C` |
| Overlay / Data File | `FDAT_024.BIN` / `FDAT_025.BIN` |
| Availability (`lo` / `hi`) | `28` / `31` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `0` |
| Ranking `payTbl` | `750` |
| BGM (`unkC04`) | Dynamic / mission-scripted — `0xFF` (scripted or none) |
| `MIS.T` Briefing Pages | `[192, 194, 196, 198, 200, 202, 204]` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[192, 194, 196, 198, 200, 202, 204]`).

---

## See also

- Previous: [Mission 34: Remove Base Occupants](AC1-Mission-34-Remove-Base-Occupants)
- Next: [Mission 36: Exterminate Organisms](AC1-Mission-36-Exterminate-Organisms)
- [Missions](AC1-Missions) — Full campaign mission table
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
