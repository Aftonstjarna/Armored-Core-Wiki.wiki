> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · WR-L24

# WR-L24

Back Unit part (`LARGE ROCKET`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Back Units](AC1-Parts#back-units-34) |
| **Type** | `LARGE ROCKET` |
| **Price** | 29,460 C |
| **Acquisition** | Hidden field pickup in [Eliminate Strikers](AC1-Mission-02-Eliminate-Strikers) |
| **Kaze Viability** | Compatible (does not affect `CoreFit` / `PA*.T`) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> This rocket has the greatest firepower of any single weapon.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `109`).*<sup>[&#91;1&#93;](#references)</sup>

---

## Stats

| Stat | Value |
|---|---:|
| Name | `WR-L24` |
| Type | `LARGE ROCKET` |
| Price | `29,460 C` |
| Weight | `805` |
| Energy Drain | `18` |
| Radar Function | `NONE` |
| Weapon Lock | `NONE` |
| Attack Power | `3980` |
| Number of Ammo | `24` |
| Ammo Type | `SOLID` |
| Ammo Price | `417` |
| Range | `17700` |
| Maximum-Lock | `0` |
| Reload Time | `16` |

---

## Acquisition

- **Source:** Hidden field pickup in [Eliminate Strikers](AC1-Mission-02-Eliminate-Strikers) (Campaign Window `1–3`).
- **Location:** Located at the far south end of Doan Bridge: turn around and head south (at your 6 when spawned, ~`1,123` units back at deck level), past three road barricades and three parked armored trucks at the starting end of the bridge. Sits in the open on the bridge deck. Coordinates: `(-11, -1625, -14423)`.
- **Buyback / completion:** Once collected, the pickup no longer spawns on replay. Selling this part moves it into shop stock (buyback price `29,460 C`) and keeps its [completion percentage](AC1-Progression-and-Endings#completion-percentage) credit. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11).<sup>[&#91;2&#93;](#references)</sup>

---

## Kaze Viability

- **Status:** **Compatible** — does not affect `CoreFit` (`D_800BCFD8`) or `PA*.T` archive selection. Usable on any Kaze build ([XCA-00](AC1-Part-XCA-00) + [AN-K1](AC1-Part-AN-K1) + MW/HW Biped, or [XCH-01](AC1-Part-XCH-01) + [AN-K1](AC1-Part-AN-K1) + HW Biped).<sup>[&#91;3&#93;](#references)</sup>
- **Build note:** Adds `805` weight and `18` energy drain; check leg max weight and generator output when pairing with Kaze frames.

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x6D` (`109`) |
| Category Index | `16` |
| Stat Table | `D_800BA3F4` (`0x800BA3F4`) |
| Shop Description Line | `MIS.T[0x331]` line `109` |
| Initial Owned / Shop Stock | `0` / `0` (`D_800B70D4` / `D_800B7174`) |
| Hidden Pickup Event | `FDAT_068`, `cmd=7`, pos `(-11, -1625, -14423)` |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800BA3F4`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).

---

## See also

- Previous (Back Unit): [WR-M70](AC1-Part-WR-M70)
- Next (Back Unit): [WC-CN35](AC1-Part-WC-CN35)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets) — Full unlockables list
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
