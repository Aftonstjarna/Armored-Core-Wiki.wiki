> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · WC-GN230

# WC-GN230

Back Unit part (`GRENADE LAUNCHER`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Back Units](AC1-Parts#back-units-34) |
| **Type** | `GRENADE LAUNCHER` |
| **Price** | 75,200 C |
| **Acquisition** | Initial Shop stock (`2` units) |
| **Kaze Viability** | Compatible (does not affect `CoreFit` / `PA*.T`) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> An AC's symbolic weapon that mows down enemies in a firestorm.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `113`).*<sup>[&#91;1&#93;](#references)</sup>

---

## Stats

| Stat | Value |
|---|---:|
| Name | `WC-GN230` |
| Type | `GRENADE LAUNCHER` |
| Price | `75,200 C` |
| Weight | `1230` |
| Energy Drain | `8` |
| Radar Function | `NONE` |
| Weapon Lock | `NARROW & DEEP` |
| Attack Power | `3520` |
| Number of Ammo | `15` |
| Ammo Type | `SOLID` |
| Ammo Price | `985` |
| Range | `12000` |
| Maximum-Lock | `1` |
| Reload Time | `32` |

---

## Acquisition

- **Source:** Available in the Shop from the start of the campaign (`2` units (dual-mountable)).
- **Price:** `75,200 C`.

---

## Kaze Viability

- **Status:** **Compatible** — does not affect `CoreFit` (`D_800BCFD8`) or `PA*.T` archive selection. Usable on any Kaze build ([XCA-00](AC1-Part-XCA-00) + [AN-K1](AC1-Part-AN-K1) + MW/HW Biped, or [XCH-01](AC1-Part-XCH-01) + [AN-K1](AC1-Part-AN-K1) + HW Biped).<sup>[&#91;3&#93;](#references)</sup>
- **Build note:** Adds `1230` weight and `8` energy drain; check leg max weight and generator output when pairing with Kaze frames.

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x71` (`113`) |
| Category Index | `20` |
| Stat Table | `D_800BA3F4` (`0x800BA3F4`) |
| Shop Description Line | `MIS.T[0x331]` line `113` |
| Initial Owned / Shop Stock | `0` / `2` (`D_800B70D4` / `D_800B7174`) |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800BA3F4`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).

---

## See also

- Previous (Back Unit): [WC-LN350](AC1-Part-WC-LN350)
- Next (Back Unit): [WC-XP4000](AC1-Part-WC-XP4000)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
