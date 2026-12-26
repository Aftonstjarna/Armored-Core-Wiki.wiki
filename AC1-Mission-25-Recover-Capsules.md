> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Recover Capsules

# Mission 25: Recover Capsules

Retail mission briefing, payout details, and unlocks for *Recover Capsules*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Chrome |
| **Location** | Murakumo Human Plus Lab |
| **Availability Window** | 20–24 |
| **Route** | Any |
| **Payout** | 0 C advance / 30,000 C reward (30,000 C total) |
| **Alignment Shift** | Chrome +2 |
| **Ranking Points** | `+580` on clear |
| **Enemy Forces** | Fighting Machines |
| **Objective** | Recover the capsules |
| **Music Track** | Short jingle (retail XA) |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Objective Coordinates](#objective-coordinates) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> We want you to break into an abandoned facility that was used by Murakumo in the initial stages of their Human Plus development. It was left after a fire several years ago.
>
> The Human Plus technologies were supposedly developed by Murakumo, but nothing has been released publicly about the initial stages of research, so many mysteries remain.
>
> Our surveys so far have not turned up much information. However, we received strange reports from a survey team recently dispatched to the abandoned facility.
>
> Parts of the facility are said to be operating even now and strange capsules have been placed in the furthest most room.
>
> Upon trying to recover the capsules, the team was attacked by fighting machines that they had never seen before. They could not fight back and failed to recover the capsules.
>
> Your mission is to recover those capsules. We have no idea about their significance, but they might give us an advantage over Murakumo. We are counting on you.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 0 C up front and 30,000 C upon completion (30,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Alignment shift:** Clearing shifts alignment toward **Chrome** (`+2`); failing shifts it toward **Murakumo** (`-2`).<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+580` ranking points.<sup>[&#91;1&#93;](#references)</sup>

---

## Objective Coordinates

Descend through the abandoned Human Plus facility and reach/activate the capsules in the deepest chamber (`OBJ[0]`, `cmd=9, b=9999` → `func_801C586C` clears the mission).<sup>[&#91;2&#93;](#references)</sup>

| Point | Coordinates (`-Y` up) | Trigger Box / Details |
|---|---|---|
| Player Spawn | `(351, -8180, 0)` | `yaw 90°` (upper facility entry) |
| Capsules (`OBJ[0]`) | `(-15137, 26750, -6563)` | Deepest room; ~`16,821` units west-southwest horizontally, `34,930` units below spawn; activating clears immediately |

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x26` |
| Overlay / Data File | `FDAT_076.BIN` / `FDAT_077.BIN` |
| Availability (`lo` / `hi`) | `20` / `24` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `-2` |
| Ranking `payTbl` | `580` |
| BGM (`unkC04`) | Short jingle (retail XA) — `BGM01_04` (`unkC04=20`) |
| `MIS.T` Briefing Pages | `[608, 610, 612, 614, 616, 618, 620, 622]` |
| Player Spawn (`-Y` up) | `(351, -8180, 0), yaw 90°` |
| Objective Trigger | `OBJ[0]` at `(-15137, 26750, -6563)`, `cmd=9` (`b=9999` → `func_801C586C`) |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[608, 610, 612, 614, 616, 618, 620, 622]`).
2. Player spawn and capsule recovery object `OBJ[0]` extracted from `FDAT_077.BIN` (Chunks 7, 9, 12); clear handler `func_801C586C` in `fdat076.c`.

---

## See also

- Previous: [Mission 24: Exterminate Organisms](AC1-Mission-24-Exterminate-Organisms)
- Next: [Mission 26: Prototype MT Test](AC1-Mission-26-Prototype-MT-Test)
- [Missions](AC1-Missions) — Full campaign mission table
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
