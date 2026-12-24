> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · LB-4303

# LB-4303

Legs part (`REVERSE JOINT`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Legs](AC1-Parts#legs-24) |
| **Type** | `REVERSE JOINT` |
| **Price** | 24,000 C |
| **Acquisition** | Initial Shop stock (`1` unit) |
| **Kaze Viability** | Not eligible (Reverse-Joint) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> Increased ground contact area for enhanced shock absorbing capacity.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `46`).*<sup>[&#91;1&#93;](#references)</sup>

Reverse-joint legs (`LB-*`) are classified in their own `CoreFit` leg bucket (`PA48.T`–`PA56.T`, `PA66.T`–`PA68.T`) separate from humanoid bipeds.

---

## Stats

| Stat | Value |
|---|---:|
| Name | `LB-4303` |
| Type | `REVERSE JOINT` |
| Price | `24,000 C` |
| Weight | `2647` |
| Energy Drain | `1585` |
| Armor Point | `3575` |
| Def_Shell | `643` |
| Def_Energy | `488` |
| Max Weight | `4180` |
| Speed | `291` |
| Stability | `2505` |
| Jump Function | `PROVIDED` |

---

## Acquisition

- **Source:** Available in the Shop from the start of the campaign (`1` unit).
- **Price:** `24,000 C`.

---

## Kaze Viability

- **Status:** **Not eligible**.
- **`CoreFit` (`D_800BCFD8`):** Classified as **Reverse-Joint** (`PA48`–`PA56`, `PA66`–`PA68`). Reverse-joints cannot trigger Kaze.<sup>[&#91;3&#93;](#references)</sup>
- **Walk-start profile:** `t=4` (`7` on `PA68`) forward/side (`0–499` speed); `t=4–8` back (`0–543` speed); `BR` `t=4–8` (`0–429` speed).

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x2E` (`46`) |
| Category Index | `17` |
| Stat Table | `D_800B94F4` (`0x800B94F4`) |
| Shop Description Line | `MIS.T[0x331]` line `46` |
| Initial Owned / Shop Stock | `0` / `1` (`D_800B70D4` / `D_800B7174`) |
| `CoreFit` Bucket | Reverse-Joint |
| `CoreFit` Archives | `PA48.T`, `PA49.T`, `PA50.T`, `PA51.T`, `PA52.T`, `PA53.T`, `PA54.T`, `PA55.T`, `PA56.T`, `PA66.T`, `PA67.T`, `PA68.T` |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800B94F4`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).

---

## See also

- Previous (Legs): [LB-4401](AC1-Part-LB-4401)
- Next (Legs): [LB-1000-P](AC1-Part-LB-1000-P)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
