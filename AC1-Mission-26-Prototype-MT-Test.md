> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Prototype MT Test

# Mission 26: Prototype MT Test

Retail mission briefing, payout details, and unlocks for *Prototype MT Test*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Chrome |
| **Location** | Test Track No. 6 |
| **Availability Window** | 22–25 |
| **Route** | Any |
| **Payout** | 0 C advance / 0 C reward (0 C total) |
| **Alignment Shift** | Chrome +1 |
| **Ranking Points** | `+640` on clear |
| **Enemy Forces** | "CHAOS 0.9" |
| **Objective** | Destroy "CHAOS 0.9" |
| **Music Track** | Mercury |
| **Unlocks & Notes** | Free clear reward: [SP-SAP](AC1-Hidden-Parts-and-Secrets#mission-clear-reward-parts-3) |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> We want to run tests on a new weapon. As in the last mission, we want you to fight a new model "CHAOS" weapon. That is all.
>
> This time, we envision a street battle, fought at Test Track No. 6.
>
> We have made improvements to this advanced MT based on the previous data. It might be a bit stronger. If you are defeated by the MT, you have no right to be called a Raven.
>
> This time we have prepared some special parts as your pay. They are new products not yet out on the market.
>
> However, to make sure you give it your all, you get paid only if you win the fight. Good luck.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 0 C up front and 0 C upon completion (0 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Alignment shift:** Clearing shifts alignment toward **Chrome** (`+1`); failing shifts it toward **Murakumo** (`-1`).<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+640` ranking points.<sup>[&#91;1&#93;](#references)</sup>
- **Mission-clear reward — [SP-SAP](AC1-Hidden-Parts-and-Secrets#mission-clear-reward-parts-3) (Optional (Absorber)):** Added directly to your Garage upon clearing this mission if not already owned or stocked in the shop.<sup>[&#91;2&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x0D` |
| Overlay / Data File | `FDAT_026.BIN` / `FDAT_027.BIN` |
| Availability (`lo` / `hi`) | `22` / `25` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `-1` |
| Ranking `payTbl` | `640` |
| BGM (`unkC04`) | Mercury — `BGM01_03` (`unkC04=19`) |
| `MIS.T` Briefing Pages | `[208, 210, 212, 214, 216, 218, 220]` |
| Clear Reward Slot | `0x50` (`SP-SAP`) |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[208, 210, 212, 214, 216, 218, 220]`).
2. Mission-clear reward `SP-SAP` (`0x50`) granted in `fdat201.c:20464-20476`.

---

## See also

- Previous: [Mission 25: Recover Capsules](AC1-Mission-25-Recover-Capsules)
- Next: [Mission 27: Destroy Plane Computer](AC1-Mission-27-Destroy-Plane-Computer)
- [Missions](AC1-Missions) — Full campaign mission table
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets) — Full unlockables list
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
