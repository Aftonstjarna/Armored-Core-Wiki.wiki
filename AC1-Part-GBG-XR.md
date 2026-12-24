> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · GBG-XR

# GBG-XR

Generator part (`PULSE GENERATOR`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Generators](AC1-Parts#generators-7) |
| **Type** | `PULSE GENERATOR` |
| **Price** | 56,000 C |
| **Acquisition** | Hidden field pickup in [Destroy Plus Escapee](AC1-Mission-22-Destroy-Plus-Escapee) |
| **Kaze Viability** | Compatible (does not affect `CoreFit` / `PA*.T`) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> Custom-made unit having both power and capacity.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `67`).*<sup>[&#91;1&#93;](#references)</sup>

---

## Stats

| Stat | Value |
|---|---:|
| Name | `GBG-XR` |
| Type | `PULSE GENERATOR` |
| Price | `56,000 C` |
| Weight | `452` |
| Energy Output | `8207` |
| Maximum Charge | `48000` |
| Charge Redzone | `3250` |

---

## Acquisition

- **Source:** Hidden field pickup in [Destroy Plus Escapee](AC1-Mission-22-Destroy-Plus-Escapee) (Campaign Window `19–20`).
- **Location:** Located in the southeast starting shaft: move a short distance northeast (at your 1–2 when spawned, `485` units horizontally) into the vertical building shaft and drop straight down `2,500` units onto the intermediate floor/ledge separating the upper and lower shaft chambers. Coordinates: `(-7107, -3412, -3714)`.
- **Buyback / completion:** Once collected, the pickup no longer spawns on replay. Selling this part moves it into shop stock (buyback price `56,000 C`) and keeps its [completion percentage](AC1-Progression-and-Endings#completion-percentage) credit. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11).<sup>[&#91;2&#93;](#references)</sup>

---

## Kaze Viability

- **Status:** **Compatible** — does not affect `CoreFit` (`D_800BCFD8`) or `PA*.T` archive selection. Usable on any Kaze build ([XCA-00](AC1-Part-XCA-00) + [AN-K1](AC1-Part-AN-K1) + MW/HW Biped, or [XCH-01](AC1-Part-XCH-01) + [AN-K1](AC1-Part-AN-K1) + HW Biped).<sup>[&#91;3&#93;](#references)</sup>
- **Build note:** Adds `452` weight (counts toward total AC weight `wt` for booster speed cap) and supplies `8207` Energy Output.

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x43` (`67`) |
| Category Index | `6` |
| Stat Table | `D_800BAFCC` (`0x800BAFCC`) |
| Shop Description Line | `MIS.T[0x331]` line `67` |
| Initial Owned / Shop Stock | `0` / `0` (`D_800B70D4` / `D_800B7174`) |
| Hidden Pickup Event | `FDAT_048`, `cmd=7`, pos `(-7107, -3412, -3714)` |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800BAFCC`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).

---

## See also

- Previous (Generator): [GBG-10000](AC1-Part-GBG-10000)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets) — Full unlockables list
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
