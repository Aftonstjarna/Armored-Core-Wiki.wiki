> [Home](Home) · [Armored Core (1997)](Armored-Core-1997) · [Missions](AC1-Missions) · Destroy Plus Escapee

# Mission 22: Destroy Plus Escapee

Retail mission briefing, payout details, and unlocks for *Destroy Plus Escapee*, part of the [Armored Core (1997) campaign](AC1-Missions).<sup>[&#91;1&#93;](#references)</sup>

| At a Glance | Details |
|---|---|
| **Employer** | Murakumo Millennium |
| **Location** | Old Jiriera City Building |
| **Availability Window** | 19–20 |
| **Route** | Any |
| **Payout** | 0 C advance / 5,000 C reward (5,000 C total) |
| **Alignment Shift** | Neutral |
| **Ranking Points** | `+350` on clear |
| **Enemy Forces** | 1 AC |
| **Objective** | Destroy the AC |
| **Music Track** | Dynamic / mission-scripted |
| **Unlocks & Notes** | Hidden part: [GBG-XR](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11) |

**Contents:** [Mission Briefing](#mission-briefing) · [Mission Details and Unlocks](#mission-details-and-unlocks) · [Technical Data](#technical-data) · [References](#references) · [See also](#see-also)

---

## Mission Briefing

> A subject from the "Plus" next- generation experiments has escaped from the lab.
>
> We cannot divulge any details, but a certain experiment seems to have adversely affected the mind of the subject. An eye witness said that the subject is completely deranged.
>
> An ex-Raven, he ran amuck with his AC in the city, mowed down a Guard detachment and ran away above ground. We found him in an abandoned skyscraper in the old city.
>
> If we leave the situation as is, we don't know when he will start running amuck again. Go to the skyscraper now and destroy him and his AC.
>
> We regret having to resort to such measures, but there is nothing else we can do. The footing is very poor at the site, so if you enter into combat, be very careful not to fall.
>
> When he escaped, he took a prototype AC part with him. You don't have to return the AC part. If you find it, it's yours. We are counting on you.

*Verbatim briefing from retail mission archive.*<sup>[&#91;1&#93;](#references)</sup>

---

## Mission Details and Unlocks

- **Payout:** Pays 0 C up front and 5,000 C upon completion (5,000 C total) before repair and ammo deductions.<sup>[&#91;1&#93;](#references)</sup>
- **Ranking points:** Clearing awards `+350` ranking points.<sup>[&#91;1&#93;](#references)</sup>
- **Hidden part — [GBG-XR](AC1-Hidden-Parts-and-Secrets#hidden-field-pickup-parts-11) (Generator):** Located in the southeast starting shaft: move a short distance northeast (at your 1–2 when spawned, `485` units horizontally) into the vertical building shaft and drop straight down `2,500` units onto the intermediate floor/ledge separating the upper and lower shaft chambers. Coordinates: `(-7107, -3412, -3714)`. The mission continues normally after pickup, and selling the part moves it into shop stock.<sup>[&#91;2&#93;](#references)</sup>

---

## Technical Data

| Property | Value |
|---|---|
| Mission Hex ID | `0x18` |
| Overlay / Data File | `FDAT_048.BIN` / `FDAT_049.BIN` |
| Availability (`lo` / `hi`) | `19` / `20` |
| Route `kind` | `0` |
| Alignment `rankTbl` | `0` |
| Ranking `payTbl` | `350` |
| BGM (`unkC04`) | Dynamic / mission-scripted — `0xFF` (scripted or none) |
| `MIS.T` Briefing Pages | `[384, 386, 388, 390, 392, 394, 396, 398]` |
| Hidden Part Slot / Event | `0x43` (`GBG-XR`), `cmd=7`, pos `(-7107, -3412, -3714)` |
| Player Spawn (`-Y` up) | `(-7443, -5912, -4064), yaw 0°` |

---

## References

1. `GG/MS/MIS.T` subfile 0 (`State3750 + 0xC4` in `fdat201.h`) and briefing entries (`ent[p + 1]` for pages `[384, 386, 388, 390, 392, 394, 396, 398]`).
2. Hidden part `GBG-XR` (`0x43`) and player spawn extracted from `FDAT_049.BIN` (Chunks 7, 9, 12); event `cmd=7` (`func_8008A0B0` in `fdat202.c:24648-24651`).

---

## See also

- Previous: [Mission 21: Stop Security MT](AC1-Mission-21-Stop-Security-MT)
- Next: [Mission 23: Repulse Enemy Attack](AC1-Mission-23-Repulse-Enemy-Attack)
- [Missions](AC1-Missions) — Full campaign mission table
- [Hidden Parts and Secrets](AC1-Hidden-Parts-and-Secrets) — Full unlockables list
- [Armored Core (1997)](Armored-Core-1997) — AC1 guide hub
