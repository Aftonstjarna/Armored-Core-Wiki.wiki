> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · AN-K1

# AN-K1

Arms part (`ARM UNIT`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Arms](AC1-Parts#arms-16) |
| **Type** | `ARM UNIT` |
| **Price** | 49,000 C |
| **Acquisition** | Initial Shop stock (`1` unit) |
| **Kaze Viability** | Required — Eligible (`PA11.T`, `PA13.T`, `PA27.T`) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> Reduced-weight arm units with full AP and shields.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `15`).*<sup>[&#91;1&#93;](#references)</sup>

---

## Stats

| Stat | Value |
|---|---:|
| Name | `AN-K1` |
| Type | `ARM UNIT` |
| Price | `49,000 C` |
| Weight | `905` |
| Energy Drain | `930` |
| Armor Point | `1790` |
| Def_Shell | `339` |
| Def_Energy | `402` |

---

## Acquisition

- **Source:** Available in the Shop from the start of the campaign (`1` unit).
- **Price:** `49,000 C`.

---

## Kaze Viability

- **Status:** **Required** (`PA11.T`, `PA13.T`, `PA27.T`).
- **`CoreFit` (`D_800BCFD8`):** `AN-K1` sits in its own dedicated arm bucket (`[2]`). Every single Kaze-eligible frame in AC1 requires `AN-K1`.
- **Eligible pairings:**
  - [XCA-00](AC1-Part-XCA-00) + MW Biped → **`PA11.T`** (`t=1`, `4890` BR launch speed).
  - [XCA-00](AC1-Part-XCA-00) + HW Biped → **`PA13.T`** (`t=1`, `4788` BR launch speed).
  - [XCH-01](AC1-Part-XCH-01) + HW Biped → **`PA27.T`** (`t=1`, `4788` BR launch speed).
- **Non-Kaze pairings:** `AN-K1` with [XCL-01](AC1-Part-XCL-01), `XCH-01` + MW Biped (`PA28.T`), LW Bipeds, Reverse-Joints, Quads, or Tanks does not trigger Kaze.<sup>[&#91;3&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x0F` (`15`) |
| Category Index | `2` |
| Stat Table | `D_800B9DF4` (`0x800B9DF4`) |
| Shop Description Line | `MIS.T[0x331]` line `15` |
| Initial Owned / Shop Stock | `0` / `1` (`D_800B70D4` / `D_800B7174`) |
| `CoreFit` Bucket | Dedicated `AN-K1` bucket |
| `CoreFit` Archives | `PA03.T`, `PA05.T`, `PA11.T`, `PA13.T`, `PA15.T`, `PA18.T`, `PA19.T`, `PA24.T`, `PA27.T`, `PA28.T`, `PA43.T`, `PA45.T`, `PA47.T`, `PA50.T`, `PA53.T`, `PA56.T`, `PA59.T`, `PA62.T` |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800B9DF4`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).

---

## See also

- Previous (Arms): [AN-201](AC1-Part-AN-201)
- Next (Arms): [AN-D-7001](AC1-Part-AN-D-7001)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
