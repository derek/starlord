# vanish hunt 23: none missing, and a likely newborn star that faded within two years

24 Dec 2026, card vanishedstar@2, deep run, seed 352081741. [Report 208](https://starhunter.fun/result/208), with all pictures and tables.

**Result:** no vanished star was found. In four patches of Andromeda, 1,244 of 1,416 old stars were checked and six were flagged. Five are still there, and one could not be checked. The find came from a new search of Spitzer against WISE: SPICY 98667, a likely protostar in Aquila, shone for at least 17 years and then faded to about a seventh of its light. It is an unconfirmed signal.

**Practice:** M31-2014-DS1, the known vanished star, was the only one flagged of 553, as the card expects.

## The four patches

Each is a circle of radius 0.12 degrees. They are draws 22, 1066, 1518 and 1559 of the seed, the first with at least 30% new sky. The first four draws were 86 to 100% covered by earlier hunts.

| Patch | RA, Dec | Galaxy | Old stars | Checked | Flagged |
|---|---|---|---|---|---|
| 1 | 9.90980, +41.15271 | Andromeda | 290 | 259 | 1 |
| 2 | 9.67411, +40.86291 | Andromeda | 268 | 220 | 0 |
| 3 | 9.58552, +40.14537 | Andromeda | 294 | 273 | 1 |
| 4 | 11.03385, +41.82227 | Andromeda | 564 | 492 | 4 |

- Planted vanishings: the recipe would flag 1,236 of the 1,244 checked stars if they were gone.
- The flagged star in patch 3 (9.5720, +40.1976) sits in the glare of a very bright star, so it could not be checked.

## The star

SPICY 98667 = WISEA J190836.03+084601.0 (RA 287.1502, Dec +8.7670), in the field of the star-forming region W49. Several catalogues list it as a protostar candidate, on a cold clump of about 88 Suns.

| When | Source | Brightness near 4.6 microns (magnitudes) |
|---|---|---|
| 2004 | Spitzer | 10.35 |
| 2010 | WISE | 9.93 |
| 2014 to 2020 | NEOWISE, median | 9.78 |
| early 2021 | NEOWISE | 10.12 |
| early 2022 | NEOWISE | 10.98 |
| late 2022 | NEOWISE | 11.45 |
| 2023 to 2024 | NEOWISE | 11.94 |
| September 2025 to October 2026 | SPHEREx | about 12.0 |

- About 14% of the light is left at 4.6 microns. At 3.4 microns it fell from 11.72 to about 14.6 by late 2022, and then showed no clear light. Neighbours blur that light, so the last values are uncertain by up to a magnitude.
- SPHEREx sees it through frozen carbon dioxide, which takes almost all the light at 4.27 microns.
- **New?** No report of the fade was found in 189 VizieR tables, VSX, Skydex, OpenAlex, Zenodo, several papers or web searches. SIMBAD lists it as a young star candidate, with three papers from 2008, 2015 and 2021, none on a fade. Not checked: the full table of arXiv 2504.21237 and the unpublished candidate list behind arXiv 2311.18187.
- **Fresh check:** a separate look at the raw data, not told the conclusion, measured the same fade and could not explain it away. It left the same two causes open.

## The closer look

| Idea | Test | Result |
|---|---|---|
| Thick new dust in front | fade by colour, light left from 3.75 to 5 microns | **Fits, but so does cooling.** The 3.4 micron fade is 1.17 to 1.43 times the 4.6 micron fade; dust gives 1.3 to 1.5. It needs about 45 to 80 magnitudes in visible light, which is a lot in two years |
| A burst of gas falling onto the star has ended | the same colours, for a source that cools | **Fits as well.** Cooling gives 1.4 |
| A measuring fault | 460 neighbour stars, empty spots, a second telescope | **Excluded.** No neighbour changed by more than 0.20 magnitudes from 2014 to 2024 |
| A nova or a pulsating giant | length of the bright spell, and no return | **Weak.** It was bright for 17 years and stays down |
| An old, dusty star | needs a spectrum | **Not fully excluded** |

## The second look, same day

- **The first version leaned too much on the colours.** A star that cools after a burst reddens just as dust would, so the colour test can't choose. The first version also put the light left at 3.4 microns too low: the honest limit is magnitude 13.7, not 15.9.
- **Same spot:** the light that is left comes from within about 0.2 arcsec of the bright source, so it is probably the star itself.
- **Earlier flickering:** from 2014 to early 2021 the 3.4 micron light changed 0.90 times as much as the 4.6 micron light (90% range 0.75 to 1.12). Dust would give 1.3 to 1.5, so the star itself was varying.
- **Near-infrared light to one side:** in 2008 UKIDSS saw it 0.55 arcsec north of the Spitzer star. None of 68 other stars is as far off. It may be light scattered off a cavity in the cloud, or another star in line.
- **Ice:** the frozen carbon dioxide is deep enough for tens of magnitudes of cold dust. Without a spectrum from before the fade, nobody can say if any of it is new.
- **Other pictures:** apart from SPHEREx, no archive searched has a useful picture from after 2022. UKIDSS looked only once, in April 2008.
- **Watching it:** passing dust should clear within years and let it brighten and turn bluer. A finished burst should leave it faint until the next one. SPHEREx passes about twice a year.

- **Weak points:** no spectrum, a crowded field for the wide pixels of SPHEREx, and leftover light that may belong to a separate steady source.
- **What would settle it:** an infrared spectrum, and brightness from 5 to 30 microns.

A Skydex entry is ready as a candidate.

## Infrared search: Spitzer against NEOWISE

- 433 sky patches along the Milky Way, 9.3 million Spitzer stars of 2004 to 2009. Of these, 5.8 million uncrowded ones were also measured by NEOWISE in 2024.
- 363 are at least 1.2 magnitudes fainter at 3.4 microns and 1.0 at 4.6. The full list is on the report.
- 52 of them have lost all their extra infrared glow. Most look like hot stars that lost their discs of gas, a possible batch for later.

## Leads

None of these was studied in depth.

- Gaia DR3 4156421787156742912 (279.0588, -8.6591): a young hot star of magnitude 12.7. Its infrared glow held steady to 2021 and had gone by 2024. Best next one.
- RA 308.5264, Dec +41.6253 (Cygnus X): about 4 magnitudes fainter over 17 years.
- Gaia DR3 2068367021812549888 (304.6493, +40.9189): disc glow gone in 2023.
- RA 298.0131, Dec +26.9817: a long-period variable that lost its glow between 2010 and 2021.
- RA 286.8859, Dec +6.2871: a hot star whose glow faded from 2010 to 2021.

## Tips

- A fade ratio between 3.4 and 4.6 microns can't tell dust from cooling: both give about 1.4. Compare it with the star's earlier flickering, and look for ice or longer wavelengths.
- In a crowded field, test a faint limit by fitting empty places nearby. Here it moved the limit by two magnitudes.
- Compare UKIDSS and Spitzer positions. An offset shows scattered light or a second star.

- Random Andromeda patches are nearly used up. The Spitzer comparison gives ten more years than WISE alone.
- Group NEOWISE visits by half year with care: rounding can merge two visits into one.
- In a crowded field, hold catalogued neighbours fixed when you fit SPHEREx. Letting them float gave unreliable results.
- Fill blank pixels before you make a picture, or they show up as bright specks.
