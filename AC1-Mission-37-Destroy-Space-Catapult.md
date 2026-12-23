> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Destroy Space Catapult

# Mission 37: Destroy Space Catapult

Retail mission briefing, payout details, and unlocks for *Destroy Space Catapult*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Chrome |
| **Location** | Space Station Kaede |
| **Availability Window** | 29–31 |
| **Route** | Chrome |
| **Payout** | 0 C advance / 35,000 C reward (35,000 C total) |
| **Alignment Shift** | Neutral |
| **Ranking Points** | `+520` on clear |
| **Enemy Forces** | Unknown |
| **Objective** | Destroy the catapult facility |
| **Music Track** | Dynamic / mission-scripted |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> We want you to break into the Space Station "Kaede" owned by Murakumo. Your goal is to destroy their new catapult.
>
> This space station has been unmanned since the Great Destruction and was left in orbit, but Murakumo has made secret modifications, turning it into a space base.
>
> We discovered that Murakumo has sent large amounts of materiel to the space station and the catapult appears to be used to send the materiel elsewhere.
>
> We still don't know what they are up to. But still, it is in space. It may be too late if we wait until the full story is known.
>
> Your space shuttle is ready. Go to the space station ASAP. We are counting on you.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 0 C up front and 35,000 C upon completion (35,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+520` ranking points.<sup>[&#91;1&#93;](#references)</sup>
- **Route exclusivity:** Only appears on the **Chrome** branch (campaign window 26 and later).<sup>[&#91;2&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x13` |
| Overlay / Data File | `FDAT_038.BIN` / `FDAT_039.BIN` |
| Availability (`lo` / `hi`) | `29` / `31` |
| Route `kind` | `-1` |
| Alignment `rankTbl` | `0` |
| Ranking `payTbl` | `520` |
| BGM (`unkC04`) | Dynamic / mission-scripted — `0xFF` (scripted or none) |
| `MIS.T` Briefing Pages | `[304, 306, 308, 310, 312, 314, 316]` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[304, 306, 308, 310, 312, 314, 316]`).
2. `func_80086F10` in `fdat201.c:20639-20647` filters `kind` when `count >= 0x1A` (`26`).

---

## See also

- Previous: [Mission 36: Exterminate Organisms](AC1-Mission-36-Exterminate-Organisms)
- Next: [Mission 38: Destroy Intruders](AC1-Mission-38-Destroy-Intruders)
- [Missions](AC1-Missions) — Full campaign mission table
- [Progression and Endings](AC1-Progression-and-Endings) — Rankings, routes, and endings
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
