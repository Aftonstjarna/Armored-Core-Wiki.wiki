> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · WM-MVG404

# WM-MVG404

Back Unit part (`MISSILE`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Back Units](AC1-Parts#back-units-34) |
| **Type** | `MISSILE` |
| **Firing Angle** | +53.8° pitch, 0.0° yaw |
| **Price** | 31,000 C |
| **Acquisition** | Initial Shop stock (`2` units) |
| **Kaze Viability** | Compatible (does not affect `CoreFit` / `PA*.T`) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Firing Angle](#firing-angle-and-trajectory) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> Pod that fires single missiles.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `97`).*<sup>[&#91;1&#93;](#references)</sup>

---

## Stats

| Stat | Value |
|---|---:|
| Name | `WM-MVG404` |
| Type | `MISSILE` |
| Price | `31,000 C` |
| Weight | `620` |
| Energy Drain | `280` |
| Radar Function | `NONE` |
| Weapon Lock | `STANDARD` |
| Attack Power | `1560` |
| Number of Ammo | `24` |
| Ammo Type | `SOLID` |
| Ammo Price | `252` |
| Range | `10000` |
| Maximum-Lock | `1` |
| Reload Time | `10` |

---

## Firing Angle and Trajectory

| Property | Value |
|---|---:|
| Missiles per Lock | `1` |
| Base Launch Pitch | `+53.8°` |
| Base Launch Yaw | `0.0°` |
| Random Spread (Pitch / Yaw) | `±12.7° / ±25.4°` |
| Target Lead at Launch | `1/4` of target relative angle (`m->rel >> 2`); launcher does not tilt with camera look |
| Unguided Coast | `1` tick (`+8`/tick gravity before homing) |
| Homing Turn Rate / Max Speed | `8.8°/t · 320` |
| Homing Duration / Lifetime | `80` / `100` ticks |

Launches steeply upward (`+53.8°`) with random spread (`±12.7° / ±25.4°`), so salvos can clip low ceilings and curve over targets at close range.

---

## Acquisition

- **Source:** Available in the Shop from the start of the campaign (`2` units (dual-mountable)).
- **Price:** `31,000 C`.

---

## Kaze Viability

- **Status:** **Compatible** — does not affect `CoreFit` (`D_800BCFD8`) or `PA*.T` archive selection. Usable on any Kaze build ([XCA-00](AC1-Part-XCA-00) + [AN-K1](AC1-Part-AN-K1) + MW/HW Biped, or [XCH-01](AC1-Part-XCH-01) + [AN-K1](AC1-Part-AN-K1) + HW Biped).<sup>[&#91;3&#93;](#references)</sup>
- **Build note:** Adds `620` weight and `280` energy drain; check leg max weight and generator output when pairing with Kaze frames.

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x61` (`97`) |
| Category Index | `4` |
| Stat Table | `D_800BA3F4` (`0x800BA3F4`) |
| Shop Description Line | `MIS.T[0x331]` line `97` |
| Initial Owned / Shop Stock | `0` / `2` (`D_800B70D4` / `D_800B7174`) |
| Missile `WeaponRow` | `D_8008E610[1]` (`kind=1`, `delay=1`, `n=(1,0)`, `spreadX=288`, `spreadY=578`) |
| Missile `HomingKind` | `D_8009019C[1]` (`turn=100`, `speed=320`, `cone=1024`, `home_end=80`, `life=100`) |
| TMD Barrel Vector(s) | `(0, -127, 93)` (`PA00.T[0x70]` slot `4`) |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800BA3F4`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).
4. Missile launch angles, spread, and homing physics in `FDAT_202.BIN` (`func_8007CD74`, `func_8007D068`, `func_80084314`, `D_8008E610`, `D_8009019C`) and weapon TMD muzzle attachment pairs in `GG/P0/PA00.T`–`GG/P3/PA71.T` (`func_80055A24`). See [Missile Firing Angles](AC1-Parts#missile-firing-angles-15).

---

## See also

- Previous (Back Unit): [WM-S60/6](AC1-Part-WM-S60-6)
- Next (Back Unit): [WM-MVG802](AC1-Part-WM-MVG802)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
