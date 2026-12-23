> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Chrome Uprising

# Mission 42: Chrome Uprising

Retail mission briefing, payout details, and unlocks for *Chrome Uprising*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Murakumo Millennium |
| **Location** | Camp Murakumo, Zahm Desert |
| **Availability Window** | 33 |
| **Route** | Murakumo |
| **Payout** | 20,000 C advance / 28,000 C reward (48,000 C total) |
| **Alignment Shift** | Neutral |
| **Ranking Points** | `+1000` on clear |
| **Enemy Forces** | Unknown |
| **Objective** | Destroy entire enemy detachment |
| **Music Track** | Dotted Line |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> The Chrome have finally started an armed uprising. Socially, they have been in a cornered position, but it seems that they have finally made their move.
>
> We wish no unnecessary fighting, but their mere presence is a danger to all humanity. If we don't crush the bad seeds, the roots will again begin to spread. Justice is ours.
>
> Our elite troops have come under attack in various regions. The war situation is going just as we had expected.
>
> However, we miscalculated. We had to fight pitched battles against Chrome detachments appearing above-ground. Several military bases were attacked and suffered crippling blows.
>
> According to reports, the enemy is a small detachment of 5-6 MTs, but their capabilities cannot be taken lightly. They are probably Chrome's latest models.
>
> From the enemy's attack vectors, their next target is probably a military base in the Zahm Desert. We want you to head to the base ASAP and engage the enemy detachment.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 20,000 C up front and 28,000 C upon completion (48,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+1000` ranking points.<sup>[&#91;1&#93;](#references)</sup>
- **Route exclusivity:** Only appears on the **Murakumo** branch (campaign window 26 and later).<sup>[&#91;2&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x17` |
| Overlay / Data File | `FDAT_046.BIN` / `FDAT_047.BIN` |
| Availability (`lo` / `hi`) | `33` / `33` |
| Route `kind` | `1` |
| Alignment `rankTbl` | `0` |
| Ranking `payTbl` | `1000` |
| BGM (`unkC04`) | Dotted Line — `BGM00_01` (`unkC04=1`) |
| `MIS.T` Briefing Pages | `[368, 370, 372, 374, 376, 378, 380, 382]` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[368, 370, 372, 374, 376, 378, 380, 382]`).
2. `func_80086F10` in `fdat201.c:20639-20647` filters `kind` when `count >= 0x1A` (`26`).

---

## See also

- Previous: [Mission 41: Destroy Base Generator](AC1-Mission-41-Destroy-Base-Generator)
- Next: [Mission 43: Mop Up Chrome Remnants](AC1-Mission-43-Mop-Up-Chrome-Remnants)
- [Missions](AC1-Missions) — Full campaign mission table
- [Progression and Endings](AC1-Progression-and-Endings) — Rankings, routes, and endings
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
