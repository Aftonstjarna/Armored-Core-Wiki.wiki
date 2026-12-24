> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · LN-D-8000R

# LN-D-8000R

Legs part (`HUMANOID LEGS`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Legs](AC1-Parts#legs-24) |
| **Type** | `HUMANOID LEGS` |
| **Price** | 49,000 C |
| **Acquisition** | Shop unlock after 11 missions (`1` in stock) |
| **Kaze Viability** | Eligible with `XCA-00` + `AN-K1` (`PA11.T`) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> Humanoid legs with special anti-energy weapon armor.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `40`).*<sup>[&#91;1&#93;](#references)</sup>

---

## Stats

| Stat | Value |
|---|---:|
| Name | `LN-D-8000R` |
| Type | `HUMANOID LEGS` |
| Price | `49,000 C` |
| Weight | `2426` |
| Energy Drain | `2350` |
| Armor Point | `3532` |
| Def_Shell | `510` |
| Def_Energy | `656` |
| Max Weight | `4720` |
| Speed | `269` |
| Stability | `1200` |
| Jump Function | `PROVIDED` |

---

## Acquisition

- **Source:** Campaign milestone shop unlock — added after completing **11 missions**.
- **Shop stock added:** `1` unit.
- **Price:** `49,000 C`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets#campaign-milestone-shop-unlocks-7).<sup>[&#91;2&#93;](#references)</sup>

---

## Kaze Viability

- **Status:** **Eligible** (`PA11.T` only).
- **`CoreFit` (`D_800BCFD8`):** Classified as **MW Biped**. Pairing with [XCA-00](AC1-Part-XCA-00) + [AN-K1](AC1-Part-AN-K1) loads **`PA11.T`** (`t=1` startup, Frame-2 BR launch speed **`4890`** vs. normal MW `t=8`, `192`).<sup>[&#91;3&#93;](#references)</sup>
- **Core restriction:** Do **not** pair with [XCH-01](AC1-Part-XCH-01) (loads clean `PA28.T`) or [XCL-01](AC1-Part-XCL-01) (loads clean `PA19.T`).
- **Normal non-Kaze profile:** `F` `t=4`/`640`, `FL` `t=4`/`809`, `FR` `t=4`/`448`, `L` `t=4`/`1065`, `R` `t=4`/`256`, `B` `t=8`/`320`, `BL` `t=8`/`550`, `BR` `t=8`/`192`.

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x28` (`40`) |
| Category Index | `11` |
| Stat Table | `D_800B94F4` (`0x800B94F4`) |
| Shop Description Line | `MIS.T[0x331]` line `40` |
| Initial Owned / Shop Stock | `0` / `0` (`D_800B70D4` / `D_800B7174`) |
| `CoreFit` Bucket | MW Biped |
| `CoreFit` Archives | `PA00.T`, `PA07.T`, `PA10.T`, `PA11.T`, `PA19.T`, `PA20.T`, `PA22.T`, `PA28.T`, `PA29.T`, `PA31.T`, `PA34.T`, `PA37.T` |
| Shop Unlock Condition | `count >= 11` (`+1` stock) |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800B94F4`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).

---

## See also

- Previous (Legs): [LN-502](AC1-Part-LN-502)
- Next (Legs): [LNKS-1B46J](AC1-Part-LNKS-1B46J)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets) — Full unlockables list
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
