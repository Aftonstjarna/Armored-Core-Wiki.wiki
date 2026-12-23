> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Destroy Floating Mines

# Mission 46: Destroy Floating Mines

Retail mission briefing, payout details, and unlocks for *Destroy Floating Mines*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Ravens' Nest |
| **Location** | Ravens' Nest HQ |
| **Availability Window** | 36 |
| **Route** | Any |
| **Payout** | 0 C advance / 50,000 C reward (50,000 C total) |
| **Alignment Shift** | Neutral |
| **Ranking Points** | `+900` on clear |
| **Enemy Forces** | - |
| **Objective** | Destroy all floating mines |
| **Music Track** | Complete Physical |
| **Unlocks & Notes** | Failure triggers ending cutscene |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> An armed band of unknown affiliation broke into the Nest HQ and destroyed part of the facility. The security corps quelled the disturbance without incident.
>
> There is one problem: the floating mines left by the band. Normally, our corps would deal with them, but the mines are numerous, of a special structure and very powerful.
>
> We want you to take care of these mines. Just blow them up as you find them. You will be paid well.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 0 C up front and 50,000 C upon completion (50,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+900` ranking points.<sup>[&#91;1&#93;](#references)</sup>
- **Failure ending:** Failing this mission triggers the late-game failure ending cutscene.<sup>[&#91;2&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x30` |
| Overlay / Data File | `FDAT_096.BIN` / `FDAT_097.BIN` |
| Availability (`lo` / `hi`) | `36` / `36` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `0` |
| Ranking `payTbl` | `900` |
| BGM (`unkC04`) | Complete Physical — `BGM01_00` (`unkC04=16`) |
| `MIS.T` Briefing Pages | `[768, 770, 772, 774, 776]` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[768, 770, 772, 774, 776]`).
2. Failure movie `ACED5.STR` (`movie[7]`) triggers on `0x15`, `0x16`, `0x2F`, or `0x30` (`fdat201.c:27148-27150`).
3. `fdat201.c:20449-20451` and `20490-20492` update `flags[0x30]` and `flags[0x31]` together.

---

## See also

- Previous: [Mission 45: Mop Up Chrome Remnants](AC1-Mission-45-Mop-Up-Chrome-Remnants)
- Next: [Mission 47: Destruction of Ravens](AC1-Mission-47-Destruction-of-Ravens)
- [Missions](AC1-Missions) — Full campaign mission table
- [Progression and Endings](AC1-Progression-and-Endings) — Rankings, routes, and endings
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
