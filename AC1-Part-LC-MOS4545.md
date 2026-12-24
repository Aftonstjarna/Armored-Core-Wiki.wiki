> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · LC-MOS4545

# LC-MOS4545

Legs part (`CATERPILLAR`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Legs](AC1-Parts#legs-24) |
| **Type** | `CATERPILLAR` |
| **Price** | 59,000 C |
| **Acquisition** | Shop unlock after 11 missions (`1` in stock) |
| **Kaze Viability** | Not eligible (0-frame startup) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> A dreadfully durable monster machine.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `60`).*<sup>[&#91;1&#93;](#references)</sup>

Tank legs (`LC-*`) include built-in boost propulsion and disable equipping a separate Booster unit. They use fixed tank acceleration and turning rules instead of biped walk-start animations.

---

## Stats

| Stat | Value |
|---|---:|
| Name | `LC-MOS4545` |
| Type | `CATERPILLAR` |
| Price | `59,000 C` |
| Weight | `3610` |
| Energy Drain | `2609` |
| Armor Point | `3990` |
| Def_Shell | `905` |
| Def_Energy | `753` |
| Max Weight | `7400` |
| Speed | `211` |
| Stability | `5101` |
| Jump Function | `NONE` |

---

## Acquisition

- **Source:** Campaign milestone shop unlock — added after completing **11 missions**.
- **Shop stock added:** `1` unit.
- **Price:** `59,000 C`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets#campaign-milestone-shop-unlocks-7).<sup>[&#91;2&#93;](#references)</sup>

---

## Kaze Viability

- **Status:** **Not eligible (0-frame startup)**.
- **Movement mode:** Tanks (`unk27A = 2`) use pure velocity-based movement (`func_80080DA0`) with empty walk root-motion tracks. They cannot trigger Kaze, and they do not suffer the `4–10` frame biped walk-start lock.<sup>[&#91;3&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x3C` (`60`) |
| Category Index | `31` |
| Stat Table | `D_800B94F4` (`0x800B94F4`) |
| Shop Description Line | `MIS.T[0x331]` line `60` |
| Initial Owned / Shop Stock | `0` / `0` (`D_800B70D4` / `D_800B7174`) |
| `CoreFit` Bucket | Tank |
| `CoreFit` Archives | `PA01.T`, `PA02.T`, `PA03.T`, `PA57.T`, `PA58.T`, `PA59.T`, `PA60.T`, `PA61.T`, `PA62.T`, `PA69.T`, `PA70.T`, `PA71.T` |
| Shop Unlock Condition | `count >= 11` (`+1` stock) |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800B94F4`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).

---

## See also

- Previous (Legs): [LC-HTP-AAA](AC1-Part-LC-HTP-AAA)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets) — Full unlockables list
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
