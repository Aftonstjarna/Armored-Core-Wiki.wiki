> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · Movement and Kaze

# Armored Core (1997) — Movement Physics and Kaze

How frame-specific root-motion animations control ground startup and initial boost velocity, why acceleration differs by frame and direction, and how the **Kaze (風)** glitch works in *Armored Core* (1997) and *Project Phantasma*.<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Weight and Booster Math** | Scalar total weight (`wt`); isotropic boost-skate acceleration (`unk210`) and top speed (`unk212`) |
| **Frame Animation Files** | 72 `PA00.T`–`PA71.T` files selected by `Core × Arms × Legs` (`23` unique walk-start launch profiles) |
| **Kaze (風) Frames (AC1)** | `PA11.T` (`XCA-00` + `AN-K1` + MW Biped), `PA13.T` (`XCA-00` + `AN-K1` + HW Biped), `PA27.T` (`XCH-01` + `AN-K1` + HW Biped) |
| **ACPP and MoA** | `XXA-S0` inherits `XCA-00` (`PA11.T` / `PA13.T`) in *Project Phantasma*; fixed in *Master of Arena* animation data |
| **Kaze Trigger** | Back-Right + Boost (`↓ + R1 + Boost`) from standing or stagger recovery — `1`-frame startup and `4788`–`4890` initial boost speed |

**Contents:** [Frame Root Motion vs. Center of Mass](#frame-root-motion-vs-center-of-mass) · [Startup Delay and Launch Speed by Frame](#startup-delay-and-launch-speed-by-frame) · [Kaze Glitch](#kaze-glitch) · [Breaking Stagger Chains](#breaking-stagger-chains) · [Project Phantasma, Master of Arena, and PC Port](#project-phantasma-master-of-arena-and-pc-port) · [Technical Data](#technical-data) · [Acknowledgments](#acknowledgments) · [References](#references) · [See also](#see-also)

---

## Frame Root Motion vs. Center of Mass

*Armored Core* (1997), *Project Phantasma*, and *Master of Arena* do not simulate dynamic 3D center-of-mass or weight-distribution physics (unlike *Armored Core 4* stabilizers). Total AC weight (`wt`) is summed into a single scalar in `func_8009C964`, and boost-skate acceleration (`unk210 = unk25D * 14`) and top speed (`unk212 = unk25E * 140`) are identical in all 8 directions, reaching top speed in 10 ticks from rest.<sup>[&#91;1&#93;](#references)</sup>

The frame- and direction-dependent startup behavior players feel as "center of mass" comes from baked **walk-start root-motion keyframes** and how the game hands velocity over to boost-skating:

1. **Skeleton and animation selection (`CoreFit`):** `func_8009C964` matches `(Core, Arms class, Legs class)` against the 72-entry `D_800BCFD8` table and stores the frame index `fi` (`0`–`71`) in `gPlayer.unk27B`. On mission load, `func_8004F1A8` loads `GG/P0/PA00.T`–`GG/P3/PA71.T`. Arms are grouped into four buckets:
   - **Standard Arms:** `AN-101`, `AN-201`, `AN-D-7001`, `AN-863-B`, `AN-25`
   - **Heavy Arms:** `AN-3001`, `ANKS-1A46J`
   - **`AN-K1`:** dedicated bucket
   - **Weapon Arms:** `AW-*`
2. **Leg movement modes:**
   - **Quads and Tanks** (`unk27A` = `1` or `2`) use pure velocity-based movement (`func_80080DA0`) with empty walk root-motion tracks, giving `0`-frame walk-start delay and uniform 8-way acceleration.<sup>[&#91;2&#93;](#references)</sup>
   - **Bipeds and Reverse-Joints** (`unk27A` = `0` or `3`) cannot enter boost-skating (`0x30`–`0x37`) directly from standing (`motion.mode == 0`) or stagger (`0x25`–`0x28`). In `func_8007EF94`, the `boost:` transition only fires once `motion.mode` is already a walking clip (`0x01`–`0x13`).
3. **Walk-start lock and velocity handoff:** Pressing `Direction + Boost` from rest or stagger first plays that direction's walk-start clip (`0x01`, `0x03`, `0x05`, `0x08`, `0x0B`, `0x0E`, `0x10`, or `0x12`) via `func_800766E0` and `func_8004E22C`.<sup>[&#91;2&#93;](#references)</sup>
   - The clip's first `MotionMark` `(frame, x, y, z)` sets both the **startup delay** `t = marks[0].frame` and the per-frame displacement `osc.a = (disp >> 2) / t`.
   - When `t` frames elapse and boost-skating begins, `func_8007B994` reads `osc.a` and shifts it left by 6 (`* 64`) directly into boost-skate velocity (`unkCC`).<sup>[&#91;3&#93;](#references)</sup>

---

## Startup Delay and Launch Speed by Frame

Across all 72 retail AC1 `PA*.T` archives there are **23 distinct walk-start launch profiles**. The table below lists frame-0 startup delay (`t`, in ticks) and inherited boost-skate launch speed (`|unkCC|`, with `yaw = 0` where `+Z` is forward, `-X` is left, and `+X` is right).<sup>[&#91;1&#93;](#references)</sup>

| Frame Class | F (`0x01`) | FL (`0x03`) | FR (`0x05`) | L (`0x08`) | R (`0x0B`) | B (`0x0E`) | BL (`0x10`) | BR (`0x12`) |
|---|---|---|---|---|---|---|---|---|
| **MW Biped (normal)** (`PA00`, `07`, `10`, `19`, `20`, `22`, `28`, `29`) | `t=4`, `640` | `t=4`, `809` | `t=4`, `448` | `t=4`, `1065` | `t=4`, `256` | `t=8`, `320` | `t=8`, `550` | `t=8`, `192` |
| **HW Biped (normal)** (`PA04`, `08`, `14`, `16`, `18`, `23`, `25`) | `t=5`, `256` | `t=5`, `384` | `t=5`, `384` | `t=5`, `320` | `t=5`, `192` | `t=10`, `192` | `t=10`, `271` | `t=10`, `271` |
| **LW Biped (all)** (`PA05`, `09`, `12`, `15`, `17`, `21`, `24`, `26`, `30`) | `t=4`, `256` | `t=4`, `461` | `t=4`, `256` | `t=4`, `576` | `t=4`, `256` | `t=8`, `384` | `t=4`, `692` | `t=8`, `90` |
| **Weapon-Arm MW / LW** (`PA31`, `33`, `34`, `36`, `37`, `39`) | `t=5`, `640` | `t=5`, `1059` | `t=5`, `1059` | `t=5`, `633–889` | `t=5`, `448–633` | `t=8`, `384` | `t=5`, `680` | `t=4`, `576` |
| **Weapon-Arm HW** (`PA32`, `35`, `38`) | `t=4`, `384` | `t=4`, `429` | `t=4`, `192` | `t=4`, `543–590` | `t=4`, `0` | `t=8`, `192` | `t=4`, `543` | `t=8`, `192` |
| **Reverse-Joints** (`PA48`–`56`, `66`–`68`) | `t=4` (`7` on `PA68`), `0–384` | `t=4` (`7` on `PA68`), `0–499` | `t=4`, `0–384` | `t=4`, `0–320` | `t=4`, `0` | `t=4–8`, `0–320` | `t=4–8`, `271–543` | `t=4–8`, `0–429` |
| **Kaze MW (`PA11`)** (`XCA-00` + `AN-K1` + MW Biped) | `t=4`, `640` | `t=4`, `809` | `t=4`, `448` | `t=4`, `1065` | `t=4`, `256` | `t=8`, `320` | `t=8`, `550` | **`t=1`, `4890`** |
| **Kaze HW (`PA13`, `PA27`)** (`XCA-00` / `XCH-01` + `AN-K1` + HW Biped) | `t=5`, `256` | `t=5`, `384` | `t=5`, `384` | `t=5`, `320` | `t=5`, `192` | `t=10`, `192` | `t=10`, `271` | **`t=1`, `4788`** |

Notable non-Kaze asymmetries in the same retail data:
- **Normal MW biped strafing:** Left strafe (`L`) launches at `1065` (stepping forward-left, `(-576, +896)`), `4.2×` faster than Right strafe (`R`) at `256` (stepping forward, `(0, +256)`).
- **LW biped back-diagonals:** Back-Left (`BL`) takes `t=4` frames at `692` speed, compared to `t=8` frames at `90` speed for Back-Right (`BR`).
- **`PA55` (`XCH-01` + Heavy Arms + Reverse-Joint):** `mode 0x03` (`FL`) has a negated X sign (`x = -124, -249`), causing Forward-Left walking to step Forward-Right.

---

## Kaze Glitch

*Kaze* (風, "wind") — along with its redirected variant *Shukuchi-Kaze* (縮地風) — is caused by corrupted `mode 0x12` (`BR_start`, Back-Right walk-start) root-motion data in **exactly three** of the 72 AC1 animation archives.<sup>[&#91;1&#93;](#references)</sup>

### Eligible Frame Combinations

| Archive | Core | Arms | Legs |
|---|---|---|---|
| `PA11.T` | `XCA-00` *(or `XXA-S0` in ACPP)* | `AN-K1` | MW Biped (`LN-1001`, `LN-1001-PX-0`, `LN-1001B`, `LN-502`, `LN-D-8000R`) |
| `PA13.T` | `XCA-00` *(or `XXA-S0` in ACPP)* | `AN-K1` | HW Biped (`LN-3001`, `LN-SSVR`, `LN-3001C`, `LNKS-1B46J`) |
| `PA27.T` | `XCH-01` | `AN-K1` | HW Biped (`LN-3001`, `LN-SSVR`, `LN-3001C`, `LNKS-1B46J`) |

`XCL-01` (`PA18`, `PA19`) and `XCH-01` with MW bipeds (`PA28`) use clean `mode 0x12` keyframes and cannot trigger Kaze.

### Trigger and Frame-by-Frame Effect

Press **Back-Right + Boost** (`Down + R1 + Boost` on default controls) from standing or stagger recovery.

Comparing the final keyframe coordinates of `mode 0x12` against the clean MW and HW tracks shows an unzeroed root-bone offset left over during animation export:
- `PA11.T`: `(-747, 0, -600)` − `(-122, 0, +24)` = **`(-625, 0, -624)`**
- `PA13.T` / `PA27.T`: `(-999, 0, -700)` − `(-149, 0, +150)` = **`(-850, 0, -850)`**

The exporter split that offset into 1-frame steps starting at `marks[0].frame = 1`, creating two stacked effects:

1. **Frame 1 (`1`-frame startup + forward-right lunge):** Because `marks[0].frame == 1`, walk-start ends after `1` tick instead of `8` (MW) or `10` (HW). Because `z` is negative (`-208` / `-187`), `func_8004E22C` rotates the offset into **`(+56, +52)` (`76.4` units, Forward-Right)** on `PA11.T` and **`(+59, +46)` (`74.8` units, Forward-Right)** on `PA13.T` / `PA27.T` in a single tick.
2. **Frame 2 (massive injected boost velocity):** `func_8007B994` enters boost-skate (`0x37`) with `osc.a << 6`:
   - `PA11.T` (MW): `unkCC = (+3584, +3328)` — **speed `4890`** (`25×` normal BR speed `192`).
   - `PA13.T` / `PA27.T` (HW): `unkCC = (+3776, +2944)` — **speed `4788`** (`17.7×` normal BR speed `271`).

On heavier builds whose boost-skate cap `unk212` is at or below `4788`–`4890` (for example, `B-P350` at `8500` weight has `unk212 = 4620`), the AC clamps to **100% top speed on Frame 2**. On faster `B-T001` MW builds (`unk212 = 7000`), Frame 2 starts at **`70%`–`79%` of top speed** (versus `12%` on Frame 9 normally). Redirecting input after Frame 1 toward Forward-Right or Right (*Shukuchi-Kaze*) aligns booster thrust with `(+3584, +3328)` and reaches `100%` top speed by Frame 4–5.

---

## Breaking Stagger Chains

When a high-impact hit staggers the player, `func_8007DB98` sets `unk3C = 0x80`, locks input with `unk36 |= 0x10`, and plays stagger clip `0x25`–`0x28`. When `timer` reaches `0` in `func_8007B868`, `unk36 &= ~0x10` unlocks input and calls `func_8007EF94`.<sup>[&#91;4&#93;](#references)</sup>

- **Normal bipeds** cannot boost-skate directly out of stagger and must pass through `4`–`10` slow walk-start frames (`192`–`640` velocity), leaving them trapped against rapid-fire high-impact weapons (such as `WG-HG235`).
- **Kaze builds** holding Back-Right + Boost displace `~75` units on Frame 1 of recovery and enter boost-skating at `4788`–`4890` velocity on Frame 2, clearing the firing line before the next hit connects.

---

## Project Phantasma, Master of Arena, and PC Port

- **Project Phantasma:** Core ID `3` (`XXA-S0`) is aliased to Core ID `0` (`XCA-00`) before the `D_800BC7B8` `CoreFit` lookup (`if (saved == 3) D_800342B4[0] = 0;`), so `XXA-S0 + AN-K1 + MW/HW Bipeds` loads `PA11.T` and `PA13.T` and triggers Kaze identically.<sup>[&#91;5&#93;](#references)</sup>
- **Master of Arena:** The runtime engine keeps the same walk-to-skate `osc.a << 6` handoff (`func_8007FFF0`, `func_8008389C`, `func_800542D4` in `fdat209.c`). Kaze was removed by correcting the `mode 0x12` root-motion keyframes in the `PA*.T` data rather than changing the movement code.<sup>[&#91;6&#93;](#references)</sup>
- **`armored-core-pc` analog controls:** With digital D-pad or `Original` controls, Kaze matches retail PlayStation (Frame 1 lunges Forward-Right). Under `AC_NATIVE` **Analog** stick input, `v0.2.0` adds an **`ANALOG MOVEMENT`** toggle (`analog_360` in `ovl_stub.c:570`): with **`360 DEG`** (`analog_360=1`, default), `func_800766E0` keeps the `~76`-unit step magnitude from `PA11`/`PA13`/`PA27` and rotates it along the stick angle (`ratan2(left, fwd)`), launching directly back-right at `~4890` speed; setting **`OG 8-WAY`** (`analog_360=0`) forces `out_analog = 0` so analog stick input reproduces retail's forward-right Kaze hook.<sup>[&#91;7&#93;](#references)</sup>

---

## Technical Data

### Raw `mode 0x12` (`BR_start`) MotionMark Comparison

| Archive | `nframes` | `MotionMark` List `(frame, x, y, z)` | Delta vs. Normal End |
|---|---:|---|---|
| `PA00.T` (normal MW) | `8` | `(8, -122, 0, 24)` | — |
| `PA11.T` (Kaze MW) | `8` | `(1, -224, 0, -208)`, `(2, -448, 0, -416)`, `(4, -673, 0, -624)`, `(8, -747, 0, -600)` | `(-625, 0, -624)` |
| `PA08.T` (normal HW) | `10` | `(10, -149, 0, 150)` | — |
| `PA13.T` / `PA27.T` (Kaze HW) | `10` | `(1, -237, 0, -187)`, `(2, -474, 0, -375)`, `(3, -711, 0, -562)`, `(5, -949, 0, -750)`, `(10, -999, 0, -700)` | `(-850, 0, -850)` |

### Engine Symbols and Source Locations

| Symbol / Function | Role | Source |
|---|---|---|
| `D_800BCFD8` / `func_8009C964` | 72-entry `CoreFit` lookup (`unk27B`), scalar `wt`, booster stat scaling | `fdat201.c:28286-28411` |
| `func_8004F1A8` | Loads `GG/P{fi/20}/PA{fi:02d}.T` model and motion archive | `fdat202.c:1579-1620` |
| `func_8004E22C` / `func_800131D0` | Reads `MotionMark[0]`, rotates by `0x800 - yaw`, sets `osc.a = out / t` | `fdat202.c:1119-1302`, `1664.c:607-621` |
| `func_800766E0` | Walk-start entry (`AC_NATIVE` analog branch rotates `sp18` by `ratan2(left, fwd)`) | `fdat202.c:17411-17451` |
| `func_8007EF94` / `func_8007B994` | Gates `boost:` on walking clips; transfers `osc.a << 6` into `unkCC` | `fdat202.c:20945-20985`, `19577-19589` |
| `func_8007B160` / `func_80080DA0` | Boost-skate tick (`unk210` / `unk212`); quad/tank velocity-driven walk | `fdat202.c:19292-19419`, `21704-21811` |
| `func_8007DB98` / `func_8007B868` | Stagger entry (`unk3C = 0x80`, `unk36 |= 0x10`) and recovery unlock | `fdat202.c:20337-20411`, `19551-19562` |
| `unk208`–`unk212` setup | `unk210 = unk25D * 14`, `unk212 = unk25E * 140` | `fdat202.c:20716-20721` |
| ACPP `D_800BC7B8` | Aliases Core ID `3` (`XXA-S0`) to `0` (`XCA-00`) | ACPP `fdat201.c:28907-28932` |
| MoA `D_800D4A64` / `func_8007FFF0` | Same `osc.a << 6` handoff (`func_8008389C`, `func_800542D4`) | MoA `fdat206.c:29851-29875`, `fdat209.c:1006-1060, 17605-17617, 19048-19086` |

---

## Acknowledgments

Thanks to **Jeher** (`@totallynotacricket`) from the Armored Core Discord for pointing out the Kaze (風) mechanic and its role in breaking stagger chains, which prompted this breakdown and retail archive verification.

---

## References

1. AC1 `D_800BCFD8` and `func_8009C964` in `fdat201.c:28286-28411`; `MotionClip` / `MotionMark` data scanned across all 72 retail archives `GG/P0/PA00.T`–`GG/P3/PA71.T`; `func_8004F1A8` in `fdat202.c:1579-1620`; `unk208`–`unk212` scaling in `fdat202.c:20716-20721`.
2. `func_8004E22C` in `fdat202.c:1119-1302`, `func_800131D0` in `1664.c:607-621`, `func_800766E0` in `fdat202.c:17411-17451`, `func_8007EF94` in `fdat202.c:20945-20985`, and `func_80080DA0` in `fdat202.c:21704-21811`.
3. `func_8007B994` in `fdat202.c:19577-19589` (`osc.a << 6` velocity handoff) and `func_8007B160` in `fdat202.c:19292-19419`.
4. `func_8007DB98` in `fdat202.c:20401-20407` and `func_8007B868` in `fdat202.c:19551-19562`.
5. *Project Phantasma* decompilation `fdat201.c:28907-28932` (`D_800BC7B8`, Core `3` alias to `0`).
6. *Master of Arena* decompilation `fdat206.c:29851-29875` (`D_800D4A64`) and `fdat209.c:1006-1060, 17605-17617, 19048-19086` (`func_800542D4`, `func_8007FFF0`, `func_8008389C`).
7. `armored-core-pc` `games/ac1/src/fdat202/fdat202.c:17442-17477` (`AC_NATIVE` analog branch in `func_800766E0`) and `games/ac1/src/main/ovl_stub.c:570` (`analog_360`).

---

## See also

- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
- [Parts](AC1-Parts) — All 138 obtainable parts with per-part Kaze viability notes
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets) — Hidden pickups, rewards, and secret button combos
- [PC Port Guide](AC1-PC-Port-Guide) — Controls, analog/original presets, and settings
- [Research](Research) — Primary retail and source verification index
