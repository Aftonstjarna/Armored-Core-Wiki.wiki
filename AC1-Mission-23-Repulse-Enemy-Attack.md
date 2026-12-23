> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Repulse Enemy Attack

# Mission 23: Repulse Enemy Attack

Retail mission briefing, payout details, and unlocks for *Repulse Enemy Attack*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Murakumo Millennium |
| **Location** | Murakumo Transport Blimp |
| **Availability Window** | 19–22 |
| **Route** | Any |
| **Payout** | 0 C advance / 32,000 C reward (32,000 C total) |
| **Alignment Shift** | Murakumo +2 |
| **Ranking Points** | `+540` on clear |
| **Enemy Forces** | Unknown |
| **Objective** | Destroy all enemy forces |
| **Music Track** | Dynamic / mission-scripted |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> Recently, our transport blimps have been attacked one after another. We don't know what they want, but the blimp is always shot down so the target is probably not the payload.
>
> Perhaps they are simply intending to interrupt our operations at someone's instigation. We could provide full-scale escorts, but this risks marring our reputation.
>
> These incidents have not gotten out to the public, so we want you to ride secretly in the blimp and repulse the attacking group.
>
> Note that we expect the battle to be fought on the blimp, so be careful not to fall.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 0 C up front and 32,000 C upon completion (32,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Alignment shift:** Clearing shifts alignment toward **Murakumo** (`+2`); failing shifts it toward **Chrome** (`-2`).<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+540` ranking points.<sup>[&#91;1&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x0E` |
| Overlay / Data File | `FDAT_028.BIN` / `FDAT_029.BIN` |
| Availability (`lo` / `hi`) | `19` / `22` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `+2` |
| Ranking `payTbl` | `540` |
| BGM (`unkC04`) | Dynamic / mission-scripted — `0xFF` (scripted or none) |
| `MIS.T` Briefing Pages | `[224, 226, 228, 230, 232, 234]` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[224, 226, 228, 230, 232, 234]`).

---

## See also

- Previous: [Mission 22: Destroy Plus Escapee](AC1-Mission-22-Destroy-Plus-Escapee)
- Next: [Mission 24: Exterminate Organisms](AC1-Mission-24-Exterminate-Organisms)
- [Missions](AC1-Missions) — Full campaign mission table
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
