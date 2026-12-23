> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Prototype MT Test

# Mission 16: Prototype MT Test

Retail mission briefing, payout details, and unlocks for *Prototype MT Test*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Chrome |
| **Location** | Chrome Weapons Lab |
| **Availability Window** | 13–15 |
| **Route** | Any |
| **Payout** | 0 C advance / 28,000 C reward (28,000 C total) |
| **Alignment Shift** | Chrome +1 |
| **Ranking Points** | `+300` on clear |
| **Enemy Forces** | "CHAOS 0.8" |
| **Objective** | Destroy "CHAOS 0.8" |
| **Music Track** | Mercury |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> Come participate in a combat test against a new weapon currently under development. Anyone is OK, as long as they can fight. We want combat data for the current prototype.
>
> Your opponent, "CHAOS" is a completely automated robot, and the location is inside our lab. No need to be timid. Give it all you've got.
>
> However, you get paid only if you win. No slacking off. This may not be much of a challenge to you Ravens, but you can make a fast buck. Think of it as an easy job.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 0 C up front and 28,000 C upon completion (28,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Alignment shift:** Clearing shifts alignment toward **Chrome** (`+1`); failing shifts it toward **Murakumo** (`-1`).<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+300` ranking points.<sup>[&#91;1&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x0A` |
| Overlay / Data File | `FDAT_020.BIN` / `FDAT_021.BIN` |
| Availability (`lo` / `hi`) | `13` / `15` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `-1` |
| Ranking `payTbl` | `300` |
| BGM (`unkC04`) | Mercury — `BGM01_03` (`unkC04=19`) |
| `MIS.T` Briefing Pages | `[160, 162, 164, 166, 168]` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[160, 162, 164, 166, 168]`).

---

## See also

- Previous: [Mission 15: Guard Freight Train](AC1-Mission-15-Guard-Freight-Train)
- Next: [Mission 17: Secret Factory Recon](AC1-Mission-17-Secret-Factory-Recon)
- [Missions](AC1-Missions) — Full campaign mission table
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
