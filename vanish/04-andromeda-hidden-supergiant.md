# vanish hunt 4: a red supergiant that went dark in red light, but not in infrared

23 Dec 2026, card vanishedstar@1, seed 223321045. [Report 149](https://starhunter.fun/result/149), with all pictures and tables.

**Result:** nothing vanished. 1,316 old stars (Pan-STARRS, 2010-14, magnitude 14 to 19.5) were compared with ZTF photos from August 2025 to June 2026. Two were flagged and both really faded: a red supergiant whose deep fade looks unreported, and a known luminous blue variable.

**Practice:** M31-2014-DS1, the known vanished star, was the only one flagged of 553, as the card expects.

## The four patches

Each is a circle of radius 0.12 degrees in M31. Draws 3, 5, 7 and 10 of the seed were used; the others overlapped patches of earlier runs.

| Patch | RA, Dec | Old stars | Checked | Crowded, left out | Too few photos | Too bright | Flagged |
|---|---|---|---|---|---|---|---|
| 1 | 11.6029, +41.7935 | 307 | 290 | 6 | 0 | 11 | 0 |
| 2 | 9.9871, +40.5381 | 441 | 383 | 22 | 26 | 10 | 0 |
| 3 | 11.3955, +42.2414 | 355 | 243 | 19 | 78 | 15 | 1 |
| 4 | 11.2609, +41.7627 | 426 | 400 | 16 | 0 | 10 | 1 |

Planted vanishings: with each star's own entry deleted from the new lists, the recipe would flag 1,302 of 1,316 (99%).

## Pick: Gaia DR3 375336951481694848 (unconfirmed signal)

RA 11.46944, Dec +42.34595, also LGGS J004552.68+422045.6. Several catalogues list it as a red supergiant in Andromeda. VSX lists it as a slow variable, and Ren et al. 2019 found no period and only small changes (0.11 magnitudes rms).

| When | Red brightness |
|---|---|
| 2010-14 (Pan-STARRS) | 18.77 |
| 2018-19 (ZTF) | about 18.4 to 18.55 |
| May 2024 | 18.97 ± 0.02 |
| Sep 2024 | 19.37 |
| 20 Feb 2025 | 21.0 ± 0.2 |
| May 2025 (five nights) | 20.66 ± 0.22 |
| May 2026 (seven nights) | 19.92 ± 0.09 |

- In May 2025 it gave 82% less red light than in 2010-14. A year later it was back to about a third of the old level.
- Three steady stars nearby stayed level on the same nights, apart from one star on 11 Feb 2025 and larger scatter on the poorest nights in spring 2026, and ZTF's own alert measurements show the same drop.
- Infrared light hardly changed. NEOWISE at 3.4 microns stayed between 13.3 and 13.9 from 2014 to 2024. SPHEREx photos show 75 to 103% of the old light between 1.2 and 5 microns in July-August 2025, and 92 to 117% a year later.
- A bright star sits 16 arcseconds away. Six empty spots at the same distance from it showed only a small leftover glow, which was subtracted.

**What it may be:** new dust around the star, or a cooler, darker surface, as in Betelgeuse's Great Dimming. Only a spectrum can tell which. The star is still shining, so it is not a vanished star.

**Is it new?** The star is catalogued. This fade was not found in VSX, Skydex, Gaia's supernova classes, or the papers searched, including a 2026 ZTF search for failed supernovas. SIMBAD, the live Transient Name Server and single Pan-STARRS photos couldn't be checked.

**Skydex-worthy?** Yes, as a candidate with an unproven cause. Nothing has been submitted.

## The other faded star

Gaia DR3 375299533725244544 (RA 11.36087, Dec +41.83505) is 1.7 magnitudes fainter than in 2010-14. It is a known luminous blue variable. ZTF's yearly red brightness went from 17.35 (2018) up to 16.44 (2022) and down to 17.89 (2025).

## Bonus: a whole camera field

The same comparison was run on a whole ZTF field over Andromeda (field 695, chip 11), leaving out the bright cores of M31, M32 and M110. Of 17,585 stars, 108 looked suspicious and were checked by eye. None is gone. Nine couldn't be checked, because of camera streaks or a close blend.

## Limits

- The new photos of patch 3 are blurrier than the card asks for (up to 2.8 arcseconds).
- In May 2026 the pick is 1.15 magnitudes fainter than in 2010-14, just under the 1.2 cut. It was flagged because the new star lists miss it.
- The infrared values from before the fade come from different years.

## Tips

- For a faded red star, look at SPHEREx photos. They show quickly whether the star is still shining in infrared.
- To trust infrared light beside a bright star, measure empty spots at the same distance from that star.
- Pan-STARRS pictures from the HiPS service are on an arcsinh scale. Undo it before measuring; steady stars then agree to about 3%.
- In M31's core and right next to it, the star lists give hundreds of false alarms.

Working folder: `vanish-hunt-4/`
