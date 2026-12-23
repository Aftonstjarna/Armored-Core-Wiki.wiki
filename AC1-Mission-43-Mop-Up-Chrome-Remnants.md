> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Mop Up Chrome Remnants

# Mission 43: Mop Up Chrome Remnants

Retail mission briefing, payout details, and unlocks for *Mop Up Chrome Remnants*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Murakumo Millennium |
| **Location** | Avalon Valley Military Base |
| **Availability Window** | 34 |
| **Route** | Murakumo |
| **Payout** | 0 C advance / 50,000 C reward (50,000 C total) |
| **Alignment Shift** | Neutral |
| **Ranking Points** | `+1300` on clear |
| **Enemy Forces** | Unknown |
| **Objective** | Mop up any remaining units |
| **Music Track** | Dynamic / mission-scripted |
| **Unlocks & Notes** | Failure triggers ending cutscene |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> Special report for all Ravens! It has been decided to disband the Chrome group that planned a military coup d'etat using new robotic weapons.
>
> Murakumo Millennium will control and inspect the remaining assets of Chrome, so that they can be reused appropriately later.
>
> Now that the confrontation is over, there may be less and less for you Ravens to do. Hopefully this is a sign that mankind is moving towards a peaceful future.
>
> It's not over yet. We have a job for you. We need you to survey a Chrome military base. Some remnants of the group may still resist, but their strength is inconsequential.
>
> We want you to check out the situation in the interior of the base and mop up any resistance you find there. Your pay should be adequate.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 0 C up front and 50,000 C upon completion (50,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+1300` ranking points.<sup>[&#91;1&#93;](#references)</sup>
- **Route exclusivity:** Only appears on the **Murakumo** branch (campaign window 26 and later).<sup>[&#91;3&#93;](#references)</sup>
- **Failure ending:** Failing this mission triggers the late-game failure ending cutscene.<sup>[&#91;2&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x15` |
| Overlay / Data File | `FDAT_042.BIN` / `FDAT_043.BIN` |
| Availability (`lo` / `hi`) | `34` / `34` |
| Route `kind` | `1` |
| Alignment `rankTbl` | `0` |
| Ranking `payTbl` | `1300` |
| BGM (`unkC04`) | Dynamic / mission-scripted — `0xFF` (scripted or none) |
| `MIS.T` Briefing Pages | `[336, 338, 340, 342, 344, 346, 348]` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[336, 338, 340, 342, 344, 346, 348]`).
2. Failure movie `ACED5.STR` (`movie[7]`) triggers on `0x15`, `0x16`, `0x2F`, or `0x30` (`fdat201.c:27148-27150`).
3. `func_80086F10` in `fdat201.c:20639-20647` filters `kind` when `count >= 0x1A` (`26`).

---

## See also

- Previous: [Mission 42: Chrome Uprising](AC1-Mission-42-Chrome-Uprising)
- Next: [Mission 44: Destroy "Justice"](AC1-Mission-44-Destroy-Justice)
- [Missions](AC1-Missions) — Full campaign mission table
- [Progression and Endings](AC1-Progression-and-Endings) — Rankings, routes, and endings
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
