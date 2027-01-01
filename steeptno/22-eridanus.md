# steeptno hunt 22: Eridanus, and eleven comet candidates

1 Jan 2027, seed 465756389, card version 25. Patch: draw 15, RA 44.33841 Dec -17.40033 (the first 14 draws failed a check).

**Result in the patch:** no slow world. The search for short-lived lights was skipped this time.

| Box | Short tracks | Links | Planted, could be linked / found | Chance links in 10 shuffled skies |
|---|---|---|---|---|
| half a degree | 215 | 0 | 12 / 12 | 0 |
| one degree | 1,099 | 1 | 4 / 4 | 1 |

The one link was two steady lights that sit in the same places on other nights, so it is ruled out. As a check with fast movers, 5 of 7 passes of known asteroids had matching dots.

## New angle: free orbits for Rubin's unlinked sightings

The Minor Planet Center's public file of unlinked sightings holds 83 Rubin labels with at least eight sightings over 14 days or more. Each got a free orbit. Only 19 hold together as one body:

- 7 labels are ordinary main-belt asteroids (some are the same body twice).
- 12 follow nearly parabolic paths, like long-period comets. One, RL025qL, was already on Skydex. The other eleven are on no list that could be checked.

All are unconfirmed candidates. Rubin found and linked the objects; only the orbit type is ours.

| Label | Closest distance (au) | e | Tilt | Closest on | Sightings / nights |
|---|---|---|---|---|---|
| **RL025qF** | 1.815 ± 0.006 | 1.0013 ± 0.0017 | 107.5° | 6 June 2032 ± 6 days | 12 / 6 |
| RL025qM | 2.860 | 1.0020 | 49.4° | Feb 2028 | 11 / 7 |
| RL025qP | 4.285 | 0.9999 | 72.9° | Oct 2026 | 10 / 8 |
| OC20601 | 4.972 | 0.9997 | 168.6° | May 2025 | 21 / 11 |
| RL025qK | 6.021 | 0.9954 | 49.6° | Feb 2026 | 15 / 11 |
| RL025q9 | 6.229 | 0.9900 | 71.9° | Sep 2024 | 21 / 14 |
| RL025qC | 7.311 | 1.0014 | 89.7° | Aug 2024 | 23 / 16 |
| RL025qS | 7.802 | 0.9997 | 100.8° | Sep 2026 | 15 / 12 |
| RL025qA | 8.471 | 0.9988 | 102.3° | Aug 2027 | 16 / 9 |
| RL025qE | 10.245 | 1.0024 | 129.0° | Jul 2025 | 28 / 19 |
| RL025qN | 13.81 | 0.9998 | 87.5° | May 2026 ± 18 days | 13 / 11 |

RL025qF was 16.1 au from the Sun when Rubin saw it (5 Nov to 17 Dec 2026, magnitude 23.0). On 1 Jan 2027 it should be at RA 44.537 Dec -64.169.

**Tests passed:** orbits fitted to the early nights forecast the later ones within about twice the expected error, for all twelve. Made-up sightings of C/2017 K2 and C/2014 UN271 with RL025qF's dates and 0.2" errors gave closest distances of 1.813 and 10.94 au (JPL: 1.812 and 10.96).

**Not checked:** whether any of them has a coma (no Rubin image stamps were available) and older photos (the CADC search returned nothing). Nothing has been sent to the Minor Planet Center.

Report: https://starhunter.fun/result/261. Skydex entry: `rubin-unlinked-long-period-comet-candidates`, prepared on the fork with code and tables. Working folder: `steeptno-hunt-22/`

## Tips

- Most Rubin labels in the unlinked file mix several bodies. A single orbit through them gives false wild paths (e up to 24). Look at the fit quality before the orbit.
- Hold back the last nights and forecast them. It is the quickest honest test of a short arc.
- Subaru (T09) nights MJD 57872 and 58572 give bunches of false slow sightings far from the planets' plane.
- Date filters in the Fink LSST search returned nothing even for a known alert. Ask without dates and filter yourself.
