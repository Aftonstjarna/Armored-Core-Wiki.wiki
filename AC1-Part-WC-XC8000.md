> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · WC-XC8000

# WC-XC8000

Back Unit part (`LASER CANNON`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Back Units](AC1-Parts#back-units-34) |
| **Type** | `LASER CANNON` |
| **Price** | 78,700 C |
| **Acquisition** | Shop unlock after 21 missions (`2` in stock) |
| **Kaze Viability** | Compatible (does not affect `CoreFit` / `PA*.T`) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> Energy weapon. Fires laser rounds.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `115`).*<sup>[&#91;1&#93;](#references)</sup>

---

## Stats

| Stat | Value |
|---|---:|
| Name | `WC-XC8000` |
| Type | `LASER CANNON` |
| Price | `78,700 C` |
| Weight | `1110` |
| Energy Drain | `455` |
| Radar Function | `NONE` |
| Weapon Lock | `NARROW & DEEP` |
| Attack Power | `2065` |
| Number of Ammo | `50` |
| Ammo Type | `ENERGY` |
| Ammo Price | `0` |
| Range | `8500` |
| Maximum-Lock | `1` |
| Reload Time | `10` |

---

## Acquisition

- **Source:** Campaign milestone shop unlock — added after completing **21 missions**.
- **Shop stock added:** `2` units (dual-mountable).
- **Price:** `78,700 C`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets#campaign-milestone-shop-unlocks-7).<sup>[&#91;2&#93;](#references)</sup>

---

## Kaze Viability

- **Status:** **Compatible** — does not affect `CoreFit` (`D_800BCFD8`) or `PA*.T` archive selection. Usable on any Kaze build ([XCA-00](AC1-Part-XCA-00) + [AN-K1](AC1-Part-AN-K1) + MW/HW Biped, or [XCH-01](AC1-Part-XCH-01) + [AN-K1](AC1-Part-AN-K1) + HW Biped).<sup>[&#91;3&#93;](#references)</sup>
- **Build note:** Adds `1110` weight and `455` energy drain; check leg max weight and generator output when pairing with Kaze frames.

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x73` (`115`) |
| Category Index | `22` |
| Stat Table | `D_800BA3F4` (`0x800BA3F4`) |
| Shop Description Line | `MIS.T[0x331]` line `115` |
| Initial Owned / Shop Stock | `0` / `0` (`D_800B70D4` / `D_800B7174`) |
| Shop Unlock Condition | `count >= 21` (`+2` stock) |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800BA3F4`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).

---

## See also

- Previous (Back Unit): [WC-XP4000](AC1-Part-WC-XP4000)
- Next (Back Unit): [WC-01QL](AC1-Part-WC-01QL)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets) — Full unlockables list
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
