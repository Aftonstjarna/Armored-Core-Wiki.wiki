> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Destroy Base Generator

# Mission 41: Destroy Base Generator

Retail mission briefing, payout details, and unlocks for *Destroy Base Generator*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Chrome |
| **Location** | Lunar Base Roa |
| **Availability Window** | 33 |
| **Route** | Chrome |
| **Payout** | 20,000 C advance / 28,000 C reward (48,000 C total) |
| **Alignment Shift** | Neutral |
| **Ranking Points** | `+1100` on clear |
| **Enemy Forces** | Unknown |
| **Objective** | Destroy base generator |
| **Music Track** | Dynamic / mission-scripted |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Objective Coordinates](#objective-coordinates) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> Head for lunar base "Roa". Roa has been unmanned and abandoned for a long time, but Murakumo has already dispatched forces intending to revive the base facilities.
>
> There are now no other usable lunar bases, so Roa is effectively the key to control of the entire Moon. But a full frontal attack would deal a severe blow to the base itself.
>
> So this is our request. We want you to infiltrate the base alone and destroy the generator. Our main force will then retake the base in the confusion.
>
> Do not bother unnecessarily with enemies, but remaining ACs will be troublesome in the future, so try to destroy them on sight. We will reward you for each additional kill.
>
> The Murakumo are scheming to use the moon as a base for a terrible plot. The full story is unclear, but desperate men will stop at nothing.
>
> This is a very dangerous job, but we have faith that you can do it. We are counting on you, Raven.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 20,000 C up front and 28,000 C upon completion (48,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+1100` ranking points.<sup>[&#91;1&#93;](#references)</sup>
- **Route exclusivity:** Only appears on the **Chrome** branch (campaign window 26 and later).<sup>[&#91;2&#93;](#references)</sup>

---

## Objective Coordinates

Destroy the 4 base generator cores (`AREA[252..255]` inside `AREA[251]`, `cmd=9, b=1`), which starts a `120`-second (`0xA50`-tick) escape countdown, then return to the base entrance (`AREA[0]`, `cmd=9, b=0` → stops the timer and clears the mission).<sup>[&#91;3&#93;](#references)</sup>

| Point | Coordinates (`-Y` up) | Trigger Box / Details |
|---|---|---|
| Player Spawn | `(-10, 0, -695)` | `yaw 180°` (base entrance) |
| Base Generator Room (`AREA[251]` / cores `AREA[252..255]`) | `(18749, 1250, 19061)` | Core box `(18124, 625, 18436)` to `(19374, 1250, 19686)`; ~`27,243` units northeast of spawn, `1,250` units lower; destroying cores starts `120 s` countdown (`b=1`) |
| Escape Entrance (`AREA[0]`) | `(0, 0, 0)` *(center `(0, -500, 0)`)* | Trigger box `(-1250, -1000, -1250)` to `(1250, 0, 1250)`; `695` units north of spawn; clears once countdown is active (`b=0`) |

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x14` |
| Overlay / Data File | `FDAT_040.BIN` / `FDAT_041.BIN` |
| Availability (`lo` / `hi`) | `33` / `33` |
| Route `kind` | `-2` |
| Alignment `rankTbl` | `0` |
| Ranking `payTbl` | `1100` |
| BGM (`unkC04`) | Dynamic / mission-scripted — `0xFF` (scripted or none) |
| `MIS.T` Briefing Pages | `[320, 322, 324, 326, 328, 330, 332, 334]` |
| Player Spawn (`-Y` up) | `(-10, 0, -695), yaw 180°` |
| Objective Triggers | Generator cores `AREA[252..255]` (`cmd=9`, `b=1`, starts `120 s` timer); Escape `AREA[0]` (`cmd=9`, `b=0` → `func_801C66F8` / `func_801C67F8` clear) |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[320, 322, 324, 326, 328, 330, 332, 334]`).
2. `func_80086F10` in `fdat201.c:20639-20647` filters `kind` when `count >= 0x1A` (`26`).
3. Player spawn, generator core areas `AREA[252..255]`, and escape zone `AREA[0]` extracted from `FDAT_041.BIN` (Chunks 7, 12); handlers `func_801C66F8` and `func_801C67F8` in `fdat040.c`.

---

## See also

- Previous: [Mission 40: Retake Air Cleaner](AC1-Mission-40-Retake-Air-Cleaner)
- Next: [Mission 42: Chrome Uprising](AC1-Mission-42-Chrome-Uprising)
- [Missions](AC1-Missions) — Full campaign mission table
- [Progression and Endings](AC1-Progression-and-Endings) — Rankings, routes, and endings
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
