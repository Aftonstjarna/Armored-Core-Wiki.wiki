> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Stop Gas Exposure

# Mission 35: Stop Gas Exposure

Retail mission briefing, payout details, and unlocks for *Stop Gas Exposure*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Ravens' Nest |
| **Location** | Old Chemical Weapons Factory |
| **Availability Window** | 28–31 |
| **Route** | Any |
| **Payout** | 20,000 C advance / 25,000 C reward (45,000 C total) |
| **Alignment Shift** | Neutral |
| **Ranking Points** | `+750` on clear |
| **Enemy Forces** | Unknown |
| **Objective** | Plant all detonation devices |
| **Music Track** | Dynamic / mission-scripted |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Objective Coordinates](#objective-coordinates) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> This mission is extremely dangerous. A problem has occurred at one of the ruins from the Old Generation. Namely, a military facility.
>
> This facility was used to develop chemical weapons, and it seems that someone has secretly entered and tampered with the control panels. It is now full of some kind of gas.
>
> The gas corrodes metal, so naturally your AC will take damage. Unluckily, all of the equipment within the base is resistant to the gas, so the defense mechanisms are operating.
>
> Of the five control panels, only one appears to be working. Even so, just destroy all of them. We will provide the detonation devices. Just plant them on all five panels.
>
> When you are finished, get out of the base immediately. If you dawdle within the facility, your AC will suffer a dangerous level of damage. Be careful!

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 20,000 C up front and 25,000 C upon completion (45,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+750` ranking points.<sup>[&#91;1&#93;](#references)</sup>

---

## Objective Coordinates

Reach and plant detonation devices on all 5 control panels (`AREA[67, 192, 208, 114, 133]`, `cmd=9, b=0..4`), then return to either base exit (`AREA[0]` or `AREA[3]`, `cmd=9, b=10` → triggers the exit detonation sequence and clears once all 5 are planted).<sup>[&#91;2&#93;](#references)</sup>

| Point | Coordinates (`-Y` up) | Trigger Box / Details |
|---|---|---|
| Player Spawn | `(2805, -48, -3301)` | `yaw 0°` |
| Control Panel 1 (`AREA[67]`) | `(-2500, 2500, 27500)` | Box `(-3750, 1500, 26250)` to `(-1250, 2562, 28750)` (`b=0`) |
| Control Panel 2 (`AREA[192]`) | `(5000, 4500, 12500)` | Box `(3750, 3500, 11250)` to `(6250, 4562, 13750)` (`b=1`) |
| Control Panel 3 (`AREA[208]`) | `(20000, 4500, 12500)` | Box `(18750, 3500, 11250)` to `(21250, 4562, 13750)` (`b=2`) |
| Control Panel 4 (`AREA[114]`) | `(-20000, 5500, -12500)` | Box `(-21250, 4500, -13750)` to `(-18750, 5562, -11250)` (`b=3`) |
| Control Panel 5 (`AREA[133]`) | `(-5000, 4500, -12500)` | Box `(-6250, 3500, -13750)` to `(-3750, 4562, -11250)` (`b=4`) |
| East Escape Exit (`AREA[0]`) | `(5000, 0, 0)` *(center `(5000, -1000, 0)`)* | Trigger box `(3750, -2500, -1250)` to `(6250, 500, 1250)`; clears after all 5 panels are planted (`b=10`) |
| West Escape Exit (`AREA[3]`) | `(-2500, 0, 0)` *(center `(-2500, -1000, 0)`)* | Trigger box `(-3750, -2500, -1250)` to `(-1250, 500, 1250)`; clears after all 5 panels are planted (`b=10`) |

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x0C` |
| Overlay / Data File | `FDAT_024.BIN` / `FDAT_025.BIN` |
| Availability (`lo` / `hi`) | `28` / `31` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `0` |
| Ranking `payTbl` | `750` |
| BGM (`unkC04`) | Dynamic / mission-scripted — `0xFF` (scripted or none) |
| `MIS.T` Briefing Pages | `[192, 194, 196, 198, 200, 202, 204]` |
| Player Spawn (`-Y` up) | `(2805, -48, -3301), yaw 0°` |
| Objective Triggers | Panels `AREA[67, 192, 208, 114, 133]` (`cmd=9`, `b=0..4`); Exits `AREA[0]`, `AREA[3]` (`cmd=9`, `b=10` → `func_801C6E80`) |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[192, 194, 196, 198, 200, 202, 204]`).
2. Player spawn, 5 control panel areas, and escape exits `AREA[0]` / `AREA[3]` extracted from `FDAT_025.BIN` (Chunks 7, 12); handler `func_801C6E80` in `fdat024.c`.

---

## See also

- Previous: [Mission 34: Remove Base Occupants](AC1-Mission-34-Remove-Base-Occupants)
- Next: [Mission 36: Exterminate Organisms](AC1-Mission-36-Exterminate-Organisms)
- [Missions](AC1-Missions) — Full campaign mission table
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
