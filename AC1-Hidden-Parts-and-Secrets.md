> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · Hidden Parts and Secrets

# Armored Core (1997) — Hidden Parts and Secrets

All hidden field-pickup parts, free mission-clear rewards, campaign milestone shop unlocks, secret button combos, and Human Plus callsign easter eggs verified against `FDAT_201.BIN`, `FDAT_202.BIN`, and odd mission data files (`FDAT_013.BIN`–`FDAT_089.BIN`).

| At a Glance | Details |
|---|---|
| **Hidden Field Pickups** | 11 parts (`k_hidden` in `fdat201.c`) |
| **Mission-Clear Reward Parts** | 3 parts (`LN-SSVT`, `SP-SAP`, `SP-AXL`) |
| **Milestone Shop Unlocks** | 7 parts (`count >= 11` and `count >= 21`) |
| **Secret Retail Button Combos** | 5 documented combinations |
| **Special Human Plus Callsigns** | `Rebel266`, `Rebel331`, `Rebel417`, `Rebel821` |

**Contents:** [Hidden Field-Pickup Parts (11)](#hidden-field-pickup-parts-11) · [Mission-Clear Reward Parts (3)](#mission-clear-reward-parts-3) · [Campaign Milestone Shop Unlocks (7)](#campaign-milestone-shop-unlocks-7) · [Secret Retail Button Combos](#secret-retail-button-combos) · [Human Plus Special Callsigns](#human-plus-special-callsigns) · [See also](#see-also)

---

## Hidden Field-Pickup Parts (11)

Each hidden part is tracked in `D_80031A94[slot]` (owned) or `D_80031B34[slot]` (shop stock). Once acquired, the pickup object no longer spawns in its mission. Selling a hidden part moves it into shop stock so you can buy it back, and it continues counting toward retail `Overall %`. Sorted by playable campaign order (`Lo–Hi`).

| Window (Lo–Hi) | Mission ID & Title | Slot | Part Name | Category | Overlay | Event Cmd | Coordinates `(X, Y, Z)` |
|---:|---|---|---|---|---|---|---|
| 1–3 | `0x22` Eliminate Strikers | `0x6D` | `WR-L24` | Back Large Rocket | `FDAT_068` | `cmd=7` | `(-11, -1625, -14423)` |
| 11–15 | `0x09` Destroy Fuel Depot | `0x8E` | `WG-1-KARASAWA` | Right Arm Laser Rifle | `FDAT_018` | `cmd=7` | `(-3300, -1250, 27250)` |
| 12–14 | `0x08` Guard Freight Train | `0x02` | `HD-X1487` | Head | `FDAT_016` | `cmd=7` | `(3168, 0, -7645)` |
| 16 | `0x06` Secret Factory Recon | `0x5F` | `WM-S60/4` | Back Small Missile | `FDAT_012` | `cmd=7` | `(-15307, -625, -14663)` |
| 16 | `0x28` Guard Factory Entrance | `0x59` | `B-T001` | Booster | `FDAT_080` | `cmd=7` | `(14687, -625, 12772)` |
| 17–21 | `0x11` Guard Wharf Warehouse | `0x7A` | `RZT-333` | Back Radar | `FDAT_034` | `cmd=6` | `(-1933, -63, 2650)` |
| 19–20 | `0x18` Destroy Plus Escapee | `0x43` | `GBG-XR` | Generator | `FDAT_048` | `cmd=7` | `(-7107, -3412, -3714)` |
| 19–23 | `0x07` Exterminate Organisms | `0x48` | `QX-AF` | FCS | `FDAT_014` | `cmd=7` | `(-14224, 9114, -17705)` |
| 26–29 | `0x2C` Kill "Struggle" Leader *(Chrome)* | `0x92` | `LS-99-MOONLIGHT` | Left Arm Laser Blade | `FDAT_088` | `cmd=7` | `(-17356, 31800, 10749)` |
| 29–31 | `0x19` Destroy Intruders *(Murakumo)* | `0x88` | `WG-FG99` | Right Arm Flamethrower | `FDAT_050` | `cmd=7` | `(-3597, 2500, -10)` |
| 32 | `0x2B` Retake Air Cleaner *(Murakumo)* | `0x7D` | `WX-S800-GF` | Back Dual Missile | `FDAT_086` | `cmd=7` | `(6829, -3125, -2513)` |

> [!NOTE]
> `RZT-333` (`0x7A`) in `0x11` *Guard Wharf Warehouse* uses event command `cmd=6` (`func_8008A0B0` in `fdat202.c:24641-24647`), which grants the part and immediately ends the mission as a failure (`func_8004C318(0x100)`). Once `RZT-333` is owned or in shop stock, `0x11` is removed from normal campaign rotation. The other 10 hidden parts use `cmd=7`, which grants the part and lets the mission continue normally.

---

## Mission-Clear Reward Parts (3)

Clearing these three missions grants a free part directly into the Garage (`fdat201.c:20464-20476`), provided the part is neither owned nor already in shop stock. Sorted by playable campaign order (`Lo–Hi`).

| Window (Lo–Hi) | Mission Required | Slot | Part Name | Category |
|---:|---|---|---|---|
| 6–10 | Clear `0x02` Remove Gun Emplacement | `0x1E` | `LN-SSVT` | Legs |
| 17–20 | Clear `0x24` Stop Gang, "Dark Soul" | `0x52` | `SP-AXL` | Optional (FCS Accelerator) |
| 22–25 | Clear `0x0D` Prototype MT Test (Chrome) | `0x50` | `SP-SAP` | Optional (Absorber) |

---

## Campaign Milestone Shop Unlocks (7)

Seven parts are added to the shop stock automatically as the internal campaign counter (`D_801F3750_m.count`) reaches `11` and `21` (`fdat201.c:20505-20529`).

| Threshold | Slot | Part Name | Shop Stock Added |
|---|---|---|---|
| `count >= 11` (`0x0B`) | `0x1F` | `LN-3001` | `1` |
| `count >= 11` (`0x0B`) | `0x28` | `LN-D-8000R` | `1` |
| `count >= 11` (`0x0B`) | `0x37` | `LFH-X5X` | `1` |
| `count >= 11` (`0x0B`) | `0x3C` | `LC-MOS4545` | `1` |
| `count >= 21` (`0x15`) | `0x63` | `WM-L201` | `2` (dual mount) |
| `count >= 21` (`0x15`) | `0x70` | `WC-LN350` | `2` (dual mount) |
| `count >= 21` (`0x15`) | `0x73` | `WC-XC8000` | `2` (dual mount) |

---

## Secret Retail Button Combos

Verified directly in `fdat201.c` and `fdat202.c` input bitmask checks.

| Function | Button Combination | Where to Use | Source |
|---|---|---|---|
| First-Person Camera | Hold `Start + Square + Triangle` | Pause / unpause during a mission | `fdat202.c:17593` (`0x890`) |
| HUD-Off / Clean View | Hold `Start + Cross + Circle` | Pause / unpause during a mission | `fdat202.c:17596` (`0x860`) |
| Abort Mission Prompt | Press `Select` | While paused in a mission | `fdat202.c:17603` (`0x100`) |
| 3D Overhead Map (`#Location Now`) | Press `Select` | Active gameplay in a mission | `fdat202.c:18017` (`0x100`) |
| Pilot Rename | Hold `Select` | Opening *Change Name* in Garage (blocked if Human Plus is active) | `fdat201.c:13393` (`0x100`) |
| Pilot Rename (Human Plus Override) | Hold `Right + Square + L2 + R2` | Opening *Change Name* in Garage (works even with Human Plus active) | `fdat201.c:13393` (`0x2083`) |

---

## Human Plus Special Callsigns

Each time a Human Plus reset runs (`func_8009C6DC` in `fdat201.c:27347-27405`), the game overwrites the pilot name with `Rebel###`, drawing three random digits (`0`–`9`). A fourth PRNG draw (`0..15`) has a `4/16` (`25%`) chance of overriding the three digits to one of four fixed callsigns:

| Fourth Draw (`& 0xF`) | Forced Callsign |
|---:|---|
| `0` | `Rebel266` |
| `1` | `Rebel331` |
| `4` | `Rebel417` |
| `5` | `Rebel821` |

---

## See also

- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
- [Missions](AC1-Missions) — Full mission list and payout table
- [Human Plus](AC1-Human-Plus) — Debt trigger and enhancement levels
