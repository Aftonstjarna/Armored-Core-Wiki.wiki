> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · LN-501

# LN-501

Legs part (`HUMANOID LEGS`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Legs](AC1-Parts#legs-24) |
| **Type** | `HUMANOID LEGS` |
| **Price** | 71,800 C |
| **Acquisition** | Initial Shop stock (`1` unit) |
| **Kaze Viability** | Not eligible (LW Biped) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> Has the shield performance and load capacity of a middleweight.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `33`).*<sup>[&#91;1&#93;](#references)</sup>

---

## Stats

| Stat | Value |
|---|---:|
| Name | `LN-501` |
| Type | `HUMANOID LEGS` |
| Price | `71,800 C` |
| Weight | `1675` |
| Energy Drain | `2910` |
| Armor Point | `2947` |
| Def_Shell | `508` |
| Def_Energy | `535` |
| Max Weight | `3990` |
| Speed | `451` |
| Stability | `854` |
| Jump Function | `PROVIDED` |

---

## Acquisition

- **Source:** Available in the Shop from the start of the campaign (`1` unit).
- **Price:** `71,800 C`.

---

## Kaze Viability

- **Status:** **Not eligible**.
- **`CoreFit` (`D_800BCFD8`):** Classified as **LW Biped** (`PA05`, `09`, `12`, `15`, `17`, `21`, `24`, `26`, `30`). No LW biped archive contains Kaze `mode 0x12` data.<sup>[&#91;3&#93;](#references)</sup>
- **Walk-start profile:** `F` `t=4`/`256`, `FL` `t=4`/`461`, `FR` `t=4`/`256`, `L` `t=4`/`576`, `R` `t=4`/`256`, `B` `t=8`/`384`, `BL` `t=4`/`692`, `BR` `t=8`/`90`.

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x21` (`33`) |
| Category Index | `4` |
| Stat Table | `D_800B94F4` (`0x800B94F4`) |
| Shop Description Line | `MIS.T[0x331]` line `33` |
| Initial Owned / Shop Stock | `0` / `1` (`D_800B70D4` / `D_800B7174`) |
| `CoreFit` Bucket | LW Biped |
| `CoreFit` Archives | `PA05.T`, `PA09.T`, `PA12.T`, `PA15.T`, `PA17.T`, `PA21.T`, `PA24.T`, `PA26.T`, `PA30.T`, `PA33.T`, `PA36.T`, `PA39.T` |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800B94F4`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).

---

## See also

- Previous (Legs): [LN-1001-PX-0](AC1-Part-LN-1001-PX-0)
- Next (Legs): [LN-SSVR](AC1-Part-LN-SSVR)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
