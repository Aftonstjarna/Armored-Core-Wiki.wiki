> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · LS-99-MOONLIGHT

# LS-99-MOONLIGHT

Left Arm part (`LASERBLADE`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Left Arm Weapons](AC1-Parts#left-arm-weapons-4) |
| **Type** | `LASERBLADE` |
| **Price** | 54,000 C |
| **Acquisition** | Hidden field pickup in [Kill "Struggle" Leader](AC1-Mission-33-Kill-Struggle-Leader) *(Chrome)* |
| **Kaze Viability** | Compatible (does not affect `CoreFit` / `PA*.T`) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> Blade weapon with more than twice the power of conventional blades.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `146`).*<sup>[&#91;1&#93;](#references)</sup>

---

## Stats

| Stat | Value |
|---|---:|
| Name | `LS-99-MOONLIGHT` |
| Type | `LASERBLADE` |
| Price | `54,000 C` |
| Weight | `336` |
| Energy Drain | `93` |
| Charge Drain | `810` |
| Attack Power | `2801` |

---

## Acquisition

- **Source:** Hidden field pickup in [Kill "Struggle" Leader](AC1-Mission-33-Kill-Struggle-Leader) *(Chrome)* (Campaign Window `26–29`).
- **Location:** Located in the northwest section of the deepest bottom level of the Ruins of Vaella: push north (at your 12, slightly right, ~`29,010` units horizontally) and descend `39,521` units to the bottom level. Inside a narrow bottom-level side alcove/corridor, resting on a small pedestal. Coordinates: `(-17356, 31800, 10749)`.
- **Buyback / completion:** Once collected, the pickup no longer spawns on replay. Selling this part moves it into shop stock (buyback price `54,000 C`) and keeps its [completion percentage](AC1-Progression-and-Endings#completion-percentage) credit. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11).<sup>[&#91;2&#93;](#references)</sup>

---

## Kaze Viability

- **Status:** **Compatible** — does not affect `CoreFit` (`D_800BCFD8`) or `PA*.T` archive selection. Usable on any Kaze build ([XCA-00](AC1-Part-XCA-00) + [AN-K1](AC1-Part-AN-K1) + MW/HW Biped, or [XCH-01](AC1-Part-XCH-01) + [AN-K1](AC1-Part-AN-K1) + HW Biped).<sup>[&#91;3&#93;](#references)</sup>
- **Build note:** Pairs directly with [AN-K1](AC1-Part-AN-K1). Adds `336` weight and `93` energy drain (`Charge Drain = 810` per slash).

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x92` (`146`) |
| Category Index | `3` |
| Stat Table | `D_800BAADC` (`0x800BAADC`) |
| Shop Description Line | `MIS.T[0x331]` line `146` |
| Initial Owned / Shop Stock | `0` / `0` (`D_800B70D4` / `D_800B7174`) |
| Hidden Pickup Event | `FDAT_088`, `cmd=7`, pos `(-17356, 31800, 10749)` |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800BAADC`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).

---

## See also

- Previous (Left Arm): [LS-3303](AC1-Part-LS-3303)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets) — Full unlockables list
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
