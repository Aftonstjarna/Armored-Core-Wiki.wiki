> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · HD-GRY-NX

# HD-GRY-NX

Head part (`HEAD UNIT`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Heads](AC1-Parts#heads-10) |
| **Type** | `HEAD UNIT` |
| **Price** | 14,700 C |
| **Acquisition** | Starting equipment (owned at campaign start) |
| **Kaze Viability** | Compatible (does not affect `CoreFit` / `PA*.T`) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> Economy unit with good shields but no optional equipment.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `5`).*<sup>[&#91;1&#93;](#references)</sup>

---

## Stats

| Stat | Value |
|---|---:|
| Name | `HD-GRY-NX` |
| Type | `HEAD UNIT` |
| Price | `14,700 C` |
| Weight | `232` |
| Energy Drain | `218` |
| Armor Point | `1004` |
| Def_Shell | `194` |
| Def_Energy | `134` |
| Computer Type | `ROUGH` |
| Map Type | `NO MEMORY` |
| Noise Canceler | `NONE` |
| Bio Sensor | `NONE` |
| Radar Function | `NONE` |

---

## Acquisition

- **Source:** Equipped as **starting gear** in the Garage at the start of a new campaign.
- **Buyback:** Not stocked in the Shop initially; selling it moves it into shop stock at `14,700 C`.

---

## Kaze Viability

- **Status:** **Compatible** — does not affect `CoreFit` (`D_800BCFD8`) or `PA*.T` archive selection. Usable on any Kaze build ([XCA-00](AC1-Part-XCA-00) + [AN-K1](AC1-Part-AN-K1) + MW/HW Biped, or [XCH-01](AC1-Part-XCH-01) + [AN-K1](AC1-Part-AN-K1) + HW Biped).<sup>[&#91;3&#93;](#references)</sup>
- **Build note:** Adds `232` weight and `218` energy drain.

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x05` (`5`) |
| Category Index | `5` |
| Stat Table | `D_800B91F4` (`0x800B91F4`) |
| Shop Description Line | `MIS.T[0x331]` line `5` |
| Initial Owned / Shop Stock | `1` / `0` (`D_800B70D4` / `D_800B7174`) |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800B91F4`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).

---

## See also

- Previous (Head): [HD-D-9066](AC1-Part-HD-D-9066)
- Next (Head): [HD-06-RADAR](AC1-Part-HD-06-RADAR)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
