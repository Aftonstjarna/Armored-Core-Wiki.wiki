> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · QX-AF

# QX-AF

FCS part (`FCS`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [FCS](AC1-Parts#fcs-8) |
| **Type** | `FCS` |
| **Price** | 35,700 C |
| **Acquisition** | Hidden field pickup in [Exterminate Organisms](AC1-Mission-24-Exterminate-Organisms) |
| **Kaze Viability** | Compatible (does not affect `CoreFit` / `PA*.T`) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> Maximum of 2 lock-ons, short lock.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `72`).*<sup>[&#91;1&#93;](#references)</sup>

---

## Stats

| Stat | Value |
|---|---:|
| Name | `QX-AF` |
| Type | `FCS` |
| Price | `35,700 C` |
| Weight | `10` |
| Energy Drain | `16` |
| Maximum Lock | `2` |
| Lock Type | `WIDE & SHALLOW` |

---

## Acquisition

- **Source:** Hidden field pickup in [Exterminate Organisms](AC1-Mission-24-Exterminate-Organisms) (Campaign Window `19–23`).
- **Location:** Located in the deep southwest subterranean section: head southwest (at your 1 when spawned, ~`20,920` units horizontally) and descend `9,114` units underground from the Gal City street surface into the deep subterranean chambers. Bottom chamber floor near three underground organisms (including a heavy boss organism nearby). Coordinates: `(-14224, 9114, -17705)`.
- **Buyback / completion:** Once collected, the pickup no longer spawns on replay. Selling this part moves it into shop stock (buyback price `35,700 C`) and keeps its [completion percentage](AC1-Progression-and-Endings#completion-percentage) credit. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11).<sup>[&#91;2&#93;](#references)</sup>

---

## Kaze Viability

- **Status:** **Compatible** — does not affect `CoreFit` (`D_800BCFD8`) or `PA*.T` archive selection. Usable on any Kaze build ([XCA-00](AC1-Part-XCA-00) + [AN-K1](AC1-Part-AN-K1) + MW/HW Biped, or [XCH-01](AC1-Part-XCH-01) + [AN-K1](AC1-Part-AN-K1) + HW Biped).<sup>[&#91;3&#93;](#references)</sup>
- **Build note:** Adds `10` weight and `16` energy drain.

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x48` (`72`) |
| Category Index | `4` |
| Stat Table | `D_800BACCC` (`0x800BACCC`) |
| Shop Description Line | `MIS.T[0x331]` line `72` |
| Initial Owned / Shop Stock | `0` / `0` (`D_800B70D4` / `D_800B7174`) |
| Hidden Pickup Event | `FDAT_014`, `cmd=7`, pos `(-14224, 9114, -17705)` |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800BACCC`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).

---

## See also

- Previous (FCS): [QX-21](AC1-Part-QX-21)
- Next (FCS): [TRYX-BOXER](AC1-Part-TRYX-BOXER)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets) — Full unlockables list
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
