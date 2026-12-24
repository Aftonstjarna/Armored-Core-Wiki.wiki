> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · WG-FG99

# WG-FG99

Right Arm part (`FLAMETHROWER`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Right Arm Weapons](AC1-Parts#right-arm-weapons-15) |
| **Type** | `FLAMETHROWER` |
| **Price** | 58,300 C |
| **Acquisition** | Hidden field pickup in [Destroy Intruders](AC1-Mission-38-Destroy-Intruders) *(Murakumo)* |
| **Kaze Viability** | Compatible (does not affect `CoreFit` / `PA*.T`) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> Close-in combat gun shows off its true worth in hand-to-hand combat.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `136`).*<sup>[&#91;1&#93;](#references)</sup>

---

## Stats

| Stat | Value |
|---|---:|
| Name | `WG-FG99` |
| Type | `FLAMETHROWER` |
| Price | `58,300 C` |
| Weight | `352` |
| Energy Drain | `9` |
| Weapon Lock | `NONE` |
| Attack Power | `512` |
| Number of Ammo | `500` |
| Ammo Type | `SOLID` |
| Ammo Price | `41` |
| Range | `900` |
| Maximum-Lock | `1` |
| Reload Time | `1` |

---

## Acquisition

- **Source:** Hidden field pickup in [Destroy Intruders](AC1-Mission-38-Destroy-Intruders) *(Murakumo)* (Campaign Window `29–31`).
- **Location:** Located in the west side furnace bay: turn west (at your 9 when spawned, ~`3,435` units horizontally) from your starting position inside the blast furnace and drop down `1,250` units into the adjacent side bay. Inside a destructible low rectangular rusty-brown paneled crate (`1,000 HP`) with `WG-FG99` stenciled across its long side, flush against the far west wall. Press Activate against the crate to collect the part through its wall, or destroy it to uncover the part sitting inside. Coordinates: `(-3597, 2500, -10)`.
- **Buyback / completion:** Once collected, the pickup no longer spawns on replay. Selling this part moves it into shop stock (buyback price `58,300 C`) and keeps its [completion percentage](AC1-Progression-and-Endings#completion-percentage) credit. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11).<sup>[&#91;2&#93;](#references)</sup>

---

## Kaze Viability

- **Status:** **Compatible** — does not affect `CoreFit` (`D_800BCFD8`) or `PA*.T` archive selection. Usable on any Kaze build ([XCA-00](AC1-Part-XCA-00) + [AN-K1](AC1-Part-AN-K1) + MW/HW Biped, or [XCH-01](AC1-Part-XCH-01) + [AN-K1](AC1-Part-AN-K1) + HW Biped).<sup>[&#91;3&#93;](#references)</sup>
- **Build note:** Pairs directly with [AN-K1](AC1-Part-AN-K1) (a normal arm unit). Adds `352` weight and `9` energy drain to the Kaze frame budget.

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x88` (`136`) |
| Category Index | `9` |
| Stat Table | `D_800BA134` (`0x800BA134`) |
| Shop Description Line | `MIS.T[0x331]` line `136` |
| Initial Owned / Shop Stock | `0` / `0` (`D_800B70D4` / `D_800B7174`) |
| Hidden Pickup Event | `FDAT_050`, `cmd=7`, pos `(-3597, 2500, -10)` |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800BA134`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).

---

## See also

- Previous (Right Arm): [WG-HG512](AC1-Part-WG-HG512)
- Next (Right Arm): [WG-B2120](AC1-Part-WG-B2120)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets) — Full unlockables list
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
