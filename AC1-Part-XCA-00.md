> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · XCA-00

# XCA-00

Core part (`CORE UNIT`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Cores](AC1-Parts#cores-3) |
| **Type** | `CORE UNIT` |
| **Price** | 61,500 C |
| **Acquisition** | Starting equipment (owned at campaign start) |
| **Kaze Viability** | **Eligible** — Kaze on MW (`PA11.T`) and HW (`PA13.T`) bipeds with `AN-K1` |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> Standard core unit with average performance overall.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `10`).*<sup>[&#91;1&#93;](#references)</sup>

---

## Stats

| Stat | Value |
|---|---:|
| Name | `XCA-00` |
| Type | `CORE UNIT` |
| Price | `61,500 C` |
| Weight | `1103` |
| Energy Drain | `1046` |
| Armor Point | `2710` |
| Def_Shell | `530` |
| Def_Energy | `505` |
| Max Weight | `2770` |
| Anti-Missile Response | `48` |
| Anti-Missile Angle | `48` |
| Extension Slots | `8` |

---

## Acquisition

- **Source:** Equipped as **starting gear** in the Garage at the start of a new campaign.
- **Buyback:** Not stocked in the Shop initially; selling it moves it into shop stock at `61,500 C`.

---

## Kaze Viability

- **Status:** **Eligible** (`PA11.T`, `PA13.T`).
- **`CoreFit` (`D_800BCFD8`):** Core ID `0` selects `PA11.T` with [AN-K1](AC1-Part-AN-K1) and any MW Biped (`LN-1001`, `LN-1001-PX-0`, `LN-1001B`, `LN-502`, `LN-D-8000R`), and `PA13.T` with [AN-K1](AC1-Part-AN-K1) and any HW Biped (`LN-3001`, `LN-SSVR`, `LN-3001C`, `LNKS-1B46J`).
- **Trigger effect:** Pressing Back-Right + Boost from standing or stagger recovery triggers a `1`-frame startup (`t=1`) and Frame-2 boost launch speed of **`4890`** (`PA11.T`, MW) or **`4788`** (`PA13.T`, HW).<sup>[&#91;3&#93;](#references)</sup>
- **Build budget:** Supports up to **`8`** optional-part slots and **`2770`** core max weight.
- **Project Phantasma note:** In *Project Phantasma*, `XXA-S0` aliases to Core ID `0` (`XCA-00`) before the `CoreFit` lookup, inheriting the same `PA11.T` / `PA13.T` Kaze data.

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x0A` (`10`) |
| Category Index | `0` |
| Stat Table | `D_800B944C` (`0x800B944C`) |
| Shop Description Line | `MIS.T[0x331]` line `10` |
| Initial Owned / Shop Stock | `1` / `0` (`D_800B70D4` / `D_800B7174`) |
| `CoreFit` Archives | `PA00.T`, `PA01.T`, `PA02.T`, `PA03.T`, `PA04.T`, `PA05.T`, `PA06.T`, `PA08.T`, `PA09.T`, `PA10.T`, `PA11.T`, `PA12.T`, `PA13.T`, `PA31.T`, `PA32.T`, `PA33.T`, `PA42.T`, `PA43.T`, `PA48.T`, `PA49.T`, `PA50.T`, `PA63.T`, `PA66.T`, `PA69.T` |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800B944C`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).

---

## See also

- Next (Core): [XCL-01](AC1-Part-XCL-01)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
