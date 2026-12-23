> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Rescue Transport Truck

# Mission 06: Rescue Transport Truck

Retail mission briefing, payout details, and unlocks for *Rescue Transport Truck*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Chrome |
| **Location** | Inside Nassau Tunnel |
| **Availability Window** | 4–6 |
| **Route** | Any |
| **Payout** | 0 C advance / 20,000 C reward (20,000 C total) |
| **Alignment Shift** | Chrome +2 |
| **Ranking Points** | `+300` on clear |
| **Enemy Forces** | Unknown |
| **Objective** | Find and defend transport truck |
| **Music Track** | Dynamic / mission-scripted |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> We lost communications with one of our transport trucks heading for Avalon Valley, somewhere near the Nassau Tunnel.
>
> We strongly believe that this was an act of a terrorist group targeting the advanced chemical weapons loaded on the truck. If this is true, we cannot leave this up to the Guards.
>
> Go to the site ASAP and search for the truck. Eliminate anyone who interferes. The safety of the vehicle is of utmost priority. Do not forget this.
>
> One more thing. Innocent civilian vehicles may be traveling by the site. If you destroy any vehicles, compensation for the damages will be deducted from your pay. Good luck.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 0 C up front and 20,000 C upon completion (20,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Alignment shift:** Clearing shifts alignment toward **Chrome** (`+2`); failing shifts it toward **Murakumo** (`-2`).<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+300` ranking points.<sup>[&#91;1&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x21` |
| Overlay / Data File | `FDAT_066.BIN` / `FDAT_067.BIN` |
| Availability (`lo` / `hi`) | `4` / `6` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `-2` |
| Ranking `payTbl` | `300` |
| BGM (`unkC04`) | Dynamic / mission-scripted — `0xFF` (scripted or none) |
| `MIS.T` Briefing Pages | `[528, 530, 532, 534, 536, 538]` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[528, 530, 532, 534, 536, 538]`).

---

## See also

- Previous: [Mission 05: Stop Security MTs](AC1-Mission-05-Stop-Security-MTs)
- Next: [Mission 07: Eliminate Squatters](AC1-Mission-07-Eliminate-Squatters)
- [Missions](AC1-Missions) — Full campaign mission table
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
