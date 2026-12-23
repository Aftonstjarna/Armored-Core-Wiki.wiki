> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Stop Terrorist Threat

# Mission 10: Stop Terrorist Threat

Retail mission briefing, payout details, and unlocks for *Stop Terrorist Threat*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Isaac City Guard |
| **Location** | Isaac City Sewer |
| **Availability Window** | 7–11 |
| **Route** | Any |
| **Payout** | 0 C advance / 22,000 C reward (22,000 C total) |
| **Alignment Shift** | Murakumo +1 |
| **Ranking Points** | `+310` on clear |
| **Enemy Forces** | MTs (unknown number) |
| **Objective** | Destroy the enemy leader |
| **Music Track** | Dynamic / mission-scripted |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> We have managed to obtain vital information on the terrorist group "Imminent Storm". The scum plan to hide inside the city sewers and build their headquarters there.
>
> "Imminent Storm" has perpetrated many terrorist acts on Isaac City in the past, and the Guard has suffered bitter defeats. We will never let them build their headquarters.
>
> Yet we hesitate to act with only our weaponry. This is why we have asked the Ravens for help. Already several Guards have gone ahead, but it is too dangerous for them alone.
>
> Your operation has two objectives: protect the Guard detachment and destroy the terrorist leader. We will deduct 1000 C from your pay for each Guard killed.
>
> Ravens, we are counting on you.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 0 C up front and 22,000 C upon completion (22,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Alignment shift:** Clearing shifts alignment toward **Murakumo** (`+1`); failing shifts it toward **Chrome** (`-1`).<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+310` ranking points.<sup>[&#91;1&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x01` |
| Overlay / Data File | `FDAT_002.BIN` / `FDAT_003.BIN` |
| Availability (`lo` / `hi`) | `7` / `11` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `+1` |
| Ranking `payTbl` | `310` |
| BGM (`unkC04`) | Dynamic / mission-scripted — `0xFF` (scripted or none) |
| `MIS.T` Briefing Pages | `[16, 18, 20, 22, 24, 26, 28]` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[16, 18, 20, 22, 24, 26, 28]`).

---

## See also

- Previous: [Mission 09: Worker Robot Removal](AC1-Mission-09-Worker-Robot-Removal)
- Next: [Mission 11: Rescue Survey Team](AC1-Mission-11-Rescue-Survey-Team)
- [Missions](AC1-Missions) — Full campaign mission table
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
