> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · XCH-01

# XCH-01

Core part (`CORE UNIT`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Cores](AC1-Parts#cores-3) |
| **Type** | `CORE UNIT` |
| **Price** | 72,000 C |
| **Acquisition** | Initial Shop stock (`1` unit) |
| **Kaze Viability** | **Eligible (HW bipeds only)** — `PA27.T` with `AN-K1`; MW biped loads `PA28.T` |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> Heavyweight core with an excellent shoulder load and heavy armor.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `12`).*<sup>[&#91;1&#93;](#references)</sup>

---

## Stats

| Stat | Value |
|---|---:|
| Name | `XCH-01` |
| Type | `CORE UNIT` |
| Price | `72,000 C` |
| Weight | `1384` |
| Energy Drain | `873` |
| Armor Point | `3015` |
| Def_Shell | `615` |
| Def_Energy | `543` |
| Max Weight | `3600` |
| Anti-Missile Response | `48` |
| Anti-Missile Angle | `32` |
| Extension Slots | `12` |

---

## Acquisition

- **Source:** Available in the Shop from the start of the campaign (`1` unit).
- **Price:** `72,000 C`.

---

## Kaze Viability

- **Status:** **Eligible — HW Bipeds only** (`PA27.T`).
- **`CoreFit` (`D_800BCFD8`):** Core ID `2` triggers Kaze on **`PA27.T`** when paired with [AN-K1](AC1-Part-AN-K1) and any HW Biped (`LN-3001`, `LN-SSVR`, `LN-3001C`, `LNKS-1B46J`), giving `t=1` startup and Frame-2 launch speed **`4788`**.<sup>[&#91;3&#93;](#references)</sup>
- **MW biped warning:** Pairing `XCH-01` + [AN-K1](AC1-Part-AN-K1) with an MW Biped loads **`PA28.T`**, which uses clean normal MW walk-start data (`t=8`, `192` BR speed) and **cannot trigger Kaze**.
- **Build budget:** Supports up to **`12`** optional-part slots and **`3600`** core max weight.

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x0C` (`12`) |
| Category Index | `2` |
| Stat Table | `D_800B944C` (`0x800B944C`) |
| Shop Description Line | `MIS.T[0x331]` line `12` |
| Initial Owned / Shop Stock | `0` / `1` (`D_800B70D4` / `D_800B7174`) |
| `CoreFit` Archives | `PA22.T`, `PA23.T`, `PA24.T`, `PA25.T`, `PA26.T`, `PA27.T`, `PA28.T`, `PA29.T`, `PA30.T`, `PA37.T`, `PA38.T`, `PA39.T`, `PA41.T`, `PA46.T`, `PA47.T`, `PA54.T`, `PA55.T`, `PA56.T`, `PA60.T`, `PA61.T`, `PA62.T`, `PA65.T`, `PA68.T`, `PA71.T` |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800B944C`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).

---

## See also

- Previous (Core): [XCL-01](AC1-Part-XCL-01)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
