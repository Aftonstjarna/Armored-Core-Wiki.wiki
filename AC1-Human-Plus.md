> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · Human Plus

# Armored Core (1997) — Human Plus

Debt-triggered surgical enhancements verified directly in `fdat201.c` and `fdat202.c`.

| At a Glance | Details |
|---|---|
| **Trigger Threshold** | Credits `<= -50,000 C` (`D_80039CA4 <= -50000`) |
| **Surgery Cutscene** | `ACED4.STR` (`movie[6]`) |
| **Counter Variable** | `D_80039D20` (byte, caps at `255`) |
| **Max Effective Level in AC1** | Level `6` (no combat checks above `6`) |
| **PC Port Option** | Per-save *Disable Human+* toggle + *Struggler* achievement |

**Contents:** [How to Trigger Human Plus](#how-to-trigger-human-plus) · [Verified Enhancement Levels](#verified-enhancement-levels) · [Pilot Rename Lock and Override](#pilot-rename-lock-and-override) · [PC Port Toggle and Struggler Challenge](#pc-port-toggle-and-struggler-challenge) · [See also](#see-also)

---

## How to Trigger Human Plus

When your credit balance drops to **`-50,000 C` or lower** while returning to the Nest menu (`fdat201.c:27315`), the game runs `func_8009C6DC()`, increments the Human Plus surgery count (`D_80039D20`), assigns a `Rebel###` callsign, plays the surgery FMV (`ACED4.STR`), and resets campaign progress back to the start.

| Resets | Persists |
|---|---|
| Credits reset to `0 C` | All owned AC parts (`D_80031A94`) |
| Ranking score reset to `0` | Shop stock, including sold hidden parts (`D_80031B34`) |
| Ranked rival scores reset | Equipped AC loadout |
| Mission completion flags and mail reset | Human Plus surgery counter (`D_80039D20`) |
| Pilot name overwritten to `Rebel###` | AC name |

Repeating the debt reset increments `D_80039D20` by `1` each time. To unlock every combat enhancement in *Armored Core* (1997), reach Level `6`.

---

## Verified Enhancement Levels

Retail AC1 (`fdat201.c` and `fdat202.c`) checks only three thresholds on `D_80039D20` / `gPlayer.unk257`: `!= 0`, `>= 4`, and `>= 6`.

| Level | Effect Verified in Retail AC1 Source | Source |
|---|---|---|
| **Level 1 (`>= 1`)** | **Built-in enhanced radar:** When no radar part is fitted, grants radar range `0x1400`, grid display (`x23 = 1`), and missile/type detection (`x25 = 3`). | `fdat201.c:28898-28904` |
| **Level 1 (`>= 1`)** | **Laser Blade wave:** Boosting during an aerial laser blade slash launches an energy wave (4 blade tiers, up to `LS-99-MOONLIGHT`'s `0x1400` wave). | `fdat202.c:18486-18515` |
| **Levels 2–3** | No additional combat checks in retail AC1; these surgeries advance the counter toward Level `4`. | — |
| **Level 4 (`>= 4`)** | **No-kneel back cannons:** Bipedal and reverse-joint legs switch to firing mode `3` (`gPlayer.unk27A = 3`), letting you fire back cannons while moving without kneeling. | `fdat202.c:20153` |
| **Level 5** | No separate combat check in retail AC1; advances the counter toward Level `6`. | — |
| **Level 6 (`>= 6`)** | **Energy efficiency:** Halves boost energy drain (`unk266 >>= 1`) and doubles energy recovery rates (`unk268 <<= 1`, `unk26C <<= 1`, capped at `unk266`). | `fdat202.c:20123-20133` |

---

## Pilot Rename Lock and Override

Once Human Plus is active (`D_80039D20 != 0`), opening *Change Name* in the Garage while holding `Select` no longer lets you change the pilot callsign. To override the lock and rename your pilot anyway, hold **`Right + Square + L2 + R2`** when opening *Change Name* (`fdat201.c:13393`).

---

## PC Port Toggle and Struggler Challenge

In `armored-core-pc`, the per-save **Disable Human+** toggle (`opt_disable_hp` in `achievements/slot<N>_BASCUS-94182<L>.txt`) suppresses Human Plus enhancements during missions while leaving your save's surgery count intact.

This toggle pairs with the **Struggler** offline achievement (`host/achievements.c:283-308, 454-456`):
- You must have reached at least Human Plus Level `1` (`human_plus >= 1`).
- Clear all 47 playable campaign missions in one continuous playthrough with **Disable Human+** turned on and without using cheats.
- Starting or clearing a mission with **Disable Human+** turned off (or with cheats enabled in that session) marks the run tainted (`struggler_tainted=1`). Triggering a Human Plus debt reset clears the taint and mask so you can begin a fresh attempt on the same save.

---

## See also

- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets#human-plus-special-callsigns) — `Rebel###` forced callsign table
- [PC Port Guide](AC1-PC-Port-Guide) — Achievement list and settings reference
