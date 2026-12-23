> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Exterminate Organisms

# Mission 36: Exterminate Organisms

Retail mission briefing, payout details, and unlocks for *Exterminate Organisms*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Chemical-Dyne |
| **Location** | Chemical-Dyne Lab No. 4 |
| **Availability Window** | 29–31 |
| **Route** | Any |
| **Payout** | 0 C advance / 40,000 C reward (40,000 C total) |
| **Alignment Shift** | Neutral |
| **Ranking Points** | `+650` on clear |
| **Enemy Forces** | Biological Weapons |
| **Objective** | Destroy all the queen organisms |
| **Music Track** | Dynamic / mission-scripted |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> Someone has entered our lab and destroyed a test vat. The lab is now overflowing with biological weapons. The worst problem is the queen organisms are able to reproduce.
>
> Upon leaving the test vat, the cell tissue becomes activated and begins reproducing in no time. If it has already begun reproducing, there may be an overwhelming number of them.
>
> If so, they are certain to try to break open the outside wall sooner or later and escape to the outside.
>
> We can deal with the small types later, so your target is only the four queen organisms. Be sure to bring down all of the beasts.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 0 C up front and 40,000 C upon completion (40,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+650` ranking points.<sup>[&#91;1&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x0F` |
| Overlay / Data File | `FDAT_030.BIN` / `FDAT_031.BIN` |
| Availability (`lo` / `hi`) | `29` / `31` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `0` |
| Ranking `payTbl` | `650` |
| BGM (`unkC04`) | Dynamic / mission-scripted — `0xFF` (scripted or none) |
| `MIS.T` Briefing Pages | `[240, 242, 244, 246, 248, 250]` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[240, 242, 244, 246, 248, 250]`).

---

## See also

- Previous: [Mission 35: Stop Gas Exposure](AC1-Mission-35-Stop-Gas-Exposure)
- Next: [Mission 37: Destroy Space Catapult](AC1-Mission-37-Destroy-Space-Catapult)
- [Missions](AC1-Missions) — Full campaign mission table
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
