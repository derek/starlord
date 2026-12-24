# vanish hunt 24: none missing, and a hot star that seems to have lost its disc

24 Dec 2026, card vanishedstar@2, deep run, seed 720410872. [Report 213](https://starhunter.fun/result/213), with all pictures and tables.

**Result:** no vanished star was found. In four patches of Andromeda and Triangulum, 1,049 of 1,312 old stars were checked. Three new ones were flagged and all three are still there. The find is the best lead of [hunt 23](23-aquila-protostar-faded.md): a hot star in Scutum whose infrared glow, strong from 2004 to 2020, was almost gone by 2024. It is an unconfirmed signal.

**Practice:** M31-2014-DS1, the known vanished star, was the only one flagged of 553, as the card expects. It also lies in patch 1, where the recipe caught it again.

## The four patches

Each is a circle of radius 0.12 degrees.

| Patch | RA, Dec | Galaxy | Old stars | Checked | Flagged |
|---|---|---|---|---|---|
| 1 | 11.35821, +41.45589 | Andromeda | 391 | 354 | 2 (one is M31-2014-DS1) |
| 2 | 11.86198, +42.17176 | Andromeda | 320 | 125 | 1 |
| 3 | 23.15568, +30.70532 | Triangulum | 261 | 235 | 1 |
| 4 | 10.50965, +41.68602 | Andromeda | 340 | 335 | 0 |

- Planted vanishings: the recipe would flag 1,046 of the 1,049 checked stars if they were gone.
- 188 stars of patch 2 have fewer than two recent photos, so they could not be checked.

## The star

Gaia DR3 4156421787156742912 = 2MASS J18361410-0839325 = ZTF18abqidgz (RA 279.05874, Dec -8.65908), magnitude 12.7. Catalogues list it with hydrogen emission and as a young star candidate.

| When | 3.4 microns | 4.6 microns |
|---|---|---|
| 2010 | 7.68 | 7.28 |
| 2014 to 2017 | about 7.9 | about 7.5 |
| 2018 to 2020, median | 7.64 | 7.31 |
| early 2021 | 7.97 | 7.45 |
| early 2022 | 8.18 | 7.59 |
| late 2022 | 9.09 | 8.62 |
| early 2023 | 9.67 | 9.48 |
| early 2024 | 9.95 | 9.99 |
| September 2025 to October 2026 (SPHEREx) | 10.09 | 10.02 |

- **What is left:** 12% of the light at 3.4 microns and 8.5% at 4.6.
- **Visible light went first.** Half of the fade was over by 2020.2 in green light and 2020.8 in red, but only by 2022.3 to 2022.5 in the infrared. Green light fell by 0.58 magnitudes and red by 0.89, and the star became bluer.
- **Best guess:** a Be star, a fast-spinning hot star with a disc of gas, that lost nearly all of its disc, starting near the star.
- **How unusual?** The largest change at 3.4 microns is 2.36 magnitudes. A published list of 3,300 stars that gain and lose such discs (arXiv 2611.02450) reaches 2.12. This star is not on it.

## The closer look

| Idea | Test | Result |
|---|---|---|
| Dust moved in front | colours of the fade | **Excluded.** The star became bluer, and the infrared faded most |
| It lost a dusty disc, like a young star | colour of the lost light | **Unlikely.** Dust at 1,500 K would give 0.25 mJy in red light, and 720 were lost |
| It lost a disc of hot gas | the same | **Fits.** The lost light falls smoothly from green to 4.6 microns |
| Is the star bare now? | fit of a hot star behind dust | **Yes, as far as we can see.** Seven bands agree within 0.09 magnitudes, with 5.2 magnitudes of dust in the way |
| A measuring fault | 428 neighbours in WISE, 14 in ZTF, a third telescope | **Unlikely.** No neighbour shared the fade |

- **Not a newborn star, probably:** it is a likely member of the cluster CWNU 1388, about 50 million years old and 2,870 parsecs away. That cluster's own dust value, 5.0 magnitudes, agrees with the fit.
- **New?** No report of the fade in 178 VizieR tables, VSX, Gaia's variable stars, Skydex, OpenAlex, Zenodo, a 2024 list of Be stars or web searches. SIMBAD did not answer.
- **Weak points:** no spectrum since the fade, near-infrared light from before it dates from 1999, the temperature is assumed, and the comparison list has its own selection rules. WISE was slightly overexposed before the fade, but Spitzer gave the same level.
- **What would settle it:** one spectrum with the red hydrogen line. A bare star shows it dark.

A Skydex entry is ready as a candidate.

## Leads

From hunt 23's list, not studied in depth and not on the list of 3,300:

- RA 290.2462, Dec +13.2858: 3.4 micron magnitude 9.0 to 10.9.
- RA 286.8859, Dec +6.2871: 8.5 to 10.0.
- RA 298.0131, Dec +26.9817; RA 281.9780, Dec -1.1179; RA 309.0712, Dec +41.1754; RA 304.6493, Dec +40.9189; RA 156.4461, Dec -58.3577.

Already on that list, so not new: RA 145.4354, Dec -54.3468 and RA 334.5349, Dec +58.5433.

## Tips

- To tell gas from dust, subtract the light after the fade from the light before it, correct for dust in the way, and look at red and green light. Dust can't shine there.
- Compare the timing by colour. A gas disc that clears from the inside fades first in visible light and last in the infrared.
- Compare any fading hot star with the list behind arXiv 2611.02450 first. It comes with WISE light curves.
