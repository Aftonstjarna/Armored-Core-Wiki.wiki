> [Home](Home) · Armored Core (1997)

# Armored Core (1997)

Complete player reference for the original PlayStation *Armored Core* (`SCUS-94182` USA / `SLUS_013.23`) and the native `armored-core-pc` port.

| At a Glance | Details |
|---|---|
| **Release** | 1997, PlayStation (`SCUS-94182`) |
| **Campaign** | Raven Test + 47 playable mission slots (`0x01`–`0x32`, excluding omitted `0x10`, `0x1D`, `0x27`) |
| **AC Parts** | 138 obtainable parts across 147 internal slots (11 hidden field pickups, 3 mission-clear rewards, 7 milestone shop unlocks) |
| **Ranked Ravens** | 15 listed in the ranking table; 5 defeatable in campaign missions |
| **Retail Completion** | `Overall %` = `(hidden + defeated_rivals + cleared_missions) * 100 / 63` |
| **PC Port** | `armored-core-pc` (SDL3, Vulkan GPU / Software HD, 27 offline achievements) |

**Contents:** [Guide Directory](#guide-directory) · [Quick Facts](#quick-facts) · [See also](#see-also)

---

## Guide Directory

| Guide | What It Covers |
|---|---|
| [Missions](AC1-Missions) | Raven Test, all 47 playable campaign slots with IDs, requesters, advances, rewards, totals, alignment deltas, theaters, overlays, and the 3 omitted IDs. |
| [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets) | All 11 hidden field-pickup parts with verified map coordinates and event types, 3 clear rewards, 7 milestone shop unlocks, secret button combos, and forced `Rebel###` callsigns. |
| [Human Plus](AC1-Human-Plus) | How to trigger the `-50,000 C` debt reset, what resets versus persists, code-verified enhancement tiers (`1`, `4`, `6`), pilot rename override, and the PC port toggle. |
| [Progression and Endings](AC1-Progression-and-Endings) | All 15 ranked Ravens, Murakumo vs. Chrome route split, retail `Overall %` formula, Free Play and Overweight AC unlock, all 9 FMV triggers, and VS stages. |
| [PC Port Guide](AC1-PC-Port-Guide) | Asset extraction, controls and presets, `settings.ini` options, framerate pacing, `.mcd`/`.gme`/`.vmp` import, custom music and cutscenes, LAN VS, cheats, and all 27 achievements. |

---

## Quick Facts

- **Debt trap and Human Plus:** Dropping to `-50,000 C` or lower triggers the Human Plus surgery cutscene (`ACED4.STR`), resets credits, ranking, mail, and mission progress, keeps all owned parts and shop stock, and grants permanent enhancements at Levels `1`, `4`, and `6`. See [Human Plus](AC1-Human-Plus).
- **Hidden part mission exit:** Picking up the hidden radar `RZT-333` in `0x11` *Guard Wharf Warehouse* grants the part and immediately fails the mission. Once owned or in shop stock, `0x11` is removed from the mission rotation. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets).
- **Overweight AC unlock:** Clearing all 47 campaign entries unlocks Free Play and allows overweight or over-energy ACs to sortie (the Garage still displays `"Illegal machine."`). See [Progression and Endings](AC1-Progression-and-Endings).
- **Hidden camera and HUD modes:** Pause while holding `Start + Square + Triangle` for first-person camera mode, or `Start + Cross + Circle` to toggle the HUD off. See [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets#secret-retail-button-combos).
- **PC port simulation pacing:** `armored-core-pc` runs combat simulation at the retail 22 Hz tick rate while interpolating rendering smoothly at `30`, `60`, `120`, or `Unlocked` FPS. See [PC Port Guide](AC1-PC-Port-Guide).

---

## See also

- [Home](Home) — Series wiki hub
- [Research](Research) — Primary retail and source verification index
