> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · WM-L201

# WM-L201

Back Unit part (`LARGE MISSILE`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Back Units](AC1-Parts#back-units-34) |
| **Type** | `LARGE MISSILE` |
| **Firing Angle** | +45.0° pitch, 0.0° yaw (2-tick delay) |
| **Price** | 46,200 C |
| **Acquisition** | Shop unlock after 21 missions (`2` in stock) |
| **Kaze Viability** | Compatible (does not affect `CoreFit` / `PA*.T`) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Firing Angle](#firing-angle-and-trajectory) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> Powerful large missiles fired singly.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `99`).*<sup>[&#91;1&#93;](#references)</sup>

---

## Stats

| Stat | Value |
|---|---:|
| Name | `WM-L201` |
| Type | `LARGE MISSILE` |
| Price | `46,200 C` |
| Weight | `835` |
| Energy Drain | `180` |
| Radar Function | `NONE` |
| Weapon Lock | `STANDARD` |
| Attack Power | `4300` |
| Number of Ammo | `12` |
| Ammo Type | `SOLID` |
| Ammo Price | `897` |
| Range | `12500` |
| Maximum-Lock | `1` |
| Reload Time | `10` |

---

## Firing Angle and Trajectory

| Property | Value |
|---|---:|
| Missiles per Lock | `1` |
| Base Launch Pitch | `+45.0°` |
| Base Launch Yaw | `0.0°` |
| Random Spread (Pitch / Yaw) | `±11.3° / ±22.5°` |
| Target Lead at Launch | `1/4` of target relative angle (`m->rel >> 2`); launcher does not tilt with camera look |
| Unguided Coast | `2` ticks (`+8`/tick gravity before homing) |
| Homing Turn Rate / Max Speed | `7.9°/t · 300` |
| Homing Duration / Lifetime | `120` / `160` ticks |

Launches at `+45.0°` and coasts unguided for `2` ticks before homing engages (turning at `7.9°/tick`), giving it the widest early turn arc.

---

## Acquisition

- **Source:** Campaign milestone shop unlock — added after completing **21 missions**.
- **Shop stock added:** `2` units (dual-mountable).
- **Price:** `46,200 C`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets#campaign-milestone-shop-unlocks-7).<sup>[&#91;2&#93;](#references)</sup>

---

## Kaze Viability

- **Status:** **Compatible** — does not affect `CoreFit` (`D_800BCFD8`) or `PA*.T` archive selection. Usable on any Kaze build ([XCA-00](AC1-Part-XCA-00) + [AN-K1](AC1-Part-AN-K1) + MW/HW Biped, or [XCH-01](AC1-Part-XCH-01) + [AN-K1](AC1-Part-AN-K1) + HW Biped).<sup>[&#91;3&#93;](#references)</sup>
- **Build note:** Adds `835` weight and `180` energy drain; check leg max weight and generator output when pairing with Kaze frames.

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x63` (`99`) |
| Category Index | `6` |
| Stat Table | `D_800BA3F4` (`0x800BA3F4`) |
| Shop Description Line | `MIS.T[0x331]` line `99` |
| Initial Owned / Shop Stock | `0` / `0` (`D_800B70D4` / `D_800B7174`) |
| Shop Unlock Condition | `count >= 21` (`+2` stock) |
| Missile `WeaponRow` | `D_8008E610[4]` (`kind=2`, `delay=2`, `n=(1,0)`, `spreadX=256`, `spreadY=512`) |
| Missile `HomingKind` | `D_8009019C[2]` (`turn=90`, `speed=300`, `cone=1024`, `home_end=120`, `life=160`) |
| TMD Barrel Vector(s) | `(0, -111, 111)` (`PA00.T[0x72]` slot `4`) |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800BA3F4`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).
4. Missile launch angles, spread, and homing physics in `FDAT_202.BIN` (`func_8007CD74`, `func_8007D068`, `func_80084314`, `D_8008E610`, `D_8009019C`) and weapon TMD muzzle attachment pairs in `GG/P0/PA00.T`–`GG/P3/PA71.T` (`func_80055A24`). See [Missile Firing Angles](AC1-Parts#missile-firing-angles-15).

---

## See also

- Previous (Back Unit): [WM-MVG802](AC1-Part-WM-MVG802)
- Next (Back Unit): [WM-X201](AC1-Part-WM-X201)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets) — Full unlockables list
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
