> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Attack Urban Center

# Mission 13: Attack Urban Center

Retail mission briefing, payout details, and unlocks for *Attack Urban Center*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Chrome |
| **Location** | Gal City Office District |
| **Availability Window** | 11–14 |
| **Route** | Any |
| **Payout** | Based on results (`------` in mission list) |
| **Alignment Shift** | Neutral |
| **Ranking Points** | `+380` on clear |
| **Enemy Forces** | Unknown |
| **Objective** | 3 minutes of destruction |
| **Music Track** | Dynamic / mission-scripted |
| **Unlocks & Notes** | Defeats ranked Raven: [Losvaize (Valkyrie)](AC1-Progression-and-Endings#raven-rankings) |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> We want you to wreak havoc on Gal City. The job is simple. Just attack the urban area and fire at will at any attractive target.
>
> If one finds oneself in danger, one who does not have the power to resist must depend on someone else. If you have the power, come to us at Chrome.
>
> You have 3 minutes for tactical operations. Staying any longer is useless. If you stay too long, we don't know what sort of trouble will happen.
>
> Your pay will be determined based on the results. Simply put, the more you destroy the higher your pay. Good luck.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Variable payout:** The mission list displays `------` instead of a credit sum because payment scales with targets destroyed during the 3-minute window.<sup>[&#91;3&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+380` ranking points.<sup>[&#91;1&#93;](#references)</sup>
- **Ranked Raven — [Losvaize (Valkyrie)](AC1-Progression-and-Endings#raven-rankings) (Rank #2):** Completing this encounter removes Losvaize from the active ranking table.<sup>[&#91;2&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x1C` |
| Overlay / Data File | `FDAT_056.BIN` / `FDAT_057.BIN` |
| Availability (`lo` / `hi`) | `11` / `14` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `0` |
| Ranking `payTbl` | `380` |
| BGM (`unkC04`) | Dynamic / mission-scripted — `0xFF` (scripted or none) |
| `MIS.T` Briefing Pages | `[448, 450, 452, 454, 456, 458]` |
| Rival Defeat Source | `fdat056.c:853` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[448, 450, 452, 454, 456, 458]`).
2. Defeat trigger clears ranked Raven `Losvaize` (`fdat056.c:853`).
3. `func_80087EB8` in `fdat201.c:20890-20905` prints `"------"` for `0x1C`.

---

## See also

- Previous: [Mission 12: Terrorist Pursuit](AC1-Mission-12-Terrorist-Pursuit)
- Next: [Mission 14: Destroy Fuel Depot](AC1-Mission-14-Destroy-Fuel-Depot)
- [Missions](AC1-Missions) — Full campaign mission table
- [Progression and Endings](AC1-Progression-and-Endings) — Rankings, routes, and endings
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
