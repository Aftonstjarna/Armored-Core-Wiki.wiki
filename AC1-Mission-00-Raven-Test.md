> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Raven Test

# Mission 00: Raven Test

Introductory certification mission launched when starting a new game in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Ravens' Nest |
| **Location** | Ravens' Nest Test Area |
| **Availability Window** | Introductory test (New Game) |
| **Route** | Any |
| **Payout** | None (no credits awarded or repair/ammo billed) |
| **Alignment Shift** | Neutral |
| **Ranking Points** | None |
| **Enemy Forces** | Test MTs |
| **Objective** | Survive for 3 minutes and destroy test targets |
| **Music Track** | Circulation |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

The Raven Test launches immediately when you select **New Game** without displaying a Nest mission briefing.<sup>[&#91;2&#93;](#references)</sup>

An unused leftover briefing remains stored in the retail mission archive and is included in [Technical Data](#technical-data) below.

---

## Mission Details and Unlocks

- **No credit payout:** Clearing the Raven Test awards `0 C` and bills no repair or ammo costs. It also does not count toward mission wins or sorties.<sup>[&#91;2&#93;](#references)</sup>
- **Pass / fail outcome:** Failing returns you to the title screen. Clearing admits you into the Nest with the starter AC.

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x00` |
| Overlay / Data File | `FDAT_000.BIN` / `FDAT_001.BIN` |
| Availability (`lo` / `hi`) | `-1` / `-1` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `0` |
| Ranking `payTbl` | `0` |
| BGM (`unkC04`) | Circulation — `BGM00_00` (`unkC04=0`) |
| `MIS.T` Briefing Pages | `[0, 2, 4, 6]` |

### Unused `MIS.T` Briefing Text (Leftover)

These strings remain in `GG/MS/MIS.T` under slot `0x00` (`Dummy00`, `deposit = 200000 C`) but are never shown or paid out during normal play:

- Page `1`: Requester: Ravens' Nest Advance: 0 C Upon success: 180000 C
- Page `3`: What we want you to do now is submit to the only test we give. We want you to pilot a mecha we have prepared here and go into battle.
- Page `5`: If you are still alive after 3 minutes, you are a Raven. Upon survival, you will be given payment sufficient for you to live as a Raven.
- Page `7`: ...The preparations are nearly complete. Now show us what you can do.

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[0, 2, 4, 6]`).
2. New Game launches `FDAT_000` with `D_8004860C = 0`, `D_80048608 = 0` (`fdat201.c:29629-29635`) and decrements sorties/wins on Nest entry (`fdat201.c:27113-27135`).

---

## See also

- Next: [Mission 01: Eliminate Squatters](AC1-Mission-01-Eliminate-Squatters)
- [Missions](AC1-Missions) — Full campaign mission table
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
