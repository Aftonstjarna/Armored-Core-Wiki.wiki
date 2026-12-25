> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · AW-30/3

# AW-30/3

Arms part (`DUAL MISSILE`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Arms](AC1-Parts#arms-16) |
| **Type** | `DUAL MISSILE` |
| **Firing Angle** | 0.0° straight forward (no spread) |
| **Price** | 56,400 C |
| **Acquisition** | Initial Shop stock (`1` unit) |
| **Kaze Viability** | Not eligible (Weapon Arms bucket) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Firing Angle](#firing-angle-and-trajectory) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> Fires 2 rounds of 3 small missiles for a total of 6 missiles.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `24`).*<sup>[&#91;1&#93;](#references)</sup>

This part is a **weapon arm** unit (`AW-*`), replacing both regular arms and both Right Arm / Left Arm weapon slots with an integrated dual weapon mount.

---

## Stats

| Stat | Value |
|---|---:|
| Name | `AW-30/3` |
| Type | `DUAL MISSILE` |
| Price | `56,400 C` |
| Weight | `480` |
| Energy Drain | `377` |
| Armor Point | `688` |
| Def_Shell | `0` |
| Def_Energy | `0` |
| Weapon Lock | `STANDARD` |
| Attack Power | `830` |
| Number of Ammo | `80` |
| Ammo Type | `SOLID` |
| Ammo Price | `130` |
| Range | `9000` |
| Maximum-Lock | `3` |
| Reload Time | `10` |

---

## Firing Angle and Trajectory

| Property | Value |
|---|---:|
| Missiles per Lock | `2 (1/arm)` |
| Base Launch Pitch | `0.0°` |
| Base Launch Yaw | `0.0°` |
| Random Spread (Pitch / Yaw) | `0.0° / 0.0°` |
| Target Lead at Launch | `1/4` of target relative angle (`m->rel >> 2`); launcher does not tilt with camera look |
| Unguided Coast | `1` tick (`+8`/tick gravity before homing) |
| Homing Turn Rate / Max Speed | `9.7°/t · 350` |
| Homing Duration / Lifetime | `50` / `60` ticks |

Launches straight forward (`0.0°` pitch and yaw) with zero random spread, making it the safest profile under low ceilings and at closer range.

---

## Acquisition

- **Source:** Available in the Shop from the start of the campaign (`1` unit).
- **Price:** `56,400 C`.

---

## Kaze Viability

- **Status:** **Not eligible**.
- **`CoreFit` (`D_800BCFD8`):** Grouped in the **Weapon Arms** bucket (`AW-*`), which uses `PA31.T`–`PA39.T` on bipeds (`t=4–5` startup, BR speed `192–576`). None of these archives have corrupted `mode 0x12` Kaze data.<sup>[&#91;3&#93;](#references)</sup>
- **Swap for Kaze:** Replace with [AN-K1](AC1-Part-AN-K1) plus separate Right Arm / Left Arm weapons.

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x18` (`24`) |
| Category Index | `11` |
| Stat Table | `D_800B9DF4` (`0x800B9DF4`) |
| Shop Description Line | `MIS.T[0x331]` line `24` |
| Initial Owned / Shop Stock | `0` / `1` (`D_800B70D4` / `D_800B7174`) |
| `CoreFit` Bucket | Weapon Arms (`AW-*`) |
| `CoreFit` Archives | `PA31.T`, `PA32.T`, `PA33.T`, `PA34.T`, `PA35.T`, `PA36.T`, `PA37.T`, `PA38.T`, `PA39.T`, `PA63.T`, `PA64.T`, `PA65.T`, `PA66.T`, `PA67.T`, `PA68.T`, `PA69.T`, `PA70.T`, `PA71.T` |
| Missile `WeaponRow` | `D_8008E610[2]` (`kind=0`, `delay=1`, `n=(1,1)`, `spreadX=0`, `spreadY=0`) |
| Missile `HomingKind` | `D_8009019C[0]` (`turn=110`, `speed=350`, `cone=1024`, `home_end=50`, `life=60`) |
| TMD Barrel Vector(s) | `(0, 0, 250)` (`PA31.T[0x63]` slot `19`) |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800B9DF4`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).
4. Missile launch angles, spread, and homing physics in `FDAT_202.BIN` (`func_8007CD74`, `func_8007D068`, `func_80084314`, `D_8008E610`, `D_8009019C`) and weapon TMD muzzle attachment pairs in `GG/P0/PA00.T`–`GG/P3/PA71.T` (`func_80055A24`). See [Missile Firing Angles](AC1-Parts#missile-firing-angles-15).

---

## See also

- Previous (Arms): [AW-RF105](AC1-Part-AW-RF105)
- Next (Arms): [AW-RF120](AC1-Part-AW-RF120)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
