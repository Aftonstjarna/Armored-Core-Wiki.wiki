> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · Human Plus

# Armored Core (1997) — Human Plus

Debt-triggered surgical enhancements that carry over when your campaign resets.<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Trigger Threshold** | Credits at `-50,000 C` or lower |
| **Max Effective Level** | Level `6` (no extra combat effects past `6`) |
| **Forced Callsign** | Random `Rebel###` (with 4 [special numbers](AC1-Hidden-Parts-and-Secrets#human-plus-special-callsigns)) |
| **PC Port Option** | Per-save *Disable Human+* toggle + *Struggler* [achievement](AC1-PC-Port-Guide#in-game-achievements-27) |

**Contents:** [How to Trigger Human Plus](#how-to-trigger-human-plus) · [Enhancement Levels](#enhancement-levels) · [Pilot Rename Lock and Override](#pilot-rename-lock-and-override) · [PC Port Toggle and Struggler Challenge](#pc-port-toggle-and-struggler-challenge) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## How to Trigger Human Plus

When your credit balance drops to **`-50,000 C` or lower** while returning to the Nest menu, the game plays the Human Plus surgery cutscene, raises your enhancement level by 1, assigns a `Rebel###` pilot name (see [Special Callsigns](AC1-Hidden-Parts-and-Secrets#human-plus-special-callsigns)), and resets the campaign back to the start.<sup>[&#91;1&#93;](#references)</sup>

| Resets | Persists |
|---|---|
| Credits reset to `0 C` | All owned AC parts |
| Ranking score reset to `0` | Shop stock (including sold hidden parts) |
| Ranked rival scores reset | Equipped AC loadout |
| Mission completion flags and mail reset | Human Plus enhancement level |
| Pilot name overwritten to `Rebel###` | AC name |

Repeating the debt reset raises your level by `1` each time. Reach Level `6` to unlock every combat enhancement in *Armored Core* (1997).

---

## Enhancement Levels

Only three thresholds change gameplay in *Armored Core* (1997): Level `1`, Level `4`, and Level `6`. Levels `2`, `3`, and `5` advance the count toward the next threshold without adding separate effects.

| Level | Effect |
|---|---|
| **Level 1** | **Built-in enhanced radar:** Even with no radar part equipped, grants long-range detection, grid display, and missile/type readouts.<sup>[&#91;2&#93;](#references)</sup> |
| **Level 1** | **Laser Blade energy wave:** Boosting during an aerial blade slash fires a ranged energy wave (stronger with higher-tier blades, strongest with [LS-99-MOONLIGHT](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11)).<sup>[&#91;2&#93;](#references)</sup> |
| **Levels 2–3** | No extra combat effects in AC1; counts toward Level `4`. |
| **Level 4** | **Move while firing back cannons:** Bipedal and reverse-joint legs can fire back cannons while moving without kneeling.<sup>[&#91;3&#93;](#references)</sup> |
| **Level 5** | No extra combat effects in AC1; counts toward Level `6`. |
| **Level 6** | **Energy efficiency:** Halves boost energy drain and doubles energy recovery rates.<sup>[&#91;4&#93;](#references)</sup> |

---

## Pilot Rename Lock and Override

Once Human Plus is active, holding `Select` when opening *Change Name* in the Garage no longer lets you rename your pilot. To override the lock and rename your pilot anyway, hold **`Right + Square + L2 + R2`** when opening *Change Name*.<sup>[&#91;5&#93;](#references)</sup>

---

## PC Port Toggle and Struggler Challenge

In `armored-core-pc`, a per-save **Disable Human+** toggle turns off all Human Plus enhancements during missions while keeping your save's surgery count intact.<sup>[&#91;6&#93;](#references)</sup>

This toggle pairs with the **Struggler** [achievement](AC1-PC-Port-Guide#in-game-achievements-27):
- You must have reached at least Human Plus Level `1`.
- Clear all 47 playable campaign [missions](AC1-Missions) in one continuous playthrough with **Disable Human+** turned on and without using cheats.
- Starting or clearing a mission with **Disable Human+** turned off (or with cheats enabled in that session) invalidates the current run. Triggering a Human Plus debt reset clears the run state so you can try again on the same save.

---

## Technical Data

| Item | Internal Value / Behavior |
|---|---|
| Debt Trigger Check | `D_80039CA4 <= -50000` in `func_8009C5C0` |
| Counter Variable | `D_80039D20` (`u8`, caps at `0xFF` / `255`); copied to `gPlayer.unk257` in missions |
| Cutscene | `ACED4.STR` (`movie[6]`, `940` frames) via `func_8009C6DC` |
| Preserved Part Arrays | Owned: `D_80031A94`; Shop stock: `D_80031B34` |
| Level 1 Radar Fields | `ac->x1C = 0x1400` (when no radar fitted), `x23 = 1`, `x25 = 3` |
| Level 1 Blade Wave | Aerial boost slash fires wave (`4` blade tiers up to `0x1400` for Moonlight) |
| Level 4 No-Kneel Check | `gPlayer.unk27A = 3` for bipedal and reverse-joint legs |
| Level 6 Energy Math | `gPlayer.unk266 >>= 1`, `gPlayer.unk268 <<= 1`, `gPlayer.unk26C <<= 1` (capped at `unk266`) |
| Rename Override Mask | `0x2083` (`Right + Square + L2 + R2`) |
| PC Port Achievement Keys | `opt_disable_hp`, `struggler_mask`, `struggler_tainted` in `achievements/slot<N>_BASCUS-94182<L>.txt` |

---

## References

1. `func_8009C5C0` and `func_8009C6DC` in `fdat201.c:27315-27405`.
2. Radar enhancement in `fdat201.c:28898-28904`; blade wave in `fdat202.c:18486-18515`.
3. `fdat202.c:20153` (`gPlayer.unk27A = 3`).
4. `fdat202.c:20123-20133` (`unk266`, `unk268`, `unk26C`).
5. `fdat201.c:13393` (`0x2083`).
6. `armored-core-pc` `host/achievements.c:269-308, 454-456`.

---

## See also

- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets#human-plus-special-callsigns) — `Rebel###` forced callsign table
- [PC Port Guide](AC1-PC-Port-Guide) — Achievement list and settings reference
