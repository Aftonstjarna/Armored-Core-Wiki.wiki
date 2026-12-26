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

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Objective Coordinates](#objective-coordinates) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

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

## Objective Coordinates

Descend into the deep subterranean chamber (`AREA[110..133]`, `cmd=9, b=0`) to wake the hidden facility forces, then return to the main entrance corridor (`AREA[297]`, `cmd=9, b=1`) to trigger the Boss Savage ambush required to finish the mission.<sup>[&#91;4&#93;](#references)</sup>

| Point | Coordinates (`-Y` up) | Trigger Box / Details |
|---|---|---|
| Player Spawn | `(0, 0, 10797)` | `yaw 180°` (main entrance) |
| Deep Chamber Trigger (`AREA[110..133]`) | `(-16250, 11874, -2500)` *(combined center)* | Combined box `(-21250, 9374, -6250)` to `(-11250, 14374, 1250)`; ~`20,997` units southwest of spawn, `11,874` units lower; arms the return ambush (`b=0`) |
| Return Ambush Point (`AREA[297]`) | `(0, 625, 5000)` *(center `(0, -125, 5000)`)* | Trigger box `(-625, -875, 3750)` to `(625, 625, 6250)`; `5,797` units south of spawn, `625` units lower; spawns Boss Savage once the deep chamber has been entered (`b=1`) |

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
| Player Spawn (`-Y` up) | `(0, 0, 10797), yaw 180°` |
| Objective Triggers | Deep chamber `AREA[110..133]` (`cmd=9`, `b=0`); Return ambush `AREA[297]` (`cmd=9`, `b=1` → `func_801C5D48`) |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[752, 754, 756, 758, 760, 762, 764]`).
2. Defeat trigger clears ranked Raven `Boss Savage` (`fdat201.c:20483`).
3. Failure movie `ACED5.STR` (`movie[7]`) triggers on `0x15`, `0x16`, `0x2F`, or `0x30` (`fdat201.c:27148-27150`).
4. Player spawn, deep chamber areas `AREA[110..133]`, and return trigger `AREA[297]` extracted from `FDAT_095.BIN` (Chunks 7, 12); handler `func_801C5D48` in `fdat094.c`.

---

## See also

- Previous: [Mission 44: Destroy "Justice"](AC1-Mission-44-Destroy-Justice)
- Next: [Mission 46: Destroy Floating Mines](AC1-Mission-46-Destroy-Floating-Mines)
- [Missions](AC1-Missions) — Full campaign mission table
- [Progression and Endings](AC1-Progression-and-Endings) — Rankings, routes, and endings
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
