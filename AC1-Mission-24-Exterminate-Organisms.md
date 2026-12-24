> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Exterminate Organisms

# Mission 24: Exterminate Organisms

Retail mission briefing, payout details, and unlocks for *Exterminate Organisms*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Gal City Guard |
| **Location** | Gal City Office District |
| **Availability Window** | 19–23 |
| **Route** | Any |
| **Payout** | 0 C advance / 30,000 C reward (30,000 C total) |
| **Alignment Shift** | Neutral |
| **Ranking Points** | `+460` on clear |
| **Enemy Forces** | Giant Organisms |
| **Objective** | Find and destroy the "queen" |
| **Music Track** | Fall Pipe |
| **Unlocks & Notes** | Hidden part: [QX-AF](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11) |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> This is the Gal City Guard. Our city is now occupied by unknown giant organisms. I don't even know if "organism" is right, but I've never seen anything like 'em before.
>
> The things are extremely fierce and attack anything that moves. Our citizens have suffered many casualties from the animal horde. We have no way of fighting back.
>
> A biological analysis of their behavior patterns shows a social structure much like that of ants or bees. There must be a "queen" somewhere that directs the swarm.
>
> Investigators found an unfamiliar hole in a wall in the office district, so this might be the beasts' nest.
>
> Your mission is to find and destroy the "queen". If you can take out the leader, the swarm will become disorganized and we can take it from there. We are counting on you.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 0 C up front and 30,000 C upon completion (30,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+460` ranking points.<sup>[&#91;1&#93;](#references)</sup>
- **Hidden part — [QX-AF](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11) (FCS):** Located in the deep southwest subterranean section: head southwest (at your 1 when spawned, ~`20,920` units horizontally) and descend `9,114` units underground from the Gal City street surface into the deep subterranean chambers. Resting on the bottom chamber floor near three underground organisms (including a heavy boss organism nearby). Coordinates: `(-14224, 9114, -17705)`. The mission continues normally after pickup, and selling the part moves it into shop stock.<sup>[&#91;2&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x07` |
| Overlay / Data File | `FDAT_014.BIN` / `FDAT_015.BIN` |
| Availability (`lo` / `hi`) | `19` / `23` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `0` |
| Ranking `payTbl` | `460` |
| BGM (`unkC04`) | Fall Pipe — `BGM00_04` (`unkC04=4`) |
| `MIS.T` Briefing Pages | `[112, 114, 116, 118, 120, 122, 124]` |
| Hidden Part Slot / Event | `0x48` (`QX-AF`), `cmd=7`, pos `(-14224, 9114, -17705)` |
| Player Spawn (`-Y` up) | `(-2786, 0, -194), yaw 180°` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[112, 114, 116, 118, 120, 122, 124]`).
2. Hidden part `QX-AF` (`0x48`) and player spawn extracted from `FDAT_015.BIN` (Chunks 7, 9, 12); event `cmd=7` (`func_8008A0B0` in `fdat202.c:24648-24651`).

---

## See also

- Previous: [Mission 23: Repulse Enemy Attack](AC1-Mission-23-Repulse-Enemy-Attack)
- Next: [Mission 25: Recover Capsules](AC1-Mission-25-Recover-Capsules)
- [Missions](AC1-Missions) — Full campaign mission table
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets) — Full unlockables list
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
