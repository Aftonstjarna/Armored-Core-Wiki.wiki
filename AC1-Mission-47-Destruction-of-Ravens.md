> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Destruction of Ravens

# Mission 47: Destruction of Ravens

Final mission continuation in *Armored Core* (1997), launched directly after [Mission 46: Destroy Floating Mines](AC1-Mission-46-Destroy-Floating-Mines).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | — |
| **Location** | Ravens' Nest HQ |
| **Availability Window** | Final continuation after [Destroy Floating Mines](AC1-Mission-46-Destroy-Floating-Mines) |
| **Route** | Any |
| **Payout** | None |
| **Alignment Shift** | Neutral |
| **Ranking Points** | `+1300` on clear |
| **Enemy Forces** | Hustler One (Nine-Ball) and Ravens' Nest security |
| **Objective** | Reach the core and defeat Hustler One |
| **Music Track** | Dynamic / mission-scripted |
| **Unlocks & Notes** | Defeats ranked Raven: [Hustler One (Nine-Ball)](AC1-Progression-and-Endings#raven-rankings) |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

*Destruction of Ravens* has no Nest briefing screen. It launches immediately as the final continuation after [Mission 46: Destroy Floating Mines](AC1-Mission-46-Destroy-Floating-Mines).<sup>[&#91;3&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Final sequence:** Shares completion and failure flags with [Mission 46: Destroy Floating Mines](AC1-Mission-46-Destroy-Floating-Mines).<sup>[&#91;3&#93;](#references)</sup>
- **Ranked Raven — [Hustler One (Nine-Ball)](AC1-Progression-and-Endings#raven-rankings) (Rank #1):** Completing this encounter removes Hustler One from the active ranking table.<sup>[&#91;2&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x31` |
| Overlay / Data File | `FDAT_098.BIN` / `FDAT_099.BIN` |
| Availability (`lo` / `hi`) | `-1` / `-1` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `0` |
| Ranking `payTbl` | `1300` |
| BGM (`unkC04`) | Dynamic / mission-scripted — `0xFF` (scripted or none) |
| `MIS.T` Briefing Pages | `[784, 786]` |
| Rival Defeat Source | `fdat098.c:964` |

### Unused `MIS.T` Text Entries

Pages `785` and `787` in `GG/MS/MIS.T` contain Shift-JIS placeholder strings that are never displayed in-game.

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[784, 786]`).
2. Defeat trigger clears ranked Raven `Hustler One` (`fdat098.c:964`).
3. `fdat201.c:20449-20451` and `20490-20492` update `flags[0x30]` and `flags[0x31]` together.

---

## See also

- Previous: [Mission 46: Destroy Floating Mines](AC1-Mission-46-Destroy-Floating-Mines)
- [Missions](AC1-Missions) — Full campaign mission table
- [Progression and Endings](AC1-Progression-and-Endings) — Rankings, routes, and endings
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
