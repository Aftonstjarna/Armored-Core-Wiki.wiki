> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Destroy "Justice"

# Mission 44: Destroy "Justice"

Retail mission briefing, payout details, and unlocks for *Destroy "Justice"*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Chrome |
| **Location** | Giant Gun "Justice" |
| **Availability Window** | 34 |
| **Route** | Chrome |
| **Payout** | 0 C advance / 50,000 C reward (50,000 C total) |
| **Alignment Shift** | Neutral |
| **Ranking Points** | `+1300` on clear |
| **Enemy Forces** | Unknown |
| **Objective** | Destroy the firing system |
| **Music Track** | Dynamic / mission-scripted |
| **Unlocks & Notes** | Failure triggers ending cutscene |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> Terrible news just came in. Murakumo has gotten hold of the most horrible fruit of mankind's madness still in space. The giant gun "Justice" is now under the control of Murakumo.
>
> The weapon which drove all of humanity underground at the time of the Great Destruction, is certain to seal the fate of the world if it is fired at our planet now.
>
> This is no longer just between us and Murakumo. The weapon's only weakness is the enormous amount of time and energy it takes to charge up. We may still be in time.
>
> The only way to stop it is to destroy the firing system itself.
>
> Your best bet is to destroy the peripheral energy chargers to delay firing, and then blast through the multiple force fields to get close enough to destroy the firing system.
>
> The best space shuttle we have is ready and waiting. Go into space ASAP. We are counting on you.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 0 C up front and 50,000 C upon completion (50,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+1300` ranking points.<sup>[&#91;1&#93;](#references)</sup>
- **Route exclusivity:** Only appears on the **Chrome** branch (campaign window 26 and later).<sup>[&#91;3&#93;](#references)</sup>
- **Failure ending:** Failing this mission triggers the late-game failure ending cutscene.<sup>[&#91;2&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x16` |
| Overlay / Data File | `FDAT_044.BIN` / `FDAT_045.BIN` |
| Availability (`lo` / `hi`) | `34` / `34` |
| Route `kind` | `-2` |
| Alignment `rankTbl` | `0` |
| Ranking `payTbl` | `1300` |
| BGM (`unkC04`) | Dynamic / mission-scripted — `0xFF` (scripted or none) |
| `MIS.T` Briefing Pages | `[352, 354, 356, 358, 360, 362, 364, 366]` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[352, 354, 356, 358, 360, 362, 364, 366]`).
2. Failure movie `ACED5.STR` (`movie[7]`) triggers on `0x15`, `0x16`, `0x2F`, or `0x30` (`fdat201.c:27148-27150`).
3. `func_80086F10` in `fdat201.c:20639-20647` filters `kind` when `count >= 0x1A` (`26`).

---

## See also

- Previous: [Mission 43: Mop Up Chrome Remnants](AC1-Mission-43-Mop-Up-Chrome-Remnants)
- Next: [Mission 45: Mop Up Chrome Remnants](AC1-Mission-45-Mop-Up-Chrome-Remnants)
- [Missions](AC1-Missions) — Full campaign mission table
- [Progression and Endings](AC1-Progression-and-Endings) — Rankings, routes, and endings
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
