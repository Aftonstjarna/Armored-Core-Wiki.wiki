> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Stop Security MTs

# Mission 05: Stop Security MTs

Retail mission briefing, payout details, and unlocks for *Stop Security MTs*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Fortgarden Guard |
| **Location** | Fortgarden's Business District |
| **Availability Window** | 3–6 |
| **Route** | Any |
| **Payout** | 0 C advance / 17,000 C reward (17,000 C total) |
| **Alignment Shift** | Neutral |
| **Ranking Points** | `+330` on clear |
| **Enemy Forces** | 12 Security MTs |
| **Objective** | Destroy all security MTs |
| **Music Track** | Dotted Line |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> The city security system that we monitor has been destroyed and security MTs from various areas are running amuck. The true perpetrator is as yet unknown.
>
> All of the Guards are trying to control the situation, but the scope of damage is too wide, so we cannot completely handle it.
>
> We are asking the Ravens for help. Destroy all of the security MTs in the business district of the city. We have already evacuated the citizens. No need for restraint.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 0 C up front and 17,000 C upon completion (17,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+330` ranking points.<sup>[&#91;1&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x23` |
| Overlay / Data File | `FDAT_070.BIN` / `FDAT_071.BIN` |
| Availability (`lo` / `hi`) | `3` / `6` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `0` |
| Ranking `payTbl` | `330` |
| BGM (`unkC04`) | Dotted Line — `BGM00_01` (`unkC04=1`) |
| `MIS.T` Briefing Pages | `[560, 562, 564, 566, 568]` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[560, 562, 564, 566, 568]`).

---

## See also

- Previous: [Mission 04: Reclaim Oil Facility](AC1-Mission-04-Reclaim-Oil-Facility)
- Next: [Mission 06: Rescue Transport Truck](AC1-Mission-06-Rescue-Transport-Truck)
- [Missions](AC1-Missions) — Full campaign mission table
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
