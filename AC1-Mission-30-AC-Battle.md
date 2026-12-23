> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · AC Battle

# Mission 30: AC Battle

Retail mission briefing, payout details, and unlocks for *AC Battle*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Ravens' Nest |
| **Location** | Ravens' Nest AC Training Ground |
| **Availability Window** | 26–28 |
| **Route** | Any |
| **Payout** | 0 C advance / 42,000 C reward (42,000 C total) |
| **Alignment Shift** | Neutral |
| **Ranking Points** | `+720` on clear |
| **Enemy Forces** | Unknown |
| **Objective** | Win the battle |
| **Music Track** | Dynamic / mission-scripted |
| **Unlocks & Notes** | Defeats ranked Raven: [Barutazaru (Fefnir)](AC1-Progression-and-Endings#raven-rankings) |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> Come participate in an AC battle that the Nest will be holding over the next few days. This invitational event pits ace pilots in AC-to-AC battles where the winner takes all.
>
> Naturally, there are benefits to entering. The winner of each battle will be presented with prize money in an amount equivalent to the pay for a normal mission.
>
> We will decide the opponents for the battles. You are free to choose any weapons or equipment. We look forward to your active participation.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 0 C up front and 42,000 C upon completion (42,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+720` ranking points.<sup>[&#91;1&#93;](#references)</sup>
- **Ranked Raven — [Barutazaru (Fefnir)](AC1-Progression-and-Endings#raven-rankings) (Rank #3):** Completing this encounter removes Barutazaru from the active ranking table.<sup>[&#91;2&#93;](#references)</sup>
- **Availability condition:** Appears at campaign window 26–28 unless [Guard Freight Train](AC1-Mission-15-Guard-Freight-Train) failed without being cleared, in which case the [alternate AC Battle](AC1-Mission-32-AC-Battle) appears instead.<sup>[&#91;3&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x1B` |
| Overlay / Data File | `FDAT_054.BIN` / `FDAT_055.BIN` |
| Availability (`lo` / `hi`) | `26` / `28` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `0` |
| Ranking `payTbl` | `720` |
| BGM (`unkC04`) | Dynamic / mission-scripted — `0xFF` (scripted or none) |
| `MIS.T` Briefing Pages | `[432, 434, 436, 438, 440]` |
| Rival Defeat Source | `fdat201.c:20481` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[432, 434, 436, 438, 440]`).
2. Defeat trigger clears ranked Raven `Barutazaru` (`fdat201.c:20481`).
3. `fdat201.c:20630-20638` (`flags[8] & 4 && !(flags[8] & 2)` selects `0x32` over `0x1B`).

---

## See also

- Previous: [Mission 29: Destroy Base Computer](AC1-Mission-29-Destroy-Base-Computer)
- Next: [Mission 31: Release Organisms](AC1-Mission-31-Release-Organisms)
- [Missions](AC1-Missions) — Full campaign mission table
- [Progression and Endings](AC1-Progression-and-Endings) — Rankings, routes, and endings
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
