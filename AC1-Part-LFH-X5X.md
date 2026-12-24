> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · LFH-X5X

# LFH-X5X

Legs part (`FOUR LEGS TYPE`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Legs](AC1-Parts#legs-24) |
| **Type** | `FOUR LEGS TYPE` |
| **Price** | 82,000 C |
| **Acquisition** | Shop unlock after 11 missions (`1` in stock) |
| **Kaze Viability** | Not eligible (0-frame startup) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> New four-leg type pushes the specs to the limit.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `55`).*<sup>[&#91;1&#93;](#references)</sup>

Quad legs (`LF*`) use velocity-based ground movement (`func_80080DA0`) with no biped walk-start animation delay.

---

## Stats

| Stat | Value |
|---|---:|
| Name | `LFH-X5X` |
| Type | `FOUR LEGS TYPE` |
| Price | `82,000 C` |
| Weight | `2880` |
| Energy Drain | `3584` |
| Armor Point | `3328` |
| Def_Shell | `497` |
| Def_Energy | `700` |
| Max Weight | `5000` |
| Speed | `442` |
| Stability | `1110` |
| Jump Function | `PROVIDED` |

---

## Acquisition

- **Source:** Campaign milestone shop unlock — added after completing **11 missions**.
- **Shop stock added:** `1` unit.
- **Price:** `82,000 C`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets#campaign-milestone-shop-unlocks-7).<sup>[&#91;2&#93;](#references)</sup>

---

## Kaze Viability

- **Status:** **Not eligible (0-frame startup)**.
- **Movement mode:** Quads (`unk27A = 1`) use pure velocity-based movement (`func_80080DA0`) with empty walk root-motion tracks. They do not get the Kaze `4788`/`4890` speed spike, and they already avoid the `4–10` frame biped walk-start lock natively.<sup>[&#91;3&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x37` (`55`) |
| Category Index | `26` |
| Stat Table | `D_800B94F4` (`0x800B94F4`) |
| Shop Description Line | `MIS.T[0x331]` line `55` |
| Initial Owned / Shop Stock | `0` / `0` (`D_800B70D4` / `D_800B7174`) |
| `CoreFit` Bucket | Quad |
| `CoreFit` Archives | `PA06.T`, `PA40.T`, `PA41.T`, `PA42.T`, `PA43.T`, `PA44.T`, `PA45.T`, `PA46.T`, `PA47.T`, `PA63.T`, `PA64.T`, `PA65.T` |
| Shop Unlock Condition | `count >= 11` (`+1` stock) |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800B94F4`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).

---

## See also

- Previous (Legs): [LF-DEX-1](AC1-Part-LF-DEX-1)
- Next (Legs): [LC-MOS18](AC1-Part-LC-MOS18)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets) — Full unlockables list
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
