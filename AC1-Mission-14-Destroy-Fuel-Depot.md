> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Destroy Fuel Depot

# Mission 14: Destroy Fuel Depot

Retail mission briefing, payout details, and unlocks for *Destroy Fuel Depot*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Murakumo Millennium |
| **Location** | Chemical-Dyne Lab Fuel Depot |
| **Availability Window** | 11–15 |
| **Route** | Any |
| **Payout** | 0 C advance / 21,000 C reward (21,000 C total) |
| **Alignment Shift** | Murakumo +2 |
| **Ranking Points** | `+270` on clear |
| **Enemy Forces** | Unknown |
| **Objective** | Destroy all tanks and escape |
| **Music Track** | Dynamic / mission-scripted |
| **Unlocks & Notes** | Hidden part: [WG-1-KARASAWA](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11) |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Objective Coordinates](#objective-coordinates) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> We want to perform a secret survey of a Chemical-Dyne Co. research lab located in the East region.
>
> We have heard many troubling rumors about a certain company's research. From the information that we've gathered so far, this seems to be Chrome's doing.
>
> Your mission is a diversionary action in support of the survey team entering the lab. Attack the fuel depot adjacent to the lab and blow up all of the fuel tanks inside.
>
> The survey team plans to enter the lab during the commotion. You must escape from the depot after blowing up all the tanks. If discovered by the guards, you'll have trouble.
>
> There is probably a large number of tanks in the fuel depot. Be careful to avoid damage from the explosions.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 0 C up front and 21,000 C upon completion (21,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Alignment shift:** Clearing shifts alignment toward **Murakumo** (`+2`); failing shifts it toward **Chrome** (`-2`).<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+270` ranking points.<sup>[&#91;1&#93;](#references)</sup>
- **Hidden part — [WG-1-KARASAWA](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11) (Right Arm Laser Rifle):** Located in the northwest corner of the far north end of the depot: travel north (at your 12, slightly left, ~`42,380` units across the depot) and boost up `1,250` units onto the elevated north platform. Beside the corner `500×500×500` storage tank/structure among the cluster of five tanks on that platform. Coordinates: `(-3300, -1250, 27250)`. The mission continues normally after pickup, and selling the part moves it into shop stock.<sup>[&#91;2&#93;](#references)</sup>

---

## Objective Coordinates

Destroy all fuel tanks (`AREA[196]` watch clears), then return to the south depot entrance (`AREA[208]`, `cmd=5`) to escape and clear the mission.<sup>[&#91;2&#93;](#references)</sup>

| Point | Coordinates (`-Y` up) | Trigger Box / Details |
|---|---|---|
| Player Spawn | `(0, 0, -15000)` | `yaw 0°` (south entrance) |
| Escape Point (`AREA[208]`) | `(0, 0, -14000)` *(center `(0, -313, -14000)`)* | Trigger box `(-625, -625, -15250)` to `(625, 0, -12750)`; `1,000` units north of spawn at same elevation; activates after all tanks are destroyed (`deps=(196, 1)`) |

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x09` |
| Overlay / Data File | `FDAT_018.BIN` / `FDAT_019.BIN` |
| Availability (`lo` / `hi`) | `11` / `15` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `+2` |
| Ranking `payTbl` | `270` |
| BGM (`unkC04`) | Dynamic / mission-scripted — `0xFF` (scripted or none) |
| `MIS.T` Briefing Pages | `[144, 146, 148, 150, 152, 154, 156]` |
| Hidden Part Slot / Event | `0x8E` (`WG-1-KARASAWA`), `cmd=7`, pos `(-3300, -1250, 27250)` |
| Player Spawn (`-Y` up) | `(0, 0, -15000), yaw 0°` |
| Objective Trigger | `AREA[208]`, `cmd=5` (`a=104`), `deps=(196, 1)`, box `(-625, -625, -15250)..(625, 0, -12750)` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[144, 146, 148, 150, 152, 154, 156]`).
2. Hidden part `WG-1-KARASAWA` (`0x8E`), player spawn, and escape trigger `AREA[208]` (`cmd=5`, `deps=(196, 1)`) extracted from `FDAT_019.BIN` (Chunks 7, 9, 12); event `cmd=5`/`cmd=7` (`func_8008A0B0` in `fdat202.c`).

---

## See also

- Previous: [Mission 13: Attack Urban Center](AC1-Mission-13-Attack-Urban-Center)
- Next: [Mission 15: Guard Freight Train](AC1-Mission-15-Guard-Freight-Train)
- [Missions](AC1-Missions) — Full campaign mission table
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets) — Full unlockables list
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
