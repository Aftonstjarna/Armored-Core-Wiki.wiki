> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Terrorist Pursuit

# Mission 12: Terrorist Pursuit

Retail mission briefing, payout details, and unlocks for *Terrorist Pursuit*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Isaac City Guard |
| **Location** | Isaac City Parking Garage |
| **Availability Window** | 10–11 |
| **Route** | Any |
| **Payout** | 0 C advance / 23,000 C reward (23,000 C total) |
| **Alignment Shift** | Chrome +1 |
| **Ranking Points** | `+320` on clear |
| **Enemy Forces** | 1 MT |
| **Objective** | Destroy the enemy MT |
| **Music Track** | Air |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> Just now, several MTs, thought to be terrorists, appeared in an urban district. Indiscriminately, they attacked the surrounding buildings and fled.
>
> Guards rushing to the scene cornered one terrorist in a nearby parking garage, but the garage has only one large entrance, so it is not easy to get to him.
>
> The rest of the gang is still fleeing and we cannot spare any more men. Go to the scene ASAP and cooperate in destroying the terrorist.
>
> Several civilian vehicles remain in the garage. Damages to the vehicles will be deducted from your pay. Sorry, but we've got budget problems too. Good luck.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 0 C up front and 23,000 C upon completion (23,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Alignment shift:** Clearing shifts alignment toward **Chrome** (`+1`); failing shifts it toward **Murakumo** (`-1`).<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+320` ranking points.<sup>[&#91;1&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x04` |
| Overlay / Data File | `FDAT_008.BIN` / `FDAT_009.BIN` |
| Availability (`lo` / `hi`) | `10` / `11` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `-1` |
| Ranking `payTbl` | `320` |
| BGM (`unkC04`) | Air — `BGM01_06` (`unkC04=22`) |
| `MIS.T` Briefing Pages | `[64, 66, 68, 70, 72, 74]` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[64, 66, 68, 70, 72, 74]`).

---

## See also

- Previous: [Mission 11: Rescue Survey Team](AC1-Mission-11-Rescue-Survey-Team)
- Next: [Mission 13: Attack Urban Center](AC1-Mission-13-Attack-Urban-Center)
- [Missions](AC1-Missions) — Full campaign mission table
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
