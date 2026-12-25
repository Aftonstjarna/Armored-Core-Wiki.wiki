> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · XCS-9900

# XCS-9900

Back Unit part (`MULTI MISSILE`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Back Units](AC1-Parts#back-units-34) |
| **Type** | `MULTI MISSILE` |
| **Firing Angle** | +16.9° pitch (`0.0°` barrel + `0xC0` override); splits into 8 sub-missiles |
| **Price** | 94,500 C |
| **Acquisition** | Initial Shop stock (`1` unit) |
| **Kaze Viability** | Compatible (does not affect `CoreFit` / `PA*.T`) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Firing Angle](#firing-angle-and-trajectory) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> Fires 2 multi-warhead missiles simultaneously.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `126`).*<sup>[&#91;1&#93;](#references)</sup>

This back unit occupies **both** back-weapon slots when equipped.

---

## Stats

| Stat | Value |
|---|---:|
| Name | `XCS-9900` |
| Type | `MULTI MISSILE` |
| Price | `94,500 C` |
| Weight | `1480` |
| Energy Drain | `310` |
| Radar Function | `NONE` |
| Weapon Lock | `STANDARD` |
| Attack Power | `980` |
| Number of Ammo | `20` |
| Ammo Type | `SOLID` |
| Ammo Price | `1125` |
| Range | `12000` |
| Maximum-Lock | `1` |
| Reload Time | `15` |

---

## Firing Angle and Trajectory

| Property | Value |
|---|---:|
| Missiles per Lock | `2 → 8 (1/side)` |
| Base Launch Pitch | `+16.9°` *(0.0° barrel + `+16.875°` `0xC0` override)* |
| Base Launch Yaw | `0.0°` |
| Random Spread (Pitch / Yaw) | `0.0° / 0.0°` |
| Target Lead at Launch | `1/4` of target relative angle (`m->rel >> 2`); launcher does not tilt with camera look |
| Unguided Coast | `1` tick (`+8`/tick gravity before homing) |
| Homing Turn Rate / Max Speed | `7.9°/t → 9.7°/t · 300 → 350` |
| Homing Duration / Lifetime | `120` / `160` ticks |
| Sub-Missile Split | Splits at tick `7` into `4` `kind 0` sub-missiles (`±39.4°` yaw, `+45.0°` pitch on 2 of 4; `50`/`60` ticks) |

The TMD barrel points level (`0.0°`), but `func_8007CD74` adds a hardcoded `+0xC0` (`+16.875°`) upward pitch override on launch. Each carrier splits at tick `7` into `4` `kind 0` sub-missiles offset `±39.4°` yaw and `+45.0°` pitch on 2 of the 4.

---

## Acquisition

- **Source:** Available in the Shop from the start of the campaign (`1` unit).
- **Price:** `94,500 C`.

---

## Kaze Viability

- **Status:** **Compatible** — does not affect `CoreFit` (`D_800BCFD8`) or `PA*.T` archive selection. Usable on any Kaze build ([XCA-00](AC1-Part-XCA-00) + [AN-K1](AC1-Part-AN-K1) + MW/HW Biped, or [XCH-01](AC1-Part-XCH-01) + [AN-K1](AC1-Part-AN-K1) + HW Biped).<sup>[&#91;3&#93;](#references)</sup>
- **Build note:** Occupies **both** back-weapon slots and adds `1480` weight / `310` energy drain; factor that into your MW/HW biped leg max weight (`3800`–`7100`).

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x7E` (`126`) |
| Category Index | `33` |
| Stat Table | `D_800BA3F4` (`0x800BA3F4`) |
| Shop Description Line | `MIS.T[0x331]` line `126` |
| Initial Owned / Shop Stock | `0` / `1` (`D_800B70D4` / `D_800B7174`) |
| Missile `WeaponRow` | `D_8008E610[6]` (`kind=3`, `delay=1`, `n=(1,1)`, `spreadX=0`, `spreadY=0`) |
| Missile `HomingKind` | `D_8009019C[3]` (`turn=90`, `speed=300`, `cone=1024`, `home_end=120`, `life=160`) |
| TMD Barrel Vector(s) | `(0, 0, 250)` (`PA00.T[0x8D]` slot `4`) |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800BA3F4`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).
4. Missile launch angles, spread, and homing physics in `FDAT_202.BIN` (`func_8007CD74`, `func_8007D068`, `func_80084314`, `D_8008E610`, `D_8009019C`) and weapon TMD muzzle attachment pairs in `GG/P0/PA00.T`–`GG/P3/PA71.T` (`func_80055A24`). See [Missile Firing Angles](AC1-Parts#missile-firing-angles-15).

---

## See also

- Previous (Back Unit): [WX-S800-GF](AC1-Part-WX-S800-GF)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
