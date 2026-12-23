> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Destroy Plane Computer

# Mission 27: Destroy Plane Computer

Retail mission briefing, payout details, and unlocks for *Destroy Plane Computer*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Chrome |
| **Location** | Giant Crater "Big Hit" |
| **Availability Window** | 22–25 |
| **Route** | Any |
| **Payout** | 15,000 C advance / 25,000 C reward (40,000 C total) |
| **Alignment Shift** | Chrome +2 |
| **Ranking Points** | `+720` on clear |
| **Enemy Forces** | Unknown |
| **Objective** | Destroy nose and all MTs |
| **Music Track** | Dynamic / mission-scripted |
| **Unlocks & Notes** | Defeats ranked Raven: [Mizuho Kamui (Kamui mk. 17)](AC1-Progression-and-Endings#raven-rankings) |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> The other day, one of our special transports crashed while flying over the Naglarder area. Satellite images show the wreck near the center of a giant crater called "Big Hit".
>
> We are not worried about the cargo, but the problem is records of our transactions are stored in the transport's computer. They are encrypted but not absolutely safe.
>
> Unconfirmed reports put a Murakumo detachment in the area. You must completely destroy the nose section holding the recorder. Destroy all Murakumo on sight.
>
> If you let even one of them escape, your mission will fail. Be sure to shoot them all down. That is all.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 15,000 C up front and 25,000 C upon completion (40,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Alignment shift:** Clearing shifts alignment toward **Chrome** (`+2`); failing shifts it toward **Murakumo** (`-2`).<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+720` ranking points.<sup>[&#91;1&#93;](#references)</sup>
- **Ranked Raven — [Mizuho Kamui (Kamui mk. 17)](AC1-Progression-and-Endings#raven-rankings) (Rank #8):** Completing this encounter removes Mizuho Kamui from the active ranking table.<sup>[&#91;2&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x1A` |
| Overlay / Data File | `FDAT_052.BIN` / `FDAT_053.BIN` |
| Availability (`lo` / `hi`) | `22` / `25` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `-2` |
| Ranking `payTbl` | `720` |
| BGM (`unkC04`) | Dynamic / mission-scripted — `0xFF` (scripted or none) |
| `MIS.T` Briefing Pages | `[416, 418, 420, 422, 424, 426]` |
| Rival Defeat Source | `fdat201.c:20479` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[416, 418, 420, 422, 424, 426]`).
2. Defeat trigger clears ranked Raven `Mizuho Kamui` (`fdat201.c:20479`).

---

## See also

- Previous: [Mission 26: Prototype MT Test](AC1-Mission-26-Prototype-MT-Test)
- Next: [Mission 28: Guard Airplane](AC1-Mission-28-Guard-Airplane)
- [Missions](AC1-Missions) — Full campaign mission table
- [Progression and Endings](AC1-Progression-and-Endings) — Rankings, routes, and endings
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
