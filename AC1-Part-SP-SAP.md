> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · SP-SAP

# SP-SAP

Optional part (`ABSORBER OPTION`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Optional Parts](AC1-Parts#optional-parts-11) |
| **Type** | `ABSORBER OPTION` |
| **Price** | 31,800 C |
| **Acquisition** | Mission-clear reward: [Prototype MT Test](AC1-Mission-26-Prototype-MT-Test) *(Chrome)* |
| **Kaze Viability** | Compatible (does not affect `CoreFit` / `PA*.T`) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> Reduces the recoil of cannon fire.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `80`).*<sup>[&#91;1&#93;](#references)</sup>

Garage effect description:

> Decreases cannon recoil.

*Verbatim optional-part description from `FDAT_201.BIN` (`D_800B8A30[4]`).*<sup>[&#91;1&#93;](#references)</sup>

---

## Stats

| Stat | Value |
|---|---:|
| Name | `SP-SAP` |
| Type | `ABSORBER OPTION` |
| Price | `31,800 C` |
| Slot Spend | `1` |

---

## Acquisition

- **Source:** Free mission-clear reward for clearing [Prototype MT Test](AC1-Mission-26-Prototype-MT-Test) *(Chrome)* (Campaign Window `22–25`).
- **Condition:** Granted directly into the Garage provided it is neither owned nor already in shop stock. Selling it afterward moves it into shop stock at `31,800 C`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets#mission-clear-reward-parts-3).<sup>[&#91;2&#93;](#references)</sup>

---

## Kaze Viability

- **Status:** **Compatible** — does not affect `CoreFit` (`D_800BCFD8`) or `PA*.T` archive selection. Usable on any Kaze build ([XCA-00](AC1-Part-XCA-00) + [AN-K1](AC1-Part-AN-K1) + MW/HW Biped, or [XCH-01](AC1-Part-XCH-01) + [AN-K1](AC1-Part-AN-K1) + HW Biped).<sup>[&#91;3&#93;](#references)</sup>
- **Slot budget:** Requires **`1`** extension slot. [XCA-00](AC1-Part-XCA-00) provides **`8`** slots (fits) and [XCH-01](AC1-Part-XCH-01) provides **`12`** slots (fits).

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x50` (`80`) |
| Category Index | `4` |
| Stat Table | `D_800BB11C` (`0x800BB11C`) |
| Shop Description Line | `MIS.T[0x331]` line `80` |
| Initial Owned / Shop Stock | `0` / `0` (`D_800B70D4` / `D_800B7174`) |
| Clear Reward Mission ID | `0x0D` |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800BB11C`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).

---

## See also

- Previous (Optional): [SP-ABS](AC1-Part-SP-ABS)
- Next (Optional): [SP-CND-K](AC1-Part-SP-CND-K)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets) — Full unlockables list
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
