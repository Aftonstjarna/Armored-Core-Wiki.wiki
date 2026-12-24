> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · WX-S800-GF

# WX-S800-GF

Back Unit part (`DUAL MISSILE`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Back Units](AC1-Parts#back-units-34) |
| **Type** | `DUAL MISSILE` |
| **Price** | 90,900 C |
| **Acquisition** | Hidden field pickup in [Retake Air Cleaner](AC1-Mission-40-Retake-Air-Cleaner) *(Murakumo)* |
| **Kaze Viability** | Compatible (does not affect `CoreFit` / `PA*.T`) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> Fires 6 missiles with 1 lock-on.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `125`).*<sup>[&#91;1&#93;](#references)</sup>

This back unit occupies **both** back-weapon slots when equipped.

---

## Stats

| Stat | Value |
|---|---:|
| Name | `WX-S800-GF` |
| Type | `DUAL MISSILE` |
| Price | `90,900 C` |
| Weight | `1110` |
| Energy Drain | `656` |
| Radar Function | `NONE` |
| Weapon Lock | `STANDARD` |
| Attack Power | `1120` |
| Number of Ammo | `60` |
| Ammo Type | `SOLID` |
| Ammo Price | `515` |
| Range | `11000` |
| Maximum-Lock | `1` |
| Reload Time | `10` |

---

## Acquisition

- **Source:** Hidden field pickup in [Retake Air Cleaner](AC1-Mission-40-Retake-Air-Cleaner) *(Murakumo)* (Campaign Window `32`).
- **Location:** Located in the east-central upper ventilation duct: head southwest from the entry corridor (at your 11 when spawned, ~`6,055` units horizontally), shoot out the destructible horizontal vent grates (`200 HP`) in the vertical shaft west of the duct, and boost up `1,250` units into the upper duct level. Sits in the open at the east dead end of the narrow upper duct stacked directly above the mid-level and lower ducts. Coordinates: `(6829, -3125, -2513)`.
- **Buyback / completion:** Once collected, the pickup no longer spawns on replay. Selling this part moves it into shop stock (buyback price `90,900 C`) and keeps its [completion percentage](AC1-Progression-and-Endings#completion-percentage) credit. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11).<sup>[&#91;2&#93;](#references)</sup>

---

## Kaze Viability

- **Status:** **Compatible** — does not affect `CoreFit` (`D_800BCFD8`) or `PA*.T` archive selection. Usable on any Kaze build ([XCA-00](AC1-Part-XCA-00) + [AN-K1](AC1-Part-AN-K1) + MW/HW Biped, or [XCH-01](AC1-Part-XCH-01) + [AN-K1](AC1-Part-AN-K1) + HW Biped).<sup>[&#91;3&#93;](#references)</sup>
- **Build note:** Occupies **both** back-weapon slots and adds `1110` weight / `656` energy drain; factor that into your MW/HW biped leg max weight (`3800`–`7100`).

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x7D` (`125`) |
| Category Index | `32` |
| Stat Table | `D_800BA3F4` (`0x800BA3F4`) |
| Shop Description Line | `MIS.T[0x331]` line `125` |
| Initial Owned / Shop Stock | `0` / `0` (`D_800B70D4` / `D_800B7174`) |
| Hidden Pickup Event | `FDAT_086`, `cmd=7`, pos `(6829, -3125, -2513)` |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800BA3F4`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).

---

## See also

- Previous (Back Unit): [WX-S800/2](AC1-Part-WX-S800-2)
- Next (Back Unit): [XCS-9900](AC1-Part-XCS-9900)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets) — Full unlockables list
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
