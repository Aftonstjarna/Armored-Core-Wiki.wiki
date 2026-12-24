> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · AN-201

# AN-201

Arms part (`ARM UNIT`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Arms](AC1-Parts#arms-16) |
| **Type** | `ARM UNIT` |
| **Price** | 15,300 C |
| **Acquisition** | Starting equipment (owned at campaign start) |
| **Kaze Viability** | Not eligible (Standard Arms bucket) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> Low energy consumption version of the AN-101.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `14`).*<sup>[&#91;1&#93;](#references)</sup>

---

## Stats

| Stat | Value |
|---|---:|
| Name | `AN-201` |
| Type | `ARM UNIT` |
| Price | `15,300 C` |
| Weight | `1054` |
| Energy Drain | `877` |
| Armor Point | `1635` |
| Def_Shell | `352` |
| Def_Energy | `334` |

---

## Acquisition

- **Source:** Equipped as **starting gear** in the Garage at the start of a new campaign.
- **Buyback:** Not stocked in the Shop initially; selling it moves it into shop stock at `15,300 C`.

---

## Kaze Viability

- **Status:** **Not eligible**.
- **`CoreFit` (`D_800BCFD8`):** Grouped in the **Standard Arms** bucket (`AN-101`, `AN-201`, `AN-D-7001`, `AN-863-B`, `AN-25`). All Standard Arms load clean walk-start profiles (`t=4–5` forward/side, `t=8–10` back, BR speed `90–271`) and cannot trigger Kaze.<sup>[&#91;3&#93;](#references)</sup>
- **Swap for Kaze:** Replace with [AN-K1](AC1-Part-AN-K1) on a Kaze-eligible core and biped leg set.

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x0E` (`14`) |
| Category Index | `1` |
| Stat Table | `D_800B9DF4` (`0x800B9DF4`) |
| Shop Description Line | `MIS.T[0x331]` line `14` |
| Initial Owned / Shop Stock | `1` / `0` (`D_800B70D4` / `D_800B7174`) |
| `CoreFit` Bucket | Standard Arms |
| `CoreFit` Archives | `PA00.T`, `PA01.T`, `PA06.T`, `PA07.T`, `PA08.T`, `PA09.T`, `PA16.T`, `PA17.T`, `PA22.T`, `PA25.T`, `PA26.T`, `PA40.T`, `PA41.T`, `PA48.T`, `PA51.T`, `PA54.T`, `PA57.T`, `PA60.T` |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800B9DF4`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).

---

## See also

- Previous (Arms): [AN-101](AC1-Part-AN-101)
- Next (Arms): [AN-K1](AC1-Part-AN-K1)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
