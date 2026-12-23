> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Reclaim Oil Facility

# Mission 04: Reclaim Oil Facility

Retail mission briefing, payout details, and unlocks for *Reclaim Oil Facility*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Chrome |
| **Location** | Oil Extraction Facility "Tide" |
| **Availability Window** | 2–8 |
| **Route** | Any |
| **Payout** | 0 C advance / 18,000 C reward (18,000 C total) |
| **Alignment Shift** | Chrome +2 |
| **Ranking Points** | `+280` on clear |
| **Enemy Forces** | Flying Enemies |
| **Objective** | Eliminate the terrorist force |
| **Music Track** | A Pacifist |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> We want you to attack the terrorist group "Struggle" that is occupying the oil extraction facility "Tide".
>
> Although this facility is now completely abandoned, we were at the point of initiating a retrofit plan.
>
> Their purpose can be none other than to sabotage our company. We cannot let this delay construction, that would only play into their hands.
>
> The Tide facility may have some old tanks that still contain oil. They might explode if hit, so be very careful in your operations.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 0 C up front and 18,000 C upon completion (18,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Alignment shift:** Clearing shifts alignment toward **Chrome** (`+2`); failing shifts it toward **Murakumo** (`-2`).<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+280` ranking points.<sup>[&#91;1&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x25` |
| Overlay / Data File | `FDAT_074.BIN` / `FDAT_075.BIN` |
| Availability (`lo` / `hi`) | `2` / `8` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `-2` |
| Ranking `payTbl` | `280` |
| BGM (`unkC04`) | A Pacifist — `BGM00_06` (`unkC04=6`) |
| `MIS.T` Briefing Pages | `[592, 594, 596, 598, 600, 602]` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[592, 594, 596, 598, 600, 602]`).

---

## See also

- Previous: [Mission 03: Destroy Unknown MTs](AC1-Mission-03-Destroy-Unknown-MTs)
- Next: [Mission 05: Stop Security MTs](AC1-Mission-05-Stop-Security-MTs)
- [Missions](AC1-Missions) — Full campaign mission table
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
