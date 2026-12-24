> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · GPS-VVA

# GPS-VVA

Generator part (`PULSE GENERATOR`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Generators](AC1-Parts#generators-7) |
| **Type** | `PULSE GENERATOR` |
| **Price** | 19,500 C |
| **Acquisition** | Starting equipment (owned at campaign start) |
| **Kaze Viability** | Compatible (does not affect `CoreFit` / `PA*.T`) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> Low in both power and capacity. Wide red zone.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `61`).*<sup>[&#91;1&#93;](#references)</sup>

---

## Stats

| Stat | Value |
|---|---:|
| Name | `GPS-VVA` |
| Type | `PULSE GENERATOR` |
| Price | `19,500 C` |
| Weight | `308` |
| Energy Output | `4728` |
| Maximum Charge | `28000` |
| Charge Redzone | `7800` |

---

## Acquisition

- **Source:** Equipped as **starting gear** in the Garage at the start of a new campaign.
- **Buyback:** Not stocked in the Shop initially; selling it moves it into shop stock at `19,500 C`.

---

## Kaze Viability

- **Status:** **Compatible** — does not affect `CoreFit` (`D_800BCFD8`) or `PA*.T` archive selection. Usable on any Kaze build ([XCA-00](AC1-Part-XCA-00) + [AN-K1](AC1-Part-AN-K1) + MW/HW Biped, or [XCH-01](AC1-Part-XCH-01) + [AN-K1](AC1-Part-AN-K1) + HW Biped).<sup>[&#91;3&#93;](#references)</sup>
- **Build note:** Adds `308` weight (counts toward total AC weight `wt` for booster speed cap) and supplies `4728` Energy Output.

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x3D` (`61`) |
| Category Index | `0` |
| Stat Table | `D_800BAFCC` (`0x800BAFCC`) |
| Shop Description Line | `MIS.T[0x331]` line `61` |
| Initial Owned / Shop Stock | `1` / `0` (`D_800B70D4` / `D_800B7174`) |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800BAFCC`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).

---

## See also

- Next (Generator): [GPS-V6](AC1-Part-GPS-V6)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
