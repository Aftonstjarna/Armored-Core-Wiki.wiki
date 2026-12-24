> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · AW-GT2000

# AW-GT2000

Arms part (`GATLING GUN`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Arms](AC1-Parts#arms-16) |
| **Type** | `GATLING GUN` |
| **Price** | 48,600 C |
| **Acquisition** | Initial Shop stock (`1` unit) |
| **Kaze Viability** | Not eligible (Weapon Arms bucket) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> Dual Gatling guns can concentrate high-speed rounds at a single point.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `22`).*<sup>[&#91;1&#93;](#references)</sup>

This part is a **weapon arm** unit (`AW-*`), replacing both regular arms and both Right Arm / Left Arm weapon slots with an integrated dual weapon mount.

---

## Stats

| Stat | Value |
|---|---:|
| Name | `AW-GT2000` |
| Type | `GATLING GUN` |
| Price | `48,600 C` |
| Weight | `1415` |
| Energy Drain | `92` |
| Armor Point | `1132` |
| Def_Shell | `0` |
| Def_Energy | `0` |
| Weapon Lock | `SPECIAL` |
| Attack Power | `305` |
| Number of Ammo | `300` |
| Ammo Type | `SOLID` |
| Ammo Price | `62` |
| Range | `7800` |
| Maximum-Lock | `1` |
| Reload Time | `2` |

---

## Acquisition

- **Source:** Available in the Shop from the start of the campaign (`1` unit).
- **Price:** `48,600 C`.

---

## Kaze Viability

- **Status:** **Not eligible**.
- **`CoreFit` (`D_800BCFD8`):** Grouped in the **Weapon Arms** bucket (`AW-*`), which uses `PA31.T`–`PA39.T` on bipeds (`t=4–5` startup, BR speed `192–576`). None of these archives have corrupted `mode 0x12` Kaze data.<sup>[&#91;3&#93;](#references)</sup>
- **Swap for Kaze:** Replace with [AN-K1](AC1-Part-AN-K1) plus separate Right Arm / Left Arm weapons.

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x16` (`22`) |
| Category Index | `9` |
| Stat Table | `D_800B9DF4` (`0x800B9DF4`) |
| Shop Description Line | `MIS.T[0x331]` line `22` |
| Initial Owned / Shop Stock | `0` / `1` (`D_800B70D4` / `D_800B7174`) |
| `CoreFit` Bucket | Weapon Arms (`AW-*`) |
| `CoreFit` Archives | `PA31.T`, `PA32.T`, `PA33.T`, `PA34.T`, `PA35.T`, `PA36.T`, `PA37.T`, `PA38.T`, `PA39.T`, `PA63.T`, `PA64.T`, `PA65.T`, `PA66.T`, `PA67.T`, `PA68.T`, `PA69.T`, `PA70.T`, `PA71.T` |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800B9DF4`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).

---

## See also

- Previous (Arms): [AW-MG25/2](AC1-Part-AW-MG25-2)
- Next (Arms): [AW-RF105](AC1-Part-AW-RF105)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
