> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Remove Gun Emplacement

# Mission 08: Remove Gun Emplacement

Retail mission briefing, payout details, and unlocks for *Remove Gun Emplacement*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Murakumo Millennium |
| **Location** | Chrome Gun Emplacement |
| **Availability Window** | 6–10 |
| **Route** | Any |
| **Payout** | 0 C advance / 0 C reward (0 C total) |
| **Alignment Shift** | Murakumo +2 |
| **Ranking Points** | `+420` on clear |
| **Enemy Forces** | 4 Guns + Defenses |
| **Objective** | Destroy all guns |
| **Music Track** | Mai Tai |
| **Unlocks & Notes** | Free clear reward: [LN-SSVT](AC1-Hidden-Parts-and-Secrets#mission-clear-reward-parts-3) |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> We want you to destroy a Chrome gun emplacement. The gun emplacement construction site is located in an ocean buffer zone just barely outside Murakumo territory.
>
> Our repeated warnings to halt construction have been completely ignored.
>
> Chrome offers only transparent excuses about maintaining security, but their intentions are clearly a pre-emptive military attack.
>
> We now have no choice but to use force. This time we have prepared an AC part as your pay. It is a prototype of the highest quality. We are counting on the Ravens.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 0 C up front and 0 C upon completion (0 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Alignment shift:** Clearing shifts alignment toward **Murakumo** (`+2`); failing shifts it toward **Chrome** (`-2`).<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+420` ranking points.<sup>[&#91;1&#93;](#references)</sup>
- **Mission-clear reward — [LN-SSVT](AC1-Hidden-Parts-and-Secrets#mission-clear-reward-parts-3) (Legs):** Added directly to your Garage upon clearing this mission if not already owned or stocked in the shop.<sup>[&#91;2&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x02` |
| Overlay / Data File | `FDAT_004.BIN` / `FDAT_005.BIN` |
| Availability (`lo` / `hi`) | `6` / `10` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `+2` |
| Ranking `payTbl` | `420` |
| BGM (`unkC04`) | Mai Tai — `BGM01_02` (`unkC04=18`) |
| `MIS.T` Briefing Pages | `[32, 34, 36, 38, 40, 42]` |
| Clear Reward Slot | `0x1E` (`LN-SSVT`) |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[32, 34, 36, 38, 40, 42]`).
2. Mission-clear reward `LN-SSVT` (`0x1E`) granted in `fdat201.c:20464-20476`.

---

## See also

- Previous: [Mission 07: Eliminate Squatters](AC1-Mission-07-Eliminate-Squatters)
- Next: [Mission 09: Worker Robot Removal](AC1-Mission-09-Worker-Robot-Removal)
- [Missions](AC1-Missions) — Full campaign mission table
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets) — Full unlockables list
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
