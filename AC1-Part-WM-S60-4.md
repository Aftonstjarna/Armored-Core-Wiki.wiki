> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · WM-S60/4

# WM-S60/4

Back Unit part (`SMALL MISSILE`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Back Units](AC1-Parts#back-units-34) |
| **Type** | `SMALL MISSILE` |
| **Firing Angle** | +45.5° pitch, 0.0° yaw |
| **Price** | 28,800 C |
| **Acquisition** | Hidden field pickup in [Secret Factory Recon](AC1-Mission-17-Secret-Factory-Recon) |
| **Kaze Viability** | Compatible (does not affect `CoreFit` / `PA*.T`) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Firing Angle](#firing-angle-and-trajectory) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> Fires up to 4 small missiles at once.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `95`).*<sup>[&#91;1&#93;](#references)</sup>

---

## Stats

| Stat | Value |
|---|---:|
| Name | `WM-S60/4` |
| Type | `SMALL MISSILE` |
| Price | `28,800 C` |
| Weight | `520` |
| Energy Drain | `349` |
| Radar Function | `NONE` |
| Weapon Lock | `STANDARD` |
| Attack Power | `830` |
| Number of Ammo | `60` |
| Ammo Type | `SOLID` |
| Ammo Price | `130` |
| Range | `9000` |
| Maximum-Lock | `4` |
| Reload Time | `10` |

---

## Firing Angle and Trajectory

| Property | Value |
|---|---:|
| Missiles per Lock | `1` |
| Base Launch Pitch | `+45.5°` |
| Base Launch Yaw | `0.0°` |
| Random Spread (Pitch / Yaw) | `±13.2° / ±26.4°` |
| Target Lead at Launch | `1/4` of target relative angle (`m->rel >> 2`); launcher does not tilt with camera look |
| Unguided Coast | `1` tick (`+8`/tick gravity before homing) |
| Homing Turn Rate / Max Speed | `9.7°/t · 350` |
| Homing Duration / Lifetime | `50` / `60` ticks |

Launches diagonally upward (`+45.5°`) with random spread (`±13.2° / ±26.4°`), trading some overhead clearance for a shallower arc than the `+54°` and `+90°` pods.

---

## Acquisition

- **Source:** Hidden field pickup in [Secret Factory Recon](AC1-Mission-17-Secret-Factory-Recon) (Campaign Window `16`).
- **Location:** Located in the far southwest section of the snowy plain outside the base perimeter: from the high drop-in spawn, head west-southwest (at your 11 when spawned, ~`19,240` units) and descend `4,775` units to the snowfield. Inside a lone destructible snow-dusted gray metal crate (`1,000 HP`) with `WM-S60/4` stenciled in red lettering on its side, west-northwest of the nearby outer enemy emplacements. Press Activate against the crate to collect the part through its wall, or destroy it to uncover the part sitting inside. Coordinates: `(-15307, -625, -14663)`.
- **Buyback / completion:** Once collected, the pickup no longer spawns on replay. Selling this part moves it into shop stock (buyback price `28,800 C`) and keeps its [completion percentage](AC1-Progression-and-Endings#completion-percentage) credit. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11).<sup>[&#91;2&#93;](#references)</sup>

---

## Kaze Viability

- **Status:** **Compatible** — does not affect `CoreFit` (`D_800BCFD8`) or `PA*.T` archive selection. Usable on any Kaze build ([XCA-00](AC1-Part-XCA-00) + [AN-K1](AC1-Part-AN-K1) + MW/HW Biped, or [XCH-01](AC1-Part-XCH-01) + [AN-K1](AC1-Part-AN-K1) + HW Biped).<sup>[&#91;3&#93;](#references)</sup>
- **Build note:** Adds `520` weight and `349` energy drain; check leg max weight and generator output when pairing with Kaze frames.

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x5F` (`95`) |
| Category Index | `2` |
| Stat Table | `D_800BA3F4` (`0x800BA3F4`) |
| Shop Description Line | `MIS.T[0x331]` line `95` |
| Initial Owned / Shop Stock | `0` / `0` (`D_800B70D4` / `D_800B7174`) |
| Hidden Pickup Event | `FDAT_012`, `cmd=7`, pos `(-15307, -625, -14663)` |
| Missile `WeaponRow` | `D_8008E610[0]` (`kind=0`, `delay=1`, `n=(1,0)`, `spreadX=300`, `spreadY=600`) |
| Missile `HomingKind` | `D_8009019C[0]` (`turn=110`, `speed=350`, `cone=1024`, `home_end=50`, `life=60`) |
| TMD Barrel Vector(s) | `(0, -112, 110)` (`PA00.T[0x6E]` slot `4`) |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800BA3F4`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).
4. Missile launch angles, spread, and homing physics in `FDAT_202.BIN` (`func_8007CD74`, `func_8007D068`, `func_80084314`, `D_8008E610`, `D_8009019C`) and weapon TMD muzzle attachment pairs in `GG/P0/PA00.T`–`GG/P3/PA71.T` (`func_80055A24`). See [Missile Firing Angles](AC1-Parts#missile-firing-angles-15).

---

## See also

- Previous (Back Unit): [WM-S40/2](AC1-Part-WM-S40-2)
- Next (Back Unit): [WM-S60/6](AC1-Part-WM-S60-6)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets) — Full unlockables list
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
