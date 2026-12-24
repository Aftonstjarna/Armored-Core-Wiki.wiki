> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Retake Air Cleaner

# Mission 40: Retake Air Cleaner

Retail mission briefing, payout details, and unlocks for *Retake Air Cleaner*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Murakumo Millennium |
| **Location** | Isaac City Air Cleaner |
| **Availability Window** | 32 |
| **Route** | Murakumo |
| **Payout** | 0 C advance / 46,000 C reward (46,000 C total) |
| **Alignment Shift** | Neutral |
| **Ranking Points** | `+900` on clear |
| **Enemy Forces** | Unknown |
| **Objective** | Eliminate the terrorists |
| **Music Track** | Dynamic / mission-scripted |
| **Unlocks & Notes** | Hidden part: [WX-S800-GF](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11) |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> We just got a terrifying communique from the terrorist group "Imminent Storm". They said that they are occupying the air cleaner above Isaac City.
>
> This unit takes air from above- ground, cleans it, and sends it down to the underground city. It is literally the City's lifeline.
>
> Their demands are for the immediate dismantling of Murakumo Millennium; who they say has become the ringleader of social decay. Their false accusations are brash.
>
> Their recent activities have been a string of failures thanks to you Ravens. This is a desperate act of desperate men willing to die with honor. Eliminate them quickly.
>
> Note that the air cleaner has an extremely complex structure due to repeated retrofits with the expansion of the underground city. Be careful.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 0 C up front and 46,000 C upon completion (46,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+900` ranking points.<sup>[&#91;1&#93;](#references)</sup>
- **Route exclusivity:** Only appears on the **Murakumo** branch (campaign window 26 and later).<sup>[&#91;3&#93;](#references)</sup>
- **Hidden part — [WX-S800-GF](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11) (Back Dual Missile):** Located in the east-central upper ventilation duct: head southwest from the entry corridor (at your 11 when spawned, ~`6,055` units horizontally), shoot out the destructible horizontal vent grates (`200 HP`) in the vertical shaft west of the duct, and boost up `1,250` units into the upper duct level. Sits in the open at the east dead end of the narrow upper duct stacked directly above the mid-level and lower ducts. Coordinates: `(6829, -3125, -2513)`. The mission continues normally after pickup, and selling the part moves it into shop stock.<sup>[&#91;2&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x2B` |
| Overlay / Data File | `FDAT_086.BIN` / `FDAT_087.BIN` |
| Availability (`lo` / `hi`) | `32` / `32` |
| Route `kind` | `1` |
| Alignment `rankTbl` | `0` |
| Ranking `payTbl` | `900` |
| BGM (`unkC04`) | Dynamic / mission-scripted — `0xFF` (scripted or none) |
| `MIS.T` Briefing Pages | `[688, 690, 692, 694, 696, 698, 700]` |
| Hidden Part Slot / Event | `0x7D` (`WX-S800-GF`), `cmd=7`, pos `(6829, -3125, -2513)` |
| Player Spawn (`-Y` up) | `(12344, -1875, -17), yaw 90°` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[688, 690, 692, 694, 696, 698, 700]`).
2. Hidden part `WX-S800-GF` (`0x7D`) and player spawn extracted from `FDAT_087.BIN` (Chunks 7, 9, 12); event `cmd=7` (`func_8008A0B0` in `fdat202.c:24648-24651`).
3. `func_80086F10` in `fdat201.c:20639-20647` filters `kind` when `count >= 0x1A` (`26`).

---

## See also

- Previous: [Mission 39: Capture Space Station](AC1-Mission-39-Capture-Space-Station)
- Next: [Mission 41: Destroy Base Generator](AC1-Mission-41-Destroy-Base-Generator)
- [Missions](AC1-Missions) — Full campaign mission table
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets) — Full unlockables list
- [Progression and Endings](AC1-Progression-and-Endings) — Rankings, routes, and endings
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
