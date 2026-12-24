> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · AN-D-7001

# AN-D-7001

Arms part (`ARM UNIT`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Arms](AC1-Parts#arms-16) |
| **Type** | `ARM UNIT` |
| **Price** | 23,000 C |
| **Acquisition** | Initial Shop stock (`1` unit) |
| **Kaze Viability** | Not eligible (Standard Arms bucket) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> Average arm units with enhanced performance.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `16`).*<sup>[&#91;1&#93;](#references)</sup>

---

## Stats

| Stat | Value |
|---|---:|
| Name | `AN-D-7001` |
| Type | `ARM UNIT` |
| Price | `23,000 C` |
| Weight | `1445` |
| Energy Drain | `1512` |
| Armor Point | `1743` |
| Def_Shell | `306` |
| Def_Energy | `453` |

---

## Acquisition

- **Source:** Available in the Shop from the start of the campaign (`1` unit).
- **Price:** `23,000 C`.

---

## Kaze Viability

- **Status:** **Not eligible**.
- **`CoreFit` (`D_800BCFD8`):** Grouped in the **Standard Arms** bucket (`AN-101`, `AN-201`, `AN-D-7001`, `AN-863-B`, `AN-25`). All Standard Arms load clean walk-start profiles (`t=4–5` forward/side, `t=8–10` back, BR speed `90–271`) and cannot trigger Kaze.<sup>[&#91;3&#93;](#references)</sup>
- **Swap for Kaze:** Replace with [AN-K1](AC1-Part-AN-K1) on a Kaze-eligible core and biped leg set.

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x10` (`16`) |
| Category Index | `3` |
| Stat Table | `D_800B9DF4` (`0x800B9DF4`) |
| Shop Description Line | `MIS.T[0x331]` line `16` |
| Initial Owned / Shop Stock | `0` / `1` (`D_800B70D4` / `D_800B7174`) |
| `CoreFit` Bucket | Standard Arms |
| `CoreFit` Archives | `PA00.T`, `PA01.T`, `PA06.T`, `PA07.T`, `PA08.T`, `PA09.T`, `PA16.T`, `PA17.T`, `PA22.T`, `PA25.T`, `PA26.T`, `PA40.T`, `PA41.T`, `PA48.T`, `PA51.T`, `PA54.T`, `PA57.T`, `PA60.T` |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800B9DF4`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).

---

## See also

- Previous (Arms): [AN-K1](AC1-Part-AN-K1)
- Next (Arms): [AN-3001](AC1-Part-AN-3001)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
