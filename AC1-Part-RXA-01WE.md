> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · RXA-01WE

# RXA-01WE

Back Unit part (`RADAR`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Back Units](AC1-Parts#back-units-34) |
| **Type** | `RADAR` |
| **Price** | 12,100 C |
| **Acquisition** | Starting equipment (plus `1` extra unit in Shop) |
| **Kaze Viability** | Compatible (does not affect `CoreFit` / `PA*.T`) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> Old-style antenna but still holds up well in use.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `117`).*<sup>[&#91;1&#93;](#references)</sup>

When a back radar is equipped, it overrides the head unit's built-in radar function in `func_8009C964`.

---

## Stats

| Stat | Value |
|---|---:|
| Name | `RXA-01WE` |
| Type | `RADAR` |
| Price | `12,100 C` |
| Weight | `210` |
| Energy Drain | `243` |
| Radar Function | `PROVIDED` |
| Radar Range | `8650` |
| Radar Type | `STANDARD` |

---

## Acquisition

- **Source:** Equipped as **starting gear** in the Garage at the start of a new campaign.
- **Extra shop stock:** `1` additional unit is also available in the Shop from the start at `12,100 C`.

---

## Kaze Viability

- **Status:** **Compatible** — does not affect `CoreFit` (`D_800BCFD8`) or `PA*.T` archive selection. Usable on any Kaze build ([XCA-00](AC1-Part-XCA-00) + [AN-K1](AC1-Part-AN-K1) + MW/HW Biped, or [XCH-01](AC1-Part-XCH-01) + [AN-K1](AC1-Part-AN-K1) + HW Biped).<sup>[&#91;3&#93;](#references)</sup>
- **Build note:** Adds `210` weight and `243` energy drain; check leg max weight and generator output when pairing with Kaze frames.

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x75` (`117`) |
| Category Index | `24` |
| Stat Table | `D_800BA3F4` (`0x800BA3F4`) |
| Shop Description Line | `MIS.T[0x331]` line `117` |
| Initial Owned / Shop Stock | `1` / `1` (`D_800B70D4` / `D_800B7174`) |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800BA3F4`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).

---

## See also

- Previous (Back Unit): [WC-01QL](AC1-Part-WC-01QL)
- Next (Back Unit): [RZ-A0](AC1-Part-RZ-A0)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
