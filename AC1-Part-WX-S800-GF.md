> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · WX-S800-GF

# WX-S800-GF

Back Unit part (`DUAL MISSILE`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Back Units](AC1-Parts#back-units-34) |
| **Type** | `DUAL MISSILE` |
| **Firing Angle** | 0.0° / +19.9° / +36.3° pitch, 0.0° / 11.7° out / 30.7° out yaw |
| **Price** | 90,900 C |
| **Acquisition** | Hidden field pickup in [Retake Air Cleaner](AC1-Mission-40-Retake-Air-Cleaner) *(Murakumo)* |
| **Kaze Viability** | Compatible (does not affect `CoreFit` / `PA*.T`) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Firing Angle](#firing-angle-and-trajectory) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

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

## Firing Angle and Trajectory

| Property | Value |
|---|---:|
| Missiles per Lock | `6 (3/side)` |
| Base Launch Pitch | `0.0° / +19.9° / +36.3°` |
| Base Launch Yaw | `0.0° / 11.7° out / 30.7° out` |
| Random Spread (Pitch / Yaw) | `0.0° / 0.0°` |
| Target Lead at Launch | `1/4` of target relative angle (`m->rel >> 2`); launcher does not tilt with camera look |
| Unguided Coast | `1` tick (`+8`/tick gravity before homing) |
| Homing Turn Rate / Max Speed | `8.8°/t · 320` |
| Homing Duration / Lifetime | `80` / `100` ticks |

Fires 3 missiles per shoulder (`6` per lock) in a forward-to-outward fan (`0.0°`, `+19.9°`, `+36.3°` pitch; `0.0°`, `11.7°`, `30.7°` outward yaw) with zero random spread.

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
| Missile `WeaponRow` | `D_8008E610[3]` (`kind=1`, `delay=1`, `n=(3,3)`, `spreadX=0`, `spreadY=0`) |
| Missile `HomingKind` | `D_8009019C[1]` (`turn=100`, `speed=320`, `cone=1024`, `home_end=80`, `life=100`) |
| TMD Barrel Vector(s) | `(0, 0, 100)`, `(-19, -34, 92)`, `(-41, -59, 69)` (`PA00.T[0x8C]` slot `4`) |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800BA3F4`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).
4. Missile launch angles, spread, and homing physics in `FDAT_202.BIN` (`func_8007CD74`, `func_8007D068`, `func_80084314`, `D_8008E610`, `D_8009019C`) and weapon TMD muzzle attachment pairs in `GG/P0/PA00.T`–`GG/P3/PA71.T` (`func_80055A24`). See [Missile Firing Angles](AC1-Parts#missile-firing-angles-15).

---

## See also

- Previous (Back Unit): [WX-S800/2](AC1-Part-WX-S800-2)
- Next (Back Unit): [XCS-9900](AC1-Part-XCS-9900)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets) — Full unlockables list
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
