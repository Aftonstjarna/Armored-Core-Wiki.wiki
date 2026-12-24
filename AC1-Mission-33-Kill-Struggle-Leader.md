> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Kill "Struggle" Leader

# Mission 33: Kill "Struggle" Leader

Retail mission briefing, payout details, and unlocks for *Kill "Struggle" Leader*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Chrome |
| **Location** | Ruins of Vaella, Dragna Region |
| **Availability Window** | 26–29 |
| **Route** | Chrome |
| **Payout** | 18,000 C advance / 20,000 C reward (38,000 C total) |
| **Alignment Shift** | Neutral |
| **Ranking Points** | `+700` on clear |
| **Enemy Forces** | Unknown |
| **Objective** | Destroy the enemy leader |
| **Music Track** | Circulation |
| **Unlocks & Notes** | Hidden part: [LS-99-MOONLIGHT](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11) |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> Great news! We have determined the whereabouts of the leader of the terrorist group "Struggle".
>
> He is in the Ruins of Vaella in the eastern Dragna region. This is the venue for secret meetings with his sponsor, Murakumo. Your mission: Destroy the enemy leader's AC.
>
> Up until now, many plans have been foiled by that one man. I loathe to admit it, but his skills are unmistakably well-honed.
>
> Nearly all reference material about the ruins was lost in the Great Destruction, so its internal structure is unknown. There may be traps, but you'll be OK in an AC.
>
> This is the chance of a lifetime. Do not fail us. Be sure to get him.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 18,000 C up front and 20,000 C upon completion (38,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+700` ranking points.<sup>[&#91;1&#93;](#references)</sup>
- **Route exclusivity:** Only appears on the **Chrome** branch (campaign window 26 and later).<sup>[&#91;3&#93;](#references)</sup>
- **Hidden part — [LS-99-MOONLIGHT](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11) (Left Arm Laser Blade):** Located in the northwest section of the deepest bottom level of the Ruins of Vaella: push north (at your 12, slightly right, ~`29,010` units horizontally) and descend `39,521` units to the bottom level. Inside a narrow bottom-level side alcove/corridor, resting on a small pedestal. Coordinates: `(-17356, 31800, 10749)`. The mission continues normally after pickup, and selling the part moves it into shop stock.<sup>[&#91;2&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x2C` |
| Overlay / Data File | `FDAT_088.BIN` / `FDAT_089.BIN` |
| Availability (`lo` / `hi`) | `26` / `29` |
| Route `kind` | `-1` |
| Alignment `rankTbl` | `0` |
| Ranking `payTbl` | `700` |
| BGM (`unkC04`) | Circulation — `BGM00_00` (`unkC04=0`) |
| `MIS.T` Briefing Pages | `[704, 706, 708, 710, 712, 714, 716]` |
| Hidden Part Slot / Event | `0x92` (`LS-99-MOONLIGHT`), `cmd=7`, pos `(-17356, 31800, 10749)` |
| Player Spawn (`-Y` up) | `(-22748, -7721, -17757), yaw 0°` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[704, 706, 708, 710, 712, 714, 716]`).
2. Hidden part `LS-99-MOONLIGHT` (`0x92`) and player spawn extracted from `FDAT_089.BIN` (Chunks 7, 9, 12); event `cmd=7` (`func_8008A0B0` in `fdat202.c:24648-24651`).
3. `func_80086F10` in `fdat201.c:20639-20647` filters `kind` when `count >= 0x1A` (`26`).

---

## See also

- Previous: [Mission 32: AC Battle](AC1-Mission-32-AC-Battle)
- Next: [Mission 34: Remove Base Occupants](AC1-Mission-34-Remove-Base-Occupants)
- [Missions](AC1-Missions) — Full campaign mission table
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets) — Full unlockables list
- [Progression and Endings](AC1-Progression-and-Endings) — Rankings, routes, and endings
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
