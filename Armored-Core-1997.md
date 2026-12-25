> [Home](Home) · Armored Core (1997)

# Armored Core (1997)

Player reference for the original PlayStation *Armored Core* (1997) and the native `armored-core-pc` port.<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Release** | 1997, PlayStation |
| **Campaign** | [Raven Test](AC1-Missions#raven-test) + 47 playable [missions](AC1-Missions) (3 cut slots omitted) |
| **AC Parts** | [138 obtainable parts](AC1-Parts) (11 [hidden pickups](AC1-Hidden-Parts-and-Secrets), 3 clear rewards, 7 milestone shop unlocks) |
| **Ranked Ravens** | 15 listed in the [ranking table](AC1-Progression-and-Endings#raven-rankings); 5 defeatable in campaign |
| **Completion** | 63 tracked items on PlayStation; 27 offline [achievements](AC1-PC-Port-Guide#in-game-achievements-27) in the PC port |
| **PC Port** | `armored-core-pc` `v0.2.0` (Linux/Windows, SDL3, Vulkan GPU / Software HD) |

**Contents:** [Guide Directory](#guide-directory) · [Quick Facts](#quick-facts) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Guide Directory

| Guide | What It Covers |
|---|---|
| [Missions](AC1-Missions) | [Raven Test](AC1-Missions#raven-test) and all 47 playable campaign missions sorted by play order, with employers, locations, payouts, alignment shifts, and unlocks. |
| [Parts](AC1-Parts) | All 138 obtainable parts across 11 categories, with per-part subpages covering verbatim shop lore, stats, acquisition, and Kaze viability. |
| [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets) | All 11 hidden field-pickup parts, 3 mission-clear rewards, 7 milestone shop unlocks, secret button combos, and special callsigns. |
| [Human Plus](AC1-Human-Plus) | The `-50,000 C` debt reset, what resets versus persists, enhancement tiers, pilot rename override, and the PC port toggle. |
| [Progression and Endings](AC1-Progression-and-Endings) | All 15 ranked Ravens, Murakumo vs. Chrome route split, completion percentage, Free Play and Overweight AC unlocks, cutscenes, and Versus mode. |
| [Movement and Kaze](AC1-Movement-and-Kaze) | Frame root-motion startup physics, directional launch speeds across all 72 `PA*.T` archives, and the Kaze (風) stagger-break glitch. |
| [PC Port Guide](AC1-PC-Port-Guide) | `v0.2.0` setup, 360° analog controls, settings, garage emblem editor tools, saves, custom media, UDP rollback LAN VS, cheats, and 27 achievements. |

---

## Quick Facts

- **Debt trap and Human Plus:** Dropping to `-50,000 C` or lower triggers the [Human Plus](AC1-Human-Plus) surgery cutscene, resets credits, ranking, mail, and mission progress, keeps all owned parts and shop stock, and grants permanent enhancements at Levels 1, 4, and 6.<sup>[&#91;2&#93;](#references)</sup>
- **Hidden radar mission quirk:** Picking up [RZT-333](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11) in [Guard Wharf Warehouse](AC1-Mission-20-Guard-Wharf-Warehouse) grants the part and immediately fails the mission. Once you own it or sell it to the shop, that mission leaves the rotation.<sup>[&#91;3&#93;](#references)</sup>
- **Overweight AC unlock:** Clearing all 47 campaign missions unlocks Free Play and the [Overweight AC unlock](AC1-Progression-and-Endings#free-play-and-overweight-ac-unlock), letting overweight or over-energy ACs sortie even though the Garage still prints `"Illegal machine."`<sup>[&#91;4&#93;](#references)</sup>
- **Hidden camera and HUD modes:** Pause while holding `Start + Square + Triangle` for first-person camera mode, or `Start + Cross + Circle` to hide the HUD. See [Secret Retail Button Combos](AC1-Hidden-Parts-and-Secrets#secret-retail-button-combos).<sup>[&#91;5&#93;](#references)</sup>
- **Frame root motion and Kaze (風):** Ground startup delay and initial boost speed come from baked walk-start keyframes in `PA00.T`–`PA71.T`, not center-of-mass physics. Three archives (`PA11.T`, `PA13.T`, `PA27.T`) have corrupted `mode 0x12` back-right data that triggers a `1`-frame `4788`–`4890`-speed launch out of standing or stagger. See [Movement and Kaze](AC1-Movement-and-Kaze).
- **PC port simulation pacing:** `armored-core-pc` keeps combat simulation at the retail 22 Hz tick rate while interpolating rendering at `30`, `60`, `120`, or `Unlocked` FPS. See [PC Port Guide](AC1-PC-Port-Guide).<sup>[&#91;6&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Retail Disc ID | `SCUS-94182` (USA) / `SLUS_013.23` |
| Playable Mission Slots | `0x01`–`0x32`, excluding omitted `0x10`, `0x1D`, `0x27` |
| Internal Part Slots | `147` total (`138` obtainable; `8` dummy leg slots + `1` no-weapon arm slot excluded) |
| Retail `Overall %` Formula | `(hidden + defeated_rivals + cleared_missions) * 100 / 63` |

---

## References

1. Primary retail disc files (`GG/MS/MIS.T`, `FDAT_201.BIN`–`FDAT_204.BIN`) and decompiled overlay source. See [Research](Research).
2. `fdat201.c:27315`, `fdat201.c:28898-28904`, `fdat202.c:18486-18515`, `fdat202.c:20123-20153`.
3. `fdat202.c:24641-24647` (`cmd=6`) and `fdat201.c:20629` (`0x11` availability gate).
4. `fdat201.c:20461-20462` and `fdat201.c:20693` (`D_80039D22 = 1`).
5. `fdat202.c:17593` (`0x890`) and `fdat202.c:17596` (`0x860`).
6. `armored-core-pc` `host/pacer.c` and `host/config.c`.

---

## See also

- [Home](Home) — Series wiki hub
- [Research](Research) — Primary retail and source verification index
