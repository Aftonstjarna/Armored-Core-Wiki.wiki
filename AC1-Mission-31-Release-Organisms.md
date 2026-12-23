> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Release Organisms

# Mission 31: Release Organisms

Retail mission briefing, payout details, and unlocks for *Release Organisms*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Murakumo Millennium |
| **Location** | Chemical-Dyne Lab No. 4 |
| **Availability Window** | 26–28 |
| **Route** | Murakumo |
| **Payout** | 0 C advance / 32,000 C reward (32,000 C total) |
| **Alignment Shift** | Neutral |
| **Ranking Points** | `+630` on clear |
| **Enemy Forces** | Unknown |
| **Objective** | Release biological weapons |
| **Music Track** | Dynamic / mission-scripted |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> We have uncovered the true nature of the mysterious organisms that appeared in Gal City. They are not organisms, but rather a type of biological weapon.
>
> They were developed by Chemical-Dyne Co., a biochemical manufacturer allied with Chrome. They were lax in telling the truth and taking responsibility for the incident.
>
> This is your mission. Break into Chemical-Dyne's research facility, search for biological weapons and release all of them upon discovery.
>
> The facility is certain to have a considerable number of test species. Releasing them all will certainly cause the facility to collapse. This will cause much damage to Chrome.
>
> This may seem like a dirty trick, but it is the most effective method to stop Chrome from running amuck. Naturally, do not bother the biological weapons.
>
> We will deduct 500 C from your pay for each one killed. Detailed instructions will be given to you by radio after you have entered the facility.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 0 C up front and 32,000 C upon completion (32,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+630` ranking points.<sup>[&#91;1&#93;](#references)</sup>
- **Route exclusivity:** Only appears on the **Murakumo** branch (campaign window 26 and later).<sup>[&#91;2&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x2A` |
| Overlay / Data File | `FDAT_084.BIN` / `FDAT_085.BIN` |
| Availability (`lo` / `hi`) | `26` / `28` |
| Route `kind` | `1` |
| Alignment `rankTbl` | `0` |
| Ranking `payTbl` | `630` |
| BGM (`unkC04`) | Dynamic / mission-scripted — `0xFF` (scripted or none) |
| `MIS.T` Briefing Pages | `[672, 674, 676, 678, 680, 682, 684, 686]` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[672, 674, 676, 678, 680, 682, 684, 686]`).
2. `func_80086F10` in `fdat201.c:20639-20647` filters `kind` when `count >= 0x1A` (`26`).

---

## See also

- Previous: [Mission 30: AC Battle](AC1-Mission-30-AC-Battle)
- Next: [Mission 32: AC Battle](AC1-Mission-32-AC-Battle)
- [Missions](AC1-Missions) — Full campaign mission table
- [Progression and Endings](AC1-Progression-and-Endings) — Rankings, routes, and endings
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
