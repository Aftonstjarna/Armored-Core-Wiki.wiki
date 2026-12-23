> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · AC Battle

# Mission 32: AC Battle

Retail mission briefing, payout details, and unlocks for *AC Battle*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Ravens' Nest |
| **Location** | Ravens' Nest AC Training Ground |
| **Availability Window** | 26–28 |
| **Route** | Any |
| **Payout** | 0 C advance / 42,000 C reward (42,000 C total) |
| **Alignment Shift** | Neutral |
| **Ranking Points** | `+680` on clear |
| **Enemy Forces** | Unknown |
| **Objective** | Win the battle |
| **Music Track** | Junk Mail |
| **Unlocks & Notes** | Replaces primary [AC Battle](AC1-Mission-30-AC-Battle) if [Guard Freight Train](AC1-Mission-15-Guard-Freight-Train) failed |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> Come participate in an AC battle that the Nest will be holding over the next few days. This invitational event pits ace pilots in AC-to-AC battles where the winner takes all.
>
> Naturally, there are benefits to entering. The winner of each battle will be presented with prize money in an amount equivalent to the pay for a normal mission.
>
> We will decide the opponents for the battles. You are free to choose any weapons or equipment. We are looking forward to you participating actively.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 0 C up front and 42,000 C upon completion (42,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+680` ranking points.<sup>[&#91;1&#93;](#references)</sup>
- **Availability condition:** Appears at campaign window 26–28 only if [Guard Freight Train](AC1-Mission-15-Guard-Freight-Train) failed without being cleared, replacing the [primary AC Battle](AC1-Mission-30-AC-Battle).<sup>[&#91;2&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x32` |
| Overlay / Data File | `FDAT_120.BIN` / `FDAT_121.BIN` |
| Availability (`lo` / `hi`) | `26` / `28` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `0` |
| Ranking `payTbl` | `680` |
| BGM (`unkC04`) | Junk Mail — `BGM00_02` (`unkC04=2`) |
| `MIS.T` Briefing Pages | `[800, 802, 804, 806, 808]` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[800, 802, 804, 806, 808]`).
2. `fdat201.c:20630-20638` (`flags[8] & 4 && !(flags[8] & 2)` selects `0x32` over `0x1B`).

---

## See also

- Previous: [Mission 31: Release Organisms](AC1-Mission-31-Release-Organisms)
- Next: [Mission 33: Kill "Struggle" Leader](AC1-Mission-33-Kill-Struggle-Leader)
- [Missions](AC1-Missions) — Full campaign mission table
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
