> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Remove Base Occupants

# Mission 34: Remove Base Occupants

Retail mission briefing, payout details, and unlocks for *Remove Base Occupants*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Boss Savage |
| **Location** | Undersea Base Off Agrea Island |
| **Availability Window** | 27–29 |
| **Route** | Any |
| **Payout** | 35,000 C advance / 0 C reward (35,000 C total) |
| **Alignment Shift** | Neutral |
| **Ranking Points** | `+600` on clear |
| **Enemy Forces** | Auto Guard MTs |
| **Objective** | Destroy all enemy forces |
| **Music Track** | High Fever |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Objective Coordinates](#objective-coordinates) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> Wadja say youse helps me out wid a li'l job I'd taken. I tink I'm over my head on dis one.
>
> Ya see, it's at the bottom a' da sea. Yeah, an abandoned undersea base northeast a' Agrea. I wuz supposed ta get rid a' all a' the guys who'd moved in.
>
> Dey sez it wuz an easy job, so I takes it, but deez guys are weird. Ya take 'em down but dey keep comin' back. Nuttin' to do but get outa dere, but I can't just leave it.
>
> Pay ya 35000 C for da job. Can't tell ya who I'm really workin' for. Look, I'm givin' ya all I should a' been paid. All in advance.
>
> Dis time its not just fer da money. I gots me a reputation to keep. Anyone who can fight 'll do. I'll be waitin'.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 35,000 C up front and 0 C upon completion (35,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+600` ranking points.<sup>[&#91;1&#93;](#references)</sup>

---

## Objective Coordinates

Base enemies respawn indefinitely; entering the flooded inner corridor (`AREA[77, 101, 102]`) locks the doors behind you (`AREA[154, 155]`), and reaching the escape exit (`AREA[168]`, `cmd=5`) clears the mission.<sup>[&#91;2&#93;](#references)</sup>

| Point | Coordinates (`-Y` up) | Trigger Box / Details |
|---|---|---|
| Player Spawn | `(-11000, 1500, -26366)` | `yaw 270°` |
| Escape Exit (`AREA[168]`) | `(-21875, 750, -5000)` *(center `(-22188, 687, -5013)`)* | Trigger box `(-24375, -500, -6900)` to `(-20000, 1875, -3125)`; ~`23,974` units north-northwest horizontally, `750` units higher than spawn |

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x12` |
| Overlay / Data File | `FDAT_036.BIN` / `FDAT_037.BIN` |
| Availability (`lo` / `hi`) | `27` / `29` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `0` |
| Ranking `payTbl` | `600` |
| BGM (`unkC04`) | High Fever — `BGM00_05` (`unkC04=5`) |
| `MIS.T` Briefing Pages | `[288, 290, 292, 294, 296, 298, 300]` |
| Player Spawn (`-Y` up) | `(-11000, 1500, -26366), yaw 270°` |
| Objective Trigger | `AREA[168]`, `cmd=5` (`a=141`), box `(-24375, -500, -6900)..(-20000, 1875, -3125)` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[288, 290, 292, 294, 296, 298, 300]`).
2. Player spawn and escape trigger `AREA[168]` (`cmd=5`) extracted from `FDAT_037.BIN` (Chunks 7, 12); door lock handler `func_801C71D8` in `fdat036.c`.

---

## See also

- Previous: [Mission 33: Kill "Struggle" Leader](AC1-Mission-33-Kill-Struggle-Leader)
- Next: [Mission 35: Stop Gas Exposure](AC1-Mission-35-Stop-Gas-Exposure)
- [Missions](AC1-Missions) — Full campaign mission table
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
