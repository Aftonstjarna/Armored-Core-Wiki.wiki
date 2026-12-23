> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Stop Gang, "Dark Soul"

# Mission 19: Stop Gang, "Dark Soul"

Retail mission briefing, payout details, and unlocks for *Stop Gang, "Dark Soul"*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Murakumo Millennium |
| **Location** | Zahm Desert |
| **Availability Window** | 17–20 |
| **Route** | Any |
| **Payout** | 0 C advance / 0 C reward (0 C total) |
| **Alignment Shift** | Neutral |
| **Ranking Points** | `+280` on clear |
| **Enemy Forces** | 6 Tanks |
| **Objective** | Destroy all tanks |
| **Music Track** | A Pacifist |
| **Unlocks & Notes** | Free clear reward: [SP-AXL](AC1-Hidden-Parts-and-Secrets#mission-clear-reward-parts-3) |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> The gang "Dark Soul" broke into our property at Heavensrock, stole several tanks and fled.
>
> Since they stole tanks, we cannot leave them alone. Go and defeat them as soon as possible.
>
> Judging from their direction of escape, they seem to be hiding in the Zahm Desert. In that area many mines remain, left from the war. Be very careful.
>
> Note that your pay for this mission is not cash but AC parts.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 0 C up front and 0 C upon completion (0 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+280` ranking points.<sup>[&#91;1&#93;](#references)</sup>
- **Mission-clear reward — [SP-AXL](AC1-Hidden-Parts-and-Secrets#mission-clear-reward-parts-3) (Optional (FCS Accelerator)):** Added directly to your Garage upon clearing this mission if not already owned or stocked in the shop.<sup>[&#91;2&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x24` |
| Overlay / Data File | `FDAT_072.BIN` / `FDAT_073.BIN` |
| Availability (`lo` / `hi`) | `17` / `20` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `0` |
| Ranking `payTbl` | `280` |
| BGM (`unkC04`) | A Pacifist — `BGM00_06` (`unkC04=6`) |
| `MIS.T` Briefing Pages | `[576, 578, 580, 582, 584, 586]` |
| Clear Reward Slot | `0x52` (`SP-AXL`) |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[576, 578, 580, 582, 584, 586]`).
2. Mission-clear reward `SP-AXL` (`0x52`) granted in `fdat201.c:20464-20476`.

---

## See also

- Previous: [Mission 18: Guard Factory Entrance](AC1-Mission-18-Guard-Factory-Entrance)
- Next: [Mission 20: Guard Wharf Warehouse](AC1-Mission-20-Guard-Wharf-Warehouse)
- [Missions](AC1-Missions) — Full campaign mission table
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets) — Full unlockables list
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
