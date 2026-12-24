> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · WG-MG500

# WG-MG500

Right Arm part (`MACHINE GUN`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Right Arm Weapons](AC1-Parts#right-arm-weapons-15) |
| **Type** | `MACHINE GUN` |
| **Price** | 28,400 C |
| **Acquisition** | Initial Shop stock (`1` unit) |
| **Kaze Viability** | Compatible (does not affect `CoreFit` / `PA*.T`) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> Enhanced version of the machine gun with higher firepower.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `130`).*<sup>[&#91;1&#93;](#references)</sup>

---

## Stats

| Stat | Value |
|---|---:|
| Name | `WG-MG500` |
| Type | `MACHINE GUN` |
| Price | `28,400 C` |
| Weight | `458` |
| Energy Drain | `4` |
| Weapon Lock | `WIDE & SHALLOW` |
| Attack Power | `135` |
| Number of Ammo | `500` |
| Ammo Type | `SOLID` |
| Ammo Price | `15` |
| Range | `7800` |
| Maximum-Lock | `1` |
| Reload Time | `2` |

---

## Acquisition

- **Source:** Available in the Shop from the start of the campaign (`1` unit).
- **Price:** `28,400 C`.

---

## Kaze Viability

- **Status:** **Compatible** — does not affect `CoreFit` (`D_800BCFD8`) or `PA*.T` archive selection. Usable on any Kaze build ([XCA-00](AC1-Part-XCA-00) + [AN-K1](AC1-Part-AN-K1) + MW/HW Biped, or [XCH-01](AC1-Part-XCH-01) + [AN-K1](AC1-Part-AN-K1) + HW Biped).<sup>[&#91;3&#93;](#references)</sup>
- **Build note:** Pairs directly with [AN-K1](AC1-Part-AN-K1) (a normal arm unit). Adds `458` weight and `4` energy drain to the Kaze frame budget.

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x82` (`130`) |
| Category Index | `3` |
| Stat Table | `D_800BA134` (`0x800BA134`) |
| Shop Description Line | `MIS.T[0x331]` line `130` |
| Initial Owned / Shop Stock | `0` / `1` (`D_800B70D4` / `D_800B7174`) |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800BA134`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).

---

## See also

- Previous (Right Arm): [WG-MGA1](AC1-Part-WG-MGA1)
- Next (Right Arm): [WG-AR1000](AC1-Part-WG-AR1000)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
