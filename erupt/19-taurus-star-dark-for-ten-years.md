# erupt hunt 19: a young star that hid for ten years

1 Jan 2027, card eruptingstar@2, seed 239322529. [Report 266](https://starhunter.fun/result/266), with all pictures and tables.

**Result:** one unconfirmed signal, and not an eruption. 2MASS J05464884+2504120, a young star in Taurus, was easy to see in 1992, 1997 and December 2001. Hubble found it about 40 times fainter in November 2005. It was dark in every picture we found up to 2014, and back to its old brightness by 2017 to 2018. Thick dust in front of it fits best. We found no report of the dark decade.

**What was different:** the card compares 2014 with 2024 in infrared light. This search compared the average brightness of every star in Gaia's third release (up to 2017) with its fourth (up to 2020), over the whole sky, and then read the light curves of the smooth risers.

**Practice:** the search picked up Gaia18dvy, Gaia17bpi, Gaia18cjb and Gaia19ajj without help, all known outbursts.

## The count

| Whole-sky search | |
|---|---|
| Stars flagged as brighter | 247,123 |
| Smooth, strong risers | 839 |
| Light curves read | 799 |
| Clear risers (over 0.9 magnitudes, no overlap between early and late) | 154 |
| Checked against the lists | 36 |
| Picked | 1 |

The other 40 had too few readings early or late. One slice of the sky (of 192) did not answer for sources that appear only in the later years, so "nothing there" can't be said for it.

By the card's own rule, the 12 patches hold 466,630 stars, and 36 of them brightened. All 36 were already in earlier hunts' tables. Four of their histories timed out and three had too few visits.

Patch centres (RA, Dec): 255.156 -40.554, 315.053 +46.164, 113.437 -17.820, 303.020 +36.102, 218.192 -60.301, 155.880 -58.527, 9.449 +64.018, 154.588 -55.388, 137.935 -47.924, 116.048 -27.378, 133.019 -42.443, 265.397 -32.658.

## Pick: 2MASS J05464884+2504120

RA 86.703506, Dec +25.070009. Also Gaia DR3 (and DR4) 3428627965257977856. It lies 44 arcsec from the nebula IRAS 05437+2502, known from a Hubble picture. We could not show that the two belong together.

| When | Brightness |
|---|---|
| 1951 | R 18.8, uncertain by 0.25 |
| 1992 | R 17.9 |
| December 1997 (2MASS) | K 12.98 |
| 21 December 2001 (UKIRT) | K 12.46 |
| 1 November 2005 (Hubble) | F814W 21.10, F606W 22.98 |
| 2009 to 2014 (Pan-STARRS) | r 22.1, i 21.3, z 20.7 to 20.9 |
| October 2014 (Gaia) | G 21.39 |
| late 2015 | G 20.85 |
| late 2017 and later | G 18.2, r 18.3, i 17.2 |
| September 2026 (SPHEREx) | K 12.7 |

- **It is the same star.** Hubble shows one point of light within 0.06 arcsec of its place.
- **It is probably young.** Gaia classes it as a young star, and it has the extra infrared light of a dusty disc.
- **The neighbours are steady.** Twenty stars near it changed by 0.01 magnitudes (median) in the same WISE years.
- **It is far and modest.** The distance is about 5,800 light-years (rough), and the light we see adds up to about 2.7 Suns.

**What the closer look changed**

- It first looked like an eruption of 3 magnitudes. Old pictures ended that idea: the star was just as bright before it went dark. An outburst that stopped and started again can't be ruled out without a spectrum.
- Thin dust alone got **ruled out**. It should dim blue light much more than red, but r, i, z and y all lost about 4 magnitudes.
- Thick dust with about 2.6% of the light scattered round its edge got **stronger**. It fits all six colours (chi-square 3.3, against 98 for thin dust).
- Slowed infall of gas got **weaker**. The star did not turn redder in visible light as it faded.

**What could be wrong:** there is no spectrum. The fade itself was not caught, only that it happened between December 2001 and November 2005. Pictures of 2005, 2011 and 2012 in the NOIRLab archive could help, but the archive kept dropping the connection.

**Is it new?** VSX lists it only as a slow variable, from Gaia. We found nothing at its place in SIMBAD, no Gaia alert, and no match in OYCAT, SPICY, six other lists of young stars, or Skydex. NED lists only the WISE source. The WISE Transients Project was not checked. The closest relative we know is V1184 Tau, dark from about 2003 to 2015 (arXiv 1510.00416).

**Skydex-worthy:** yes, as a candidate.

**What would settle it:** a spectrum now, and a watch for the next fade.

## Worth following

None of these got a closer look.

- **Gaia DR4 4091523186338923264** (278.6012 -21.8656): rose from 19.3 to 16.5 and stayed there. In none of the lists. The best next one.
- **Gaia DR4 3425130972820253184** (93.5974 +22.8170): 20.9 to 18.3, listed only as slowly variable.
- **Gaia DR4 5971738505643675776** (253.1700 -36.3540): 20.4 to 18.0, listed only as slowly variable.
- **IRAS 09486-5122** (147.6190 -51.6100): 19.9 to 17.9, classed as a young star.
- **Gaia DR4 4868782971222165632** (63.8630 -37.0220): 21.5 to 18.5, far from the Milky Way. Lists not checked.
- **IRAS 05335+3144** (84.1952 +31.7670): 17.2 to 15.5 while its infrared light stayed flat, so dust may have cleared there too.

## Tips

- A star coming out from behind dust looks just like an eruption in recent data. Look at the old plates, 2MASS and Hubble before choosing.
- Gaia's fourth release has a ready-made table that links it to the third, with the change in brightness. It makes a fast whole-sky search for slow risers and faders.
- Raw UKIRT pictures are public at CADC and can be measured against 2MASS stars in the same frames.
- To test for dust, compare the light lost at several colours. Equal losses in visible light mean thick dust with some light leaking round it.

Working folder: erupt-hunt-19
