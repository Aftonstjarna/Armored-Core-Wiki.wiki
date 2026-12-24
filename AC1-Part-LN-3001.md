> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · LN-3001

# LN-3001

Legs part (`HUMANOID LEGS`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Legs](AC1-Parts#legs-24) |
| **Type** | `HUMANOID LEGS` |
| **Price** | 52,200 C |
| **Acquisition** | Shop unlock after 11 missions (`1` in stock) |
| **Kaze Viability** | Eligible with `XCA-00` or `XCH-01` + `AN-K1` (`PA13.T`, `PA27.T`) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> Heavily armored humanoid legs with a high load capacity. Poor speed.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `31`).*<sup>[&#91;1&#93;](#references)</sup>

---

## Stats

| Stat | Value |
|---|---:|
| Name | `LN-3001` |
| Type | `HUMANOID LEGS` |
| Price | `52,200 C` |
| Weight | `3137` |
| Energy Drain | `2206` |
| Armor Point | `3703` |
| Def_Shell | `870` |
| Def_Energy | `594` |
| Max Weight | `6600` |
| Speed | `153` |
| Stability | `2518` |
| Jump Function | `PROVIDED` |

---

## Acquisition

- **Source:** Campaign milestone shop unlock — added after completing **11 missions**.
- **Shop stock added:** `1` unit.
- **Price:** `52,200 C`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets#campaign-milestone-shop-unlocks-7).<sup>[&#91;2&#93;](#references)</sup>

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
| Internal Slot ID | `0x1F` (`31`) |
| Category Index | `2` |
| Stat Table | `D_800B94F4` (`0x800B94F4`) |
| Shop Description Line | `MIS.T[0x331]` line `31` |
| Initial Owned / Shop Stock | `0` / `0` (`D_800B70D4` / `D_800B7174`) |
| `CoreFit` Bucket | HW Biped |
| `CoreFit` Archives | `PA04.T`, `PA08.T`, `PA13.T`, `PA14.T`, `PA16.T`, `PA18.T`, `PA23.T`, `PA25.T`, `PA27.T`, `PA32.T`, `PA35.T`, `PA38.T` |
| Shop Unlock Condition | `count >= 11` (`+1` stock) |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800B94F4`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).

---

## See also

- Previous (Legs): [LN-SSVT](AC1-Part-LN-SSVT)
- Next (Legs): [LN-1001-PX-0](AC1-Part-LN-1001-PX-0)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets) — Full unlockables list
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
