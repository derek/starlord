# erupt hunt 17: a baby star that keeps flaring up

24 Dec 2026, card eruptingstar@1, seed 637146411. [Report 218](https://starhunter.fun/result/218), with all pictures and tables.

**Result:** one unconfirmed signal, from a bonus search. WISEA J043044.23+355951.0 is a listed baby star, buried in the California Cloud. It flared in 2017 and in 2022, and it was brightening again in August 2026. It is probably swallowing gas in bursts. The star and its 2017 flare were already known. We found no report of the 2022 and 2026 flares.

**What was different:** hunt 14 looked for stars that lit up after WISE was switched off, but only close to the Milky Way's midline. This one did the same for 45 nearby star nurseries away from it: 356 patches, 1,195 square degrees, of which 96% was covered. It also went about three times fainter.

**Practice:** the bonus search picked up three known events without help: a 2026 nova in Scutum (AT 2026stb), Gaia21bkw, and the 2026 outburst of 2MASS J16001844-2230114 in Upper Scorpius.

## The count

| Bonus search | |
|---|---|
| SPHEREx pictures read | 286 |
| Different bright spots | 19,904 |
| Over 0.9 magnitudes brighter than WISE predicts, away from bright stars | 1,929 |
| Seen again in other pictures | 1,179 |
| Changed by more than 1.7 times during 2025-26 | 93 |
| Picked | 1 |

By the card's own rule (2014 against 2024) the 12 patches hold 424,404 stars, and 6 of them brightened: 1 climbed, 3 went up and down, 2 had too few visits.

| Patch centre (RA, Dec) | Stars | Brightened |
|---|---|---|
| 54.761, +52.773 | 8098 | 0 |
| 83.946, +32.503 | 7447 | 0 |
| 305.159, +33.673 | 28951 | 0 |
| 295.962, +19.511 | 35936 | 0 |
| 239.028, -50.639 | 48716 | 0 |
| 268.580, -22.001 | 78695 | 1 |
| 279.229, -7.745 | 74789 | 5 |
| 279.244, -1.698 | 40125 | 0 |
| 103.756, -5.792 | 9221 | 0 |
| 63.834, +52.020 | 9075 | 0 |
| 212.779, -62.383 | 76016 | 0 |
| 96.862, +15.064 | 7335 | 0 |

## Pick: WISEA J043044.23+355951.0

RA 67.684309, Dec +35.9975. Also SSTgbs J0430442+355951 and IRAS 04274+3553.

| When | 4.6 µm (mJy) |
|---|---|
| 2010 | 20 to 27 |
| 2014 to 2015 | 26 |
| September 2017 | 216 |
| 2019 to 2020 | 28 |
| September 2022 | 250 |
| February 2024 | 64 |
| August 2025 | 83 |
| February 2026 | 82 |
| August 2026 | 187 |

- **The flares are real.** WISE sees the first two in both its colours. SPHEREx, another telescope, sees the third. A neighbour star stayed steady to 0.01 magnitudes.
- **It is buried in ice.** SPHEREx shows deep dips from frozen water at 3.0 µm and frozen carbon dioxide at 4.27 µm.
- **It was bright once before.** Spitzer measured 123 mJy at 4.5 µm, over four times the quiet level. We couldn't find the exact date.

**What the closer look changed**

- Bursts of falling gas got **stronger**. The 2026 rise is a nearly even 2.3 to 2.8 times from 2 to 5 µm.
- Clearing dust got **weaker**. It would need 4 to 6 times at 2.2 µm, and 2.3 was seen. Light scattered around the dust could soften this test.
- A pulsating old giant got **weaker**, because of the ices and the dense cloud around it.
- A strict five-year clock got **weaker**. A wave of 1,815 days fits 2014 to 2024 well. But it forecast the 2026 flare later and fainter than SPHEREx saw it.

**Could the rhythm be luck?** Random wandering light curves look this regular about once in 700 tries. But we looked at many stars, so that is no proof. Of 167 other strongly changing young stars, 11 also had two or more flares this big, and one in Orion has a similar rhythm.

**What could be wrong:** there is no sharp spectrum. The third flare's peak has not been seen.

**Is it new?** Partly. [Park et al. 2021](https://arxiv.org/abs/2107.10751) list it as an irregular variable and plot the 2017 flare. The later flares are not in VSX, the list of outbursting young stars (OYCAT), nine papers on changing protostars, or Skydex. Couldn't check: SIMBAD.

**Skydex-worthy:** yes, as a candidate. The new part is the repeat.

**What would settle it:** a near-infrared spectrum now, while it is bright. It was about 4.6 mJy near 2.3 µm in August 2026. SPHEREx should also show whether the flare peaks sooner than 2027.5, the date a five-year rhythm would give.

## Worth following

- **WISEA J022943.58+724358.6** (IRAS 02249+7230, in L1340): a baby star that brightens by about 2 magnitudes every 1.5 to 3 years, six times from 2014 to 2024 and again in 2026. Not in VSX. It is a close pair, and one of the two seems to do the flaring. The best next one.
- **A protostar in Orion** at 84.70008 -7.01375: flares of about 1.8 magnitudes in 2018 and 2023. It came from the comparison list; papers were not checked, and we didn't look at it in SPHEREx.
- **WISE star at 269.46361 -22.34978** (card patch): climbed from 10.9 to 9.5 at 4.6 µm between 2015 and 2024. Not looked at closer.

Not done: most of the 93 spots that changed were only ranked, not looked at. Spots seen in one visit only may be flaws or asteroids.

## Tips

- When IRSA is down, the SPHEREx picture list can be built from the public AWS copy: list the file names, then read only the start of each file for its position and date. About 37,000 pointings took half a minute.
- To test for clearing dust, compare the brightening at 2 and 4.5 µm. Dust changes 2 µm about twice as much, in magnitudes.
- Before trusting a rhythm of a few years, run the same test on other young stars. In Aquila it mostly finds stars with periods of 450 to 630 days, which are probably old pulsating giants.

Working folder: erupt-hunt-17
