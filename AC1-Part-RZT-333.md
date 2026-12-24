> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Parts](AC1-Parts) · RZT-333

# RZT-333

Back Unit part (`RADAR`) in *Armored Core* (1997).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Category** | [Back Units](AC1-Parts#back-units-34) |
| **Type** | `RADAR` |
| **Price** | 27,700 C |
| **Acquisition** | Hidden field pickup in [Guard Wharf Warehouse](AC1-Mission-20-Guard-Wharf-Warehouse) |
| **Kaze Viability** | Compatible (does not affect `CoreFit` / `PA*.T`) |

**Contents:** [Lore](#lore) · [Stats](#stats) · [Acquisition](#acquisition) · [Kaze Viability](#kaze-viability) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Lore

> Combines both missile detection and wide-range search capability.

*Verbatim shop description from retail archive (`MIS.T[0x331]`, line `122`).*<sup>[&#91;1&#93;](#references)</sup>

When a back radar is equipped, it overrides the head unit's built-in radar function in `func_8009C964`.

---

## Stats

| Stat | Value |
|---|---:|
| Name | `RZT-333` |
| Type | `RADAR` |
| Price | `27,700 C` |
| Weight | `343` |
| Energy Drain | `451` |
| Radar Function | `PROVIDED` |
| Radar Range | `11700` |
| Radar Type | `OCTAGON` |

---

## Acquisition

- **Source:** Hidden field pickup in [Guard Wharf Warehouse](AC1-Mission-20-Guard-Wharf-Warehouse) (Campaign Window `17–21`).
- **Location:** Located in Warehouse No. 5 in the southeast section of the wharf, directly north of your spawn: turn around and head north (at your 6 when spawned, ~`1,765` units back), destroy the dark rusted metal blast door (`2,000 HP`) sealing the south-facing warehouse entrance, and step inside. Sits in the open on a low stepped dark-gray pedestal with riveted brown side panels (`63` units above floor level). Coordinates: `(-1933, -63, 2650)`.
- **Mission quirk:** Picking up `RZT-333` **immediately fails the mission** (`cmd=6`) and removes [Guard Wharf Warehouse](AC1-Mission-20-Guard-Wharf-Warehouse) from rotation once owned or in shop stock.
- **Buyback / completion:** Once collected, the pickup no longer spawns on replay. Selling this part moves it into shop stock (buyback price `27,700 C`) and keeps its [completion percentage](AC1-Progression-and-Endings#completion-percentage) credit. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11).<sup>[&#91;2&#93;](#references)</sup>

---

## Kaze Viability

- **Status:** **Compatible** — does not affect `CoreFit` (`D_800BCFD8`) or `PA*.T` archive selection. Usable on any Kaze build ([XCA-00](AC1-Part-XCA-00) + [AN-K1](AC1-Part-AN-K1) + MW/HW Biped, or [XCH-01](AC1-Part-XCH-01) + [AN-K1](AC1-Part-AN-K1) + HW Biped).<sup>[&#91;3&#93;](#references)</sup>
- **Build note:** Adds `343` weight and `451` energy drain; check leg max weight and generator output when pairing with Kaze frames.

---

## Technical Data

| Property | Value |
|---|---|
| Internal Slot ID | `0x7A` (`122`) |
| Category Index | `29` |
| Stat Table | `D_800BA3F4` (`0x800BA3F4`) |
| Shop Description Line | `MIS.T[0x331]` line `122` |
| Initial Owned / Shop Stock | `0` / `0` (`D_800B70D4` / `D_800B7174`) |
| Hidden Pickup Event | `FDAT_034`, `cmd=6`, pos `(-1933, -63, 2650)` |

---

## References

1. Retail stats in `FDAT_201.BIN` (`D_800BA3F4`, `func_80090E88` display logic in `fdat201.c:24717-25138`); shop text in `GG/MS/MIS.T` subfile `0x331` (`func_80093C3C` in `fdat201.c:25196-25231`); optional-part descriptions in `D_800B8A30` (`fdat201.c:20674-20689`).
2. Initial owned/shop arrays `D_800B70D4` / `D_800B7174`, `k_hidden`, mission-clear rewards, and 11/21-mission shop unlocks in `fdat201.c`. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
3. `CoreFit` table (`D_800BCFD8`), weight/booster formulas (`func_8009C964` in `fdat201.c:28286-28436`), and retail `GG/P0/PA00.T`–`GG/P3/PA71.T` walk-start data. See [Movement and Kaze](AC1-Movement-and-Kaze).

---

## See also

- Previous (Back Unit): [RZ-A1](AC1-Part-RZ-A1)
- Next (Back Unit): [RZ-BBP](AC1-Part-RZ-BBP)
- [Parts](AC1-Parts) — All 138 obtainable parts
- [Movement and Kaze](AC1-Movement-and-Kaze) — Frame root motion and Kaze physics
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets) — Full unlockables list
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
