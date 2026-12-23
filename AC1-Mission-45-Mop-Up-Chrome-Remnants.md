> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Mop Up Chrome Remnants

# Mission 45: Mop Up Chrome Remnants

Retail mission briefing, payout details, and unlocks for *Mop Up Chrome Remnants*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Ravens' Nest |
| **Location** | Old Chrome Military Facility |
| **Availability Window** | 35 |
| **Route** | Any |
| **Payout** | 0 C advance / 48,000 C reward (48,000 C total) |
| **Alignment Shift** | Neutral |
| **Ranking Points** | `+800` on clear |
| **Enemy Forces** | Unknown |
| **Objective** | Destroy all enemy forces |
| **Music Track** | Dynamic / mission-scripted |
| **Unlocks & Notes** | Defeats ranked Raven: [Boss Savage (Sledgehammer)](AC1-Progression-and-Endings#raven-rankings); Failure triggers ending cutscene |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> We have heard a rumor that a former Chrome military facility has recently been visited by an unknown group.
>
> The true situation is unclear but we have eye-witness reports of presumed weapons. Although supposedly already dismantled, the military superiority of Chrome was awesome in scope.
>
> It is not surprising that some may still be loyal to Chrome.
>
> But still they are only remnants of the group. They probably have no serious weapons. This job may not be satisfying for Ravens, but we want to eliminate apprehension quickly.
>
> Enter the base and attack them as you find them. That is all.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 0 C up front and 48,000 C upon completion (48,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+800` ranking points.<sup>[&#91;1&#93;](#references)</sup>
- **Ranked Raven — [Boss Savage (Sledgehammer)](AC1-Progression-and-Endings#raven-rankings) (Rank #13):** Completing this encounter removes Boss Savage from the active ranking table.<sup>[&#91;2&#93;](#references)</sup>
- **Failure ending:** Failing this mission triggers the late-game failure ending cutscene.<sup>[&#91;3&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x2F` |
| Overlay / Data File | `FDAT_094.BIN` / `FDAT_095.BIN` |
| Availability (`lo` / `hi`) | `35` / `35` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `0` |
| Ranking `payTbl` | `800` |
| BGM (`unkC04`) | Dynamic / mission-scripted — `0xFF` (scripted or none) |
| `MIS.T` Briefing Pages | `[752, 754, 756, 758, 760, 762, 764]` |
| Rival Defeat Source | `fdat201.c:20483` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[752, 754, 756, 758, 760, 762, 764]`).
2. Defeat trigger clears ranked Raven `Boss Savage` (`fdat201.c:20483`).
3. Failure movie `ACED5.STR` (`movie[7]`) triggers on `0x15`, `0x16`, `0x2F`, or `0x30` (`fdat201.c:27148-27150`).

---

## See also

- Previous: [Mission 44: Destroy "Justice"](AC1-Mission-44-Destroy-Justice)
- Next: [Mission 46: Destroy Floating Mines](AC1-Mission-46-Destroy-Floating-Mines)
- [Missions](AC1-Missions) — Full campaign mission table
- [Progression and Endings](AC1-Progression-and-Endings) — Rankings, routes, and endings
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
