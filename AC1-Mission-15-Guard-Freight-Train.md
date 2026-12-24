> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Guard Freight Train

# Mission 15: Guard Freight Train

Retail mission briefing, payout details, and unlocks for *Guard Freight Train*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Murakumo Millennium |
| **Location** | Heavensrock Supply Depot No. 6 |
| **Availability Window** | 12–14 |
| **Route** | Any |
| **Payout** | 12,000 C advance / 20,000 C reward (32,000 C total) |
| **Alignment Shift** | Murakumo +2 |
| **Ranking Points** | `+350` on clear |
| **Enemy Forces** | Unknown |
| **Objective** | Defend lead car within region |
| **Music Track** | Dynamic / mission-scripted |
| **Unlocks & Notes** | Hidden part: [HD-X1487](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11); Failure swaps rank 26–28 [AC Battle](AC1-Mission-32-AC-Battle) |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> We have an emergency! We have been informed of a plan to attack our long-haul freight train, "Boulder".
>
> We are unsure of the enemy's exact target, but it is likely that they are after the confidential cargo in the lead car.
>
> The train's next stop, Heavensrock's supply depot, has very little cover. We feel that this would be an opportune location for the enemy to attack.
>
> Go ahead of the train ASAP and head for the supply depot. Give highest priority to ensuring the safety of at least the lead car.
>
> The cars further back are not particularly important at this time, but we will up your pay by 10000 C if all the cars are safe. We're counting on you, Raven.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 12,000 C up front and 20,000 C upon completion (32,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Alignment shift:** Clearing shifts alignment toward **Murakumo** (`+2`); failing shifts it toward **Chrome** (`-2`).<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+350` ranking points.<sup>[&#91;1&#93;](#references)</sup>
- **Hidden part — [HD-X1487](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11) (Head):** Located in the southeast section of the depot yard: turn southeast (at your 4–5 when spawned), drop `1,377` units down from the elevated starting platform to ground level, and cross ~`15,600` units diagonally across the yard. Inside a destructible gray corrugated metal shipping container (`10 HP`) — specifically the northern container of the southernmost pair in the column of four east–west gray containers, surrounded by other gray and rusty-brown containers. Press Activate against the container to collect the part through its wall, or destroy it to uncover the part sitting inside. Coordinates: `(3168, 0, -7645)`. The mission continues normally after pickup, and selling the part moves it into shop stock.<sup>[&#91;2&#93;](#references)</sup>
- **Branching *AC Battle*:** Failing this mission without later clearing it replaces the rank 26–28 primary [AC Battle](AC1-Mission-30-AC-Battle) with the [alternate AC Battle](AC1-Mission-32-AC-Battle).<sup>[&#91;3&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x08` |
| Overlay / Data File | `FDAT_016.BIN` / `FDAT_017.BIN` |
| Availability (`lo` / `hi`) | `12` / `14` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `+2` |
| Ranking `payTbl` | `350` |
| BGM (`unkC04`) | Dynamic / mission-scripted — `0xFF` (scripted or none) |
| `MIS.T` Briefing Pages | `[128, 130, 132, 134, 136, 138, 140]` |
| Hidden Part Slot / Event | `0x02` (`HD-X1487`), `cmd=7`, pos `(3168, 0, -7645)` |
| Player Spawn (`-Y` up) | `(-7843, -1377, 3411), yaw 0°` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[128, 130, 132, 134, 136, 138, 140]`).
2. Hidden part `HD-X1487` (`0x02`) and player spawn extracted from `FDAT_017.BIN` (Chunks 7, 9, 12); event `cmd=7` (`func_8008A0B0` in `fdat202.c:24648-24651`).
3. `fdat201.c:20630-20638` (`flags[8] & 4 && !(flags[8] & 2)` selects `0x32` over `0x1B`).

---

## See also

- Previous: [Mission 14: Destroy Fuel Depot](AC1-Mission-14-Destroy-Fuel-Depot)
- Next: [Mission 16: Prototype MT Test](AC1-Mission-16-Prototype-MT-Test)
- [Missions](AC1-Missions) — Full campaign mission table
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets) — Full unlockables list
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
