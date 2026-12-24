> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · LNKS-1B46J

# LNKS-1B46J

Legs part (`HUMANOID LEGS`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Legs](AC1-Parts#legs-24) |
| **Type** | `HUMANOID LEGS` |
| **Price** | 48,000 C |
| **Acquisition** | Initial Shop stock (`1` unit) |
| **Kaze Viability** | Eligible with `XCA-00` or `XCH-01` + `AN-K1` (`PA13.T`, `PA27.T`) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> Shock absorbing structure reduces recoil from shell hits.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `42`).*<sup>[&#91;1&#93;](#references)</sup>

---

## Stats

| Stat | Value |
|---|---:|
| Name | `LNKS-1B46J` |
| Type | `HUMANOID LEGS` |
| Price | `48,000 C` |
| Weight | `3065` |
| Energy Drain | `2304` |
| Armor Point | `3788` |
| Def_Shell | `822` |
| Def_Energy | `618` |
| Max Weight | `6100` |
| Speed | `146` |
| Stability | `3802` |
| Jump Function | `PROVIDED` |

---

## Acquisition

- **Source:** Available in the Shop from the start of the campaign (`1` unit).
- **Price:** `48,000 C`.

---

## Kaze Viability

- **Status:** **Eligible** (`PA13.T`, `PA27.T`).
- **`CoreFit` (`D_800BCFD8`):** Classified as **HW Biped**. Triggers Kaze with [AN-K1](AC1-Part-AN-K1) and either [XCA-00](AC1-Part-XCA-00) (**`PA13.T`**) or [XCH-01](AC1-Part-XCH-01) (**`PA27.T`**), giving `t=1` startup and Frame-2 BR launch speed **`4788`** (vs. normal HW `t=10`, `271`).<sup>[&#91;3&#93;](#references)</sup>
- **Core restriction:** [XCL-01](AC1-Part-XCL-01) loads clean `PA18.T` and cannot trigger Kaze.
- **Normal non-Kaze profile:** `F` `t=5`/`256`, `FL` `t=5`/`384`, `FR` `t=5`/`384`, `L` `t=5`/`320`, `R` `t=5`/`192`, `B` `t=10`/`192`, `BL` `t=10`/`271`, `BR` `t=10`/`271`.

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x2A` (`42`) |
| Category Index | `13` |
| Stat Table | `D_800B94F4` (`0x800B94F4`) |
| Shop Description Line | `MIS.T[0x331]` line `42` |
| Initial Owned / Shop Stock | `0` / `1` (`D_800B70D4` / `D_800B7174`) |
| `CoreFit` Bucket | HW Biped |
| `CoreFit` Archives | `PA04.T`, `PA08.T`, `PA13.T`, `PA14.T`, `PA16.T`, `PA18.T`, `PA23.T`, `PA25.T`, `PA27.T`, `PA32.T`, `PA35.T`, `PA38.T` |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800B94F4`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).

---

## See also

- Previous (Legs): [LN-D-8000R](AC1-Part-LN-D-8000R)
- Next (Legs): [LB-4400](AC1-Part-LB-4400)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
