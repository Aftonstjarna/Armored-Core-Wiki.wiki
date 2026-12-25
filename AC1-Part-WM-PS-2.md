> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · WM-PS-2

# WM-PS-2

Back Unit part (`TRIPLE MISSILE`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Back Units](AC1-Parts#back-units-34) |
| **Type** | `TRIPLE MISSILE` |
| **Firing Angle** | +46.3° / +65.1° / +78.9° pitch fan, 0.0° / 0.0° / 0.0° yaw |
| **Price** | 66,700 C |
| **Acquisition** | Initial Shop stock (`2` units) |
| **Kaze Viability** | Compatible (does not affect `CoreFit` / `PA*.T`) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Firing Angle](#firing-angle-and-trajectory) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> Fires 3 up-curving indirect attack missiles.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `104`).*<sup>[&#91;1&#93;](#references)</sup>

---

## Stats

| Stat | Value |
|---|---:|
| Name | `WM-PS-2` |
| Type | `TRIPLE MISSILE` |
| Price | `66,700 C` |
| Weight | `1125` |
| Energy Drain | `360` |
| Radar Function | `NONE` |
| Weapon Lock | `STANDARD` |
| Attack Power | `830` |
| Number of Ammo | `90` |
| Ammo Type | `SOLID` |
| Ammo Price | `130` |
| Range | `9000` |
| Maximum-Lock | `1` |
| Reload Time | `10` |

---

## Firing Angle and Trajectory

| Property | Value |
|---|---:|
| Missiles per Lock | `3` |
| Base Launch Pitch | `+46.3° / +65.1° / +78.9°` |
| Base Launch Yaw | `0.0° / 0.0° / 0.0°` |
| Random Spread (Pitch / Yaw) | `0.0° / 0.0°` |
| Target Lead at Launch | `1/4` of target relative angle (`m->rel >> 2`); launcher does not tilt with camera look |
| Unguided Coast | `1` tick (`+8`/tick gravity before homing) |
| Homing Turn Rate / Max Speed | `9.7°/t · 350` |
| Homing Duration / Lifetime | `50` / `60` ticks |

Fires three missiles per lock in a vertical fan (`+46.3°`, `+65.1°`, `+78.9°`) with zero random spread. The upper tubes easily hit low ceilings and overshoot targets at close range.

---

## Acquisition

- **Source:** Available in the Shop from the start of the campaign (`2` units (dual-mountable)).
- **Price:** `66,700 C`.

---

## Kaze Viability

- **Status:** **Compatible** — does not affect `CoreFit` (`D_800BCFD8`) or `PA*.T` archive selection. Usable on any Kaze build ([XCA-00](AC1-Part-XCA-00) + [AN-K1](AC1-Part-AN-K1) + MW/HW Biped, or [XCH-01](AC1-Part-XCH-01) + [AN-K1](AC1-Part-AN-K1) + HW Biped).<sup>[&#91;3&#93;](#references)</sup>
- **Build note:** Adds `1125` weight and `360` energy drain; check leg max weight and generator output when pairing with Kaze frames.

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x68` (`104`) |
| Category Index | `11` |
| Stat Table | `D_800BA3F4` (`0x800BA3F4`) |
| Shop Description Line | `MIS.T[0x331]` line `104` |
| Initial Owned / Shop Stock | `0` / `2` (`D_800B70D4` / `D_800B7174`) |
| Missile `WeaponRow` | `D_8008E610[8]` (`kind=0`, `delay=1`, `n=(3,0)`, `spreadX=0`, `spreadY=0`) |
| Missile `HomingKind` | `D_8009019C[0]` (`turn=110`, `speed=350`, `cone=1024`, `home_end=50`, `life=60`) |
| TMD Barrel Vector(s) | `(0, -114, 109)`, `(0, -136, 63)`, `(0, -148, 29)` (`PA00.T[0x77]` slot `4`) |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800BA3F4`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).
4. Missile launch angles, spread, and homing physics in `FDAT_202.BIN` (`func_8007CD74`, `func_8007D068`, `func_80084314`, `D_8008E610`, `D_8009019C`) and weapon TMD muzzle attachment pairs in `GG/P0/PA00.T`–`GG/P3/PA71.T` (`func_80055A24`). See [Missile Firing Angles](AC1-Parts#missile-firing-angles-15).

---

## See also

- Previous (Back Unit): [WM-P4001](AC1-Part-WM-P4001)
- Next (Back Unit): [WR-S50](AC1-Part-WR-S50)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
