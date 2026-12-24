> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · XCL-01

# XCL-01

Core part (`CORE UNIT`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Cores](AC1-Parts#cores-3) |
| **Type** | `CORE UNIT` |
| **Price** | 88,000 C |
| **Acquisition** | Initial Shop stock (`1` unit) |
| **Kaze Viability** | Not eligible (`PA18.T` / `PA19.T` use clean `mode 0x12` data) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> Electronic warfare core with many slots for special equipment.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `11`).*<sup>[&#91;1&#93;](#references)</sup>

---

## Stats

| Stat | Value |
|---|---:|
| Name | `XCL-01` |
| Type | `CORE UNIT` |
| Price | `88,000 C` |
| Weight | `885` |
| Energy Drain | `1380` |
| Armor Point | `2380` |
| Def_Shell | `492` |
| Def_Energy | `610` |
| Max Weight | `2450` |
| Anti-Missile Response | `48` |
| Anti-Missile Angle | `64` |
| Extension Slots | `16` |

---

## Acquisition

- **Source:** Available in the Shop from the start of the campaign (`1` unit).
- **Price:** `88,000 C`.

---

## Kaze Viability

- **Status:** **Not eligible**.
- **`CoreFit` (`D_800BCFD8`):** Core ID `1` loads `PA18.T` (HW Biped) and `PA19.T` (MW Biped) when paired with [AN-K1](AC1-Part-AN-K1). Both archives have clean `mode 0x12` (`BR_start`) keyframes and cannot trigger Kaze.<sup>[&#91;3&#93;](#references)</sup>
- **Alternative:** Use [XCA-00](AC1-Part-XCA-00) (MW or HW Bipeds) or [XCH-01](AC1-Part-XCH-01) (HW Bipeds only) for Kaze stagger-breaks.

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x0B` (`11`) |
| Category Index | `1` |
| Stat Table | `D_800B944C` (`0x800B944C`) |
| Shop Description Line | `MIS.T[0x331]` line `11` |
| Initial Owned / Shop Stock | `0` / `1` (`D_800B70D4` / `D_800B7174`) |
| `CoreFit` Archives | `PA07.T`, `PA14.T`, `PA15.T`, `PA16.T`, `PA17.T`, `PA18.T`, `PA19.T`, `PA20.T`, `PA21.T`, `PA34.T`, `PA35.T`, `PA36.T`, `PA40.T`, `PA44.T`, `PA45.T`, `PA51.T`, `PA52.T`, `PA53.T`, `PA57.T`, `PA58.T`, `PA59.T`, `PA64.T`, `PA67.T`, `PA70.T` |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800B944C`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).

---

## See also

- Previous (Core): [XCA-00](AC1-Part-XCA-00)
- Next (Core): [XCH-01](AC1-Part-XCH-01)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
