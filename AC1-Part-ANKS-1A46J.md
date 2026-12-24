> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · ANKS-1A46J

# ANKS-1A46J

Arms part (`ARM UNIT`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Arms](AC1-Parts#arms-16) |
| **Type** | `ARM UNIT` |
| **Price** | 42,100 C |
| **Acquisition** | Initial Shop stock (`1` unit) |
| **Kaze Viability** | Not eligible (Heavy Arms bucket) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> Offers the maximum AP but interferes with some parts.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `18`).*<sup>[&#91;1&#93;](#references)</sup>

---

## Stats

| Stat | Value |
|---|---:|
| Name | `ANKS-1A46J` |
| Type | `ARM UNIT` |
| Price | `42,100 C` |
| Weight | `2120` |
| Energy Drain | `1415` |
| Armor Point | `1990` |
| Def_Shell | `679` |
| Def_Energy | `496` |

---

## Acquisition

- **Source:** Available in the Shop from the start of the campaign (`1` unit).
- **Price:** `42,100 C`.

---

## Kaze Viability

- **Status:** **Not eligible**.
- **`CoreFit` (`D_800BCFD8`):** Grouped in the **Heavy Arms** bucket (`AN-3001`, `ANKS-1A46J`). All Heavy Arms load clean walk-start profiles and cannot trigger Kaze.<sup>[&#91;3&#93;](#references)</sup>
- **Animation quirk:** Pairing Heavy Arms with [XCH-01](AC1-Part-XCH-01) and Reverse-Joint legs loads `PA55.T`, whose `mode 0x03` (`FL`) clip has a negated X sign (`x = -124, -249`) that makes Forward-Left walking step Forward-Right.
- **Swap for Kaze:** Replace with [AN-K1](AC1-Part-AN-K1) on a Kaze-eligible core and biped leg set.

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x12` (`18`) |
| Category Index | `5` |
| Stat Table | `D_800B9DF4` (`0x800B9DF4`) |
| Shop Description Line | `MIS.T[0x331]` line `18` |
| Initial Owned / Shop Stock | `0` / `1` (`D_800B70D4` / `D_800B7174`) |
| `CoreFit` Bucket | Heavy Arms |
| `CoreFit` Archives | `PA02.T`, `PA04.T`, `PA10.T`, `PA12.T`, `PA14.T`, `PA20.T`, `PA21.T`, `PA23.T`, `PA29.T`, `PA30.T`, `PA42.T`, `PA44.T`, `PA46.T`, `PA49.T`, `PA52.T`, `PA55.T`, `PA58.T`, `PA61.T` |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800B9DF4`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).

---

## See also

- Previous (Arms): [AN-3001](AC1-Part-AN-3001)
- Next (Arms): [AN-863-B](AC1-Part-AN-863-B)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
