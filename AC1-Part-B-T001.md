> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · B-T001

# B-T001

Booster part (`BOOST UNIT`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Boosters](AC1-Parts#boosters-6) |
| **Type** | `BOOST UNIT` |
| **Price** | 34,000 C |
| **Acquisition** | Hidden field pickup in [Guard Factory Entrance](AC1-Mission-18-Guard-Factory-Entrance) |
| **Kaze Viability** | Compatible (affects boost-skate cap `unk212` vs. Kaze launch speed) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> Achieves both enhanced power and low weight at the same time.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `89`).*<sup>[&#91;1&#93;](#references)</sup>

---

## Stats

| Stat | Value |
|---|---:|
| Name | `B-T001` |
| Type | `BOOST UNIT` |
| Price | `34,000 C` |
| Weight | `149` |
| Energy Drain | `30` |
| Boost Power | `17300` |
| Charge Drain | `4600` |

---

## Acquisition

- **Source:** Hidden field pickup in [Guard Factory Entrance](AC1-Mission-18-Guard-Factory-Entrance) (Campaign Window `16`).
- **Location:** Located in the northeast section of the snowy plain: turn northeast (at your 7–8 when spawned) and cross ~`18,300` units at roughly spawn elevation (`55` units higher). Inside a lone destructible snow-dusted dark gray metal crate (`1,000 HP`) with `B-T001` stenciled in dark lettering on its side, sitting on the open snowfield surrounded by snow ridges. Press Activate against the crate to collect the part through its wall, or destroy it to uncover the part sitting inside. Coordinates: `(14687, -625, 12772)`.
- **Buyback / completion:** Once collected, the pickup no longer spawns on replay. Selling this part moves it into shop stock (buyback price `34,000 C`) and keeps its [completion percentage](AC1-Progression-and-Endings#completion-percentage) credit. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11).<sup>[&#91;2&#93;](#references)</sup>

---

## Kaze Viability

- **Status:** **Compatible** — Boosters do not change `CoreFit` (`PA*.T`), so this booster works on any Kaze frame (`PA11.T`, `PA13.T`, `PA27.T`).<sup>[&#91;3&#93;](#references)</sup>
- **Boost-skate cap (`unk212`):** Computed in `func_8009C964` / `func_8007EAE8` as `int(min(64, max(1, (BoostPower / wt) * (48 / 2.625) * 1.2))) * 140`. With `Boost Power = 17300`:
  - Representative **MW Kaze** build (`wt = 7000`): `unk25E = 54`, cap `unk212 = 7560` — Kaze `4890` Frame-2 launch hits **65%** of top speed.
  - Representative **HW Kaze** build (`wt = 8500`): `unk25E = 44`, cap `unk212 = 6160` — Kaze `4788` Frame-2 launch hits **78%** of top speed.
- **Energy cost:** `Charge Drain = 4600` (`Weight = 149`, `Energy Drain = 30`).

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x59` (`89`) |
| Category Index | `2` |
| Stat Table | `D_800BABAC` (`0x800BABAC`) |
| Shop Description Line | `MIS.T[0x331]` line `89` |
| Initial Owned / Shop Stock | `0` / `0` (`D_800B70D4` / `D_800B7174`) |
| Hidden Pickup Event | `FDAT_080`, `cmd=7`, pos `(14687, -625, 12772)` |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800BABAC`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).

---

## See also

- Previous (Booster): [B-P350](AC1-Part-B-P350)
- Next (Booster): [B-T2](AC1-Part-B-T2)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets) — Full unlockables list
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
