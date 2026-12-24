> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · HD-X1487

# HD-X1487

Head part (`HEAD UNIT`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Heads](AC1-Parts#heads-10) |
| **Type** | `HEAD UNIT` |
| **Price** | 19,000 C |
| **Acquisition** | Hidden field pickup in [Guard Freight Train](AC1-Mission-15-Guard-Freight-Train) |
| **Kaze Viability** | Compatible (does not affect `CoreFit` / `PA*.T`) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> Full range of sensors but without the auto-map function.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `2`).*<sup>[&#91;1&#93;](#references)</sup>

---

## Stats

| Stat | Value |
|---|---:|
| Name | `HD-X1487` |
| Type | `HEAD UNIT` |
| Price | `19,000 C` |
| Weight | `166` |
| Energy Drain | `420` |
| Armor Point | `975` |
| Def_Shell | `160` |
| Def_Energy | `185` |
| Computer Type | `ROUGH` |
| Map Type | `NO MEMORY` |
| Noise Canceler | `PROVIDED` |
| Bio Sensor | `PROVIDED` |
| Radar Function | `NONE` |

---

## Acquisition

- **Source:** Hidden field pickup in [Guard Freight Train](AC1-Mission-15-Guard-Freight-Train) (Campaign Window `12–14`).
- **Location:** Located in the southeast section of the depot yard: turn southeast (at your 4–5 when spawned), drop `1,377` units from the elevated starting platform to ground level, and cross ~`15,600` units diagonally across the yard. Inside a destructible gray corrugated metal shipping container (`10 HP`) — specifically the northern container of the southernmost pair in the column of four east–west gray containers, surrounded by other gray and rusty-brown containers. Press Activate against the container to collect the part through its wall, or destroy it to uncover the part sitting inside. Coordinates: `(3168, 0, -7645)`.
- **Buyback / completion:** Once collected, the pickup no longer spawns on replay. Selling this part moves it into shop stock (buyback price `19,000 C`) and keeps its [completion percentage](AC1-Progression-and-Endings#completion-percentage) credit. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11).<sup>[&#91;2&#93;](#references)</sup>

---

## Kaze Viability

- **Status:** **Compatible** — does not affect `CoreFit` (`D_800BCFD8`) or `PA*.T` archive selection. Usable on any Kaze build ([XCA-00](AC1-Part-XCA-00) + [AN-K1](AC1-Part-AN-K1) + MW/HW Biped, or [XCH-01](AC1-Part-XCH-01) + [AN-K1](AC1-Part-AN-K1) + HW Biped).<sup>[&#91;3&#93;](#references)</sup>
- **Build note:** Adds `166` weight and `420` energy drain.

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x02` (`2`) |
| Category Index | `2` |
| Stat Table | `D_800B91F4` (`0x800B91F4`) |
| Shop Description Line | `MIS.T[0x331]` line `2` |
| Initial Owned / Shop Stock | `0` / `0` (`D_800B70D4` / `D_800B7174`) |
| Hidden Pickup Event | `FDAT_016`, `cmd=7`, pos `(3168, 0, -7645)` |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800B91F4`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).

---

## See also

- Previous (Head): [HD-2002](AC1-Part-HD-2002)
- Next (Head): [HD-REDEYE](AC1-Part-HD-REDEYE)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets) — Full unlockables list
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
