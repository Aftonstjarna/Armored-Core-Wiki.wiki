> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Eliminate Squatters

# Mission 01: Eliminate Squatters

Retail mission briefing, payout details, and unlocks for *Eliminate Squatters*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Zam City Guard |
| **Location** | Old Factory, East Zam City |
| **Availability Window** | 1–3 |
| **Route** | Any |
| **Payout** | 0 C advance / 14,000 C reward (14,000 C total) |
| **Alignment Shift** | Neutral |
| **Ranking Points** | `+230` on clear |
| **Enemy Forces** | Worker MTs, MTs |
| **Objective** | Eliminate illegal squatters |
| **Music Track** | Circulation |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> You are to eliminate a group of illegal squatters at an abandoned factory on the east side of the City. They profess to be radicals opposed to area redevelopment.
>
> However, the planners have already reached an agreement with the citizens in question, so these are merely outlaws who want an excuse to run amuck.
>
> But they are still citizens, so from the standpoint of the Guard, we cannot use force. If they are left as is, there is a risk of affecting the progress of the plan.
>
> There is no need for restraint. We want you to firmly teach them the rules of society.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 0 C up front and 14,000 C upon completion (14,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+230` ranking points.<sup>[&#91;1&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x1E` |
| Overlay / Data File | `FDAT_060.BIN` / `FDAT_061.BIN` |
| Availability (`lo` / `hi`) | `1` / `3` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `0` |
| Ranking `payTbl` | `230` |
| BGM (`unkC04`) | Circulation — `BGM01_05` (`unkC04=21`) |
| `MIS.T` Briefing Pages | `[480, 482, 484, 486, 488, 490]` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[480, 482, 484, 486, 488, 490]`).

---

## See also

- Previous: [Mission 00: Raven Test](AC1-Mission-00-Raven-Test)
- Next: [Mission 02: Eliminate Strikers](AC1-Mission-02-Eliminate-Strikers)
- [Missions](AC1-Missions) — Full campaign mission table
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
