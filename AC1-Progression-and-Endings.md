> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · Progression and Endings

# Armored Core (1997) — Progression and Endings

Ranked Ravens, corporate alignment branching, retail completion math, Free Play / Overweight AC unlocks, FMV triggers, and Versus mode verified against `FDAT_201.BIN`, `fdat201.c`, and mission overlays.

| At a Glance | Details |
|---|---|
| **Ranked Ravens** | 15 listed (`D_800BDFC8`); 5 defeatable in campaign |
| **Route Split Point** | `count >= 26` (`0x1A`), branching at ranks `26`–`34` |
| **Retail `Overall %`** | `(hidden + defeated_rivals + cleared_missions) * 100 / 63` |
| **Overweight AC Unlock** | Clearing all 47 playable missions (`D_80039D22 = 1`) |
| **FMV Cutscenes** | 9 `.STR` files (`ACOPA`, `ACOPB`, `DEMOPLAY`, `ACED1`–`ACED5`, `STAFF`) |
| **VS Stages** | 5 Split-Screen (`0x50`–`0x54`) / 5 Link (`0x5A`–`0x5E`) |

**Contents:** [Raven Rankings](#raven-rankings) · [Corporate Alignment and Route Split](#corporate-alignment-and-route-split) · [Retail Overall Completion Formula](#retail-overall-completion-formula) · [Free Play and Overweight AC Unlock](#free-play-and-overweight-ac-unlock) · [Story Cutscenes and Endings](#story-cutscenes-and-endings) · [Versus Mode](#versus-mode) · [See also](#see-also)

---

## Raven Rankings

All 15 fixed Raven entries read from `D_800BDFC8` and starting scores from `D_800BE0C8` in `FDAT_201.BIN`. Only **5** entries have defeat triggers in AC1; the remaining 10 stay active and gain randomized score bonuses after missions (`fdat201.c:20531-20535`).

| Index | Pilot Name | AC Name | Starting Score | Defeat Trigger in AC1 |
|---:|---|---|---:|---|
| `0` | Hustler One | Nine-Ball | `9000` | Clear `0x31` Destruction of Ravens (`fdat098.c:964`) |
| `1` | Losvaize | Valkyrie | `7500` | Defeat in `0x1C` Attack Urban Center (`fdat056.c:853`) |
| `2` | Barutazaru | Fefnir | `7000` | Clear `0x1B` AC Battle (`fdat201.c:20481`) |
| `3` | Wolf | Fenrir | `6500` | None in AC1 |
| `4` | Crescent Moon | Crescent Moon | `4500` | None in AC1 |
| `5` | Lynx Minx | Pretty Kitty | `4300` | None in AC1 |
| `6` | Nick Kawasaki | Dragon Killer | `3500` | None in AC1 |
| `7` | Mizuho Kamui | Kamui mk. 17 | `3400` | Clear `0x1A` Destroy Plane Computer (`fdat201.c:20479`) |
| `8` | Peace Maker | Blue Steel | `2700` | None in AC1 |
| `9` | White Queen | Check Mate II | `2500` | None in AC1 |
| `10` | Puryunu Touri | Toufuku-go | `2400` | None in AC1 |
| `11` | Invincible Q | Bounty | `2400` | None in AC1 |
| `12` | Boss Savage | Sledgehammer | `2400` | Clear `0x2F` Mop Up Chrome Remnants (`fdat201.c:20483`) |
| `13` | Dynamitable | Blockbuster | `2400` | None in AC1 |
| `14` | Falcon | Vigilante | `2400` | None in AC1 |

---

## Corporate Alignment and Route Split

Each mission carries a signed alignment value `rankTbl[id]` (`-3` to `+3`). On mission clear it is added to `unk28`; on mission failure it is subtracted (`fdat201.c:20487, 20501`).

Starting at campaign counter `count >= 26` (`0x1A`), `func_80086F10` (`fdat201.c:20639-20647`) filters missions by `kind`:

| Alignment (`unk28`) | Allowed `kind` Values | Route | Key Exclusive Missions |
|---|---|---|---|
| `unk28 > 0` | `0`, `1`, `2` | **Murakumo** | `0x2A` Release Organisms (`26–28`), `0x19` Destroy Intruders (`29–31`), `0x2B` Retake Air Cleaner (`32`), `0x17` Chrome Uprising (`33`), `0x15` Mop Up Chrome Remnants (`34`) |
| `unk28 < 0` | `0`, `-1`, `-2` | **Chrome** | `0x2C` Kill "Struggle" Leader (`26–29`), `0x13` Destroy Space Catapult (`29–31`), `0x29` Capture Space Station (`32`), `0x14` Destroy Base Generator (`33`), `0x16` Destroy "Justice" (`34`) |
| `unk28 == 0` | `0`, `1`, `-1`, `3` | **Neutral** | Includes both `kind = 1` and `kind = -1` missions; excludes `±2` |

Both routes converge at `0x2F` (*Mop Up Chrome Remnants*) and the final sequence `0x30` / `0x31`.

---

## Retail Overall Completion Formula

On PlayStation (`fdat201.c:2548`), the Nest displays:

```c
(hidden_parts + defeated_rivals + cleared_missions) * 100 / 63
```

- `hidden_parts`: `0`–`11` (counts each of the 11 hidden parts owned or in shop stock)
- `defeated_rivals`: `0`–`5` (`func_800B1ED0()`, counts cleared entries in `D_80049E74[0..14]`)
- `cleared_missions`: `0`–`47` (`func_80086750()`, counts entries `1..0x32` excluding `0x10`, `0x1D`, `0x27` with clear bit set)
- Total denominator: `11 + 5 + 47 = 63`.

In `armored-core-pc`, this percentage readout is replaced with the 27-achievement completion percentage (`Host_AchPercent()`). Pressing Confirm on it opens the native Achievements menu.

---

## Free Play and Overweight AC Unlock

Once all 47 playable campaign missions are marked cleared (`func_800867C4()` returns `1`), two unlocks activate (`fdat201.c:20461-20462, 20693`):

1. **Free Play:** All missions with `lo != -1` remain selectable regardless of current campaign counter or alignment.
2. **Overweight / Over-energy sorties:** `D_80039D22` is set to `1`. The Garage still prints `"Illegal machine."` when your AC exceeds leg weight or core/generator energy limits, but no longer blocks launching into a mission.

---

## Story Cutscenes and Endings

Movie table `D_800BDC68` in `FDAT_201.BIN` lists all 9 disc `.STR` streams:

| Index | Disc File | Frames | Verified Trigger |
|---:|---|---:|---|
| `0` | `\GG\STR\ACOPA.STR;1` | `1930` | Title opening movie A (alternates with `DEMOPLAY`) |
| `1` | `\GG\STR\DEMOPLAY.STR;1` | `2140` | Title idle demo movie (alternates with `ACOPA`) |
| `2` | `\GG\STR\ACOPB.STR;1` | `1720` | Fallback if `ACOPA.STR` fails to open |
| `3` | `\GG\STR\ACED1.STR;1` | `1240` | Triggered via mail/event hook `arg0 == 0x15` with `D_80041B5D & 2` |
| `4` | `\GG\STR\ACED2.STR;1` | `1300` | Triggered via mail/event hook `arg0 == 0x16` with `D_80041B5E & 2` |
| `5` | `\GG\STR\ACED3.STR;1` | `1390` | Campaign ending movie (followed immediately by `STAFF.STR`) |
| `6` | `\GG\STR\ACED4.STR;1` | `940` | Human Plus surgery reset (`func_8009C6DC`) |
| `7` | `\GG\STR\ACED5.STR;1` | `370` | Failure movie on `0x15`, `0x16`, `0x2F`, or `0x30` (`fdat201.c:27148-27150`) |
| `8` | `\GG\STR\STAFF.STR;1` | `3280` | Staff credits (plays immediately after `ACED3.STR`) |

---

## Versus Mode

Retail AC1 supports two 2-player Versus modes, both with **5 stages** selectable via `VS STAGE` and configurable duration via `VS TIME LIMIT`:

- **Split-Screen VS (`FDAT_204.BIN`):** Stage IDs `0x50`–`0x54` (`D_80039CAE` cursor range).
- **Link / LAN VS (`FDAT_203.BIN`):** Stage IDs `0x5A`–`0x5E` (`D_80039CAE` cursor range). In `armored-core-pc`, Link VS runs over TCP rather than a PS1 Link Cable; see [PC Port Guide](AC1-PC-Port-Guide#lan-versus-play).

---

## See also

- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
- [Missions](AC1-Missions) — Full mission list and `Lo–Hi` / `Kind` flags
- [Human Plus](AC1-Human-Plus) — Debt reset and `ACED4.STR` surgery trigger
- [PC Port Guide](AC1-PC-Port-Guide) — Custom cutscenes, LAN VS, and achievements
