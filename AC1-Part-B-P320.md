> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · B-P320

# B-P320

Booster part (`BOOST UNIT`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Boosters](AC1-Parts#boosters-6) |
| **Type** | `BOOST UNIT` |
| **Price** | 10,800 C |
| **Acquisition** | Starting equipment (owned at campaign start) |
| **Kaze Viability** | Compatible (affects boost-skate cap `unk212` vs. Kaze launch speed) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> Low priced but seems a bit underpowered.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `87`).*<sup>[&#91;1&#93;](#references)</sup>

---

## Stats

| Stat | Value |
|---|---:|
| Name | `B-P320` |
| Type | `BOOST UNIT` |
| Price | `10,800 C` |
| Weight | `208` |
| Energy Drain | `28` |
| Boost Power | `9800` |
| Charge Drain | `4360` |

---

## Acquisition

- **Source:** Equipped as **starting gear** in the Garage at the start of a new campaign.
- **Buyback:** Not stocked in the Shop initially; selling it moves it into shop stock at `10,800 C`.

---

## Kaze Viability

- **Status:** **Compatible** — Boosters do not change `CoreFit` (`PA*.T`), so this booster works on any Kaze frame (`PA11.T`, `PA13.T`, `PA27.T`).<sup>[&#91;3&#93;](#references)</sup>
- **Boost-skate cap (`unk212`):** Computed in `func_8009C964` / `func_8007EAE8` as `int(min(64, max(1, (BoostPower / wt) * (48 / 2.625) * 1.2))) * 140`. With `Boost Power = 9800`:
  - Representative **MW Kaze** build (`wt = 7000`): `unk25E = 30`, cap `unk212 = 4200` — Kaze `4890` Frame-2 launch hits **100% (clamped)** of top speed.
  - Representative **HW Kaze** build (`wt = 8500`): `unk25E = 25`, cap `unk212 = 3500` — Kaze `4788` Frame-2 launch hits **100% (clamped)** of top speed.
- **Energy cost:** `Charge Drain = 4360` (`Weight = 208`, `Energy Drain = 28`).

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x57` (`87`) |
| Category Index | `0` |
| Stat Table | `D_800BABAC` (`0x800BABAC`) |
| Shop Description Line | `MIS.T[0x331]` line `87` |
| Initial Owned / Shop Stock | `1` / `0` (`D_800B70D4` / `D_800B7174`) |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800BABAC`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).

---

## See also

- Next (Booster): [B-P350](AC1-Part-B-P350)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
