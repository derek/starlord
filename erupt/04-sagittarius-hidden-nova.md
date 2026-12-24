# erupt hunt 4: a light that burst out behind the dust, probably a nova

24 Dec 2026, card eruptingstar@1, seed 112358132. [Report 166](https://starhunter.fun/result/166), with all pictures and tables.

**Result:** one unconfirmed signal. WISE J174651.97-280343.6 in Sagittarius, about 1 degree from the centre of the Milky Way, was absent until August 2022, brilliant in March 2023, and over 50 times fainter by September 2026. It looks like a nova hidden by dust. We found no earlier report of it.

**Practice:** Gaia18dvy, a known outburst, passed: it rose 2.74 magnitudes at 3.4 µm and stayed up.

## The count

496,204 stars in 12 patches (radius 0.9 degrees) were compared between the 2014 and 2024 NEOWISE lists. 41 brightened by the card's rule: 7 climbed, 30 went up and down, 2 were flat, and 2 had too few visits to tell. The fourth random draw was a patch hunt 2 had covered, so it was skipped.

| Patch centre (RA, Dec) | Stars | Brightened |
|---|---|---|
| 71.3163, +44.2570 | 7,910 | 0 |
| 77.9234, +36.9432 | 8,163 | 0 |
| 201.5611, -61.4360 | 85,868 | 9 |
| 3.9585, +60.5757 | 14,159 | 0 |
| 260.0026, -40.9548 | 63,509 | 1 |
| 295.7391, +26.0642 | 52,517 | 0 |
| 97.2480, +15.4358 | 7,335 | 0 |
| 213.2884, -62.4407 | 76,016 | 0 |
| 67.9977, +47.8222 | 8,354 | 0 |
| 267.0216, -27.9696 | 84,614 | 27 |
| 112.4775, -13.6356 | 8,839 | 0 |
| 273.9085, -19.9677 | 78,920 | 4 |

## Pick: WISE J174651.97-280343.6

RA 266.716548, Dec -28.062124 (Roman's position). Brightness in millijansky:

| When | 3.4 µm | 4.6 µm | Source |
|---|---|---|---|
| Mar 2014 to Aug 2022 | not listed | not listed | NEOWISE, 18 visits |
| Mar 2023 | 427 | 990 | NEOWISE |
| Sep 2023 | 162 | 299 | NEOWISE |
| Mar 2024 | 80 | 140 | NEOWISE |
| Aug 2025 | not measured | 35 | SPHEREx, 4.1 to 5 µm |
| Mar 2026 | not measured | 20 | SPHEREx, 4.1 to 5 µm |
| Aug to Sep 2026 | not measured | 13 | SPHEREx, 4.1 to 5 µm |

- **It glows like a nova.** SPHEREx shows a bump near 4.5 µm on all three visits: 37, 24 and 15 mJy above the light on either side. Known novae [peak at the same place](https://arxiv.org/abs/2602.07129). None of the neighbours tested shows it. A second bump near 4.69 µm is clear in 2026.
- **Roman still sees it.** In October 2026 there is a sharp point of light at the spot, 0.29 mJy at 2.13 µm. It has far more light at 1.84 µm than the 134 nearby stars of the same redness, which fits strong hydrogen glow. It faded about 11% between 7 and 19 October.
- **There was no star there before.** VISTA pictures from 2010 to 2019 show nothing brighter than about magnitude 17.6 at 2.15 µm. Roman now sees magnitude 15.9.
- **Why nobody saw it in ordinary light:** the stars around it are heavily reddened by dust.

**What it might be:** a nova, an explosion on a small dead star that has pulled gas from its partner. A baby star outburst does not fit, because it faded too fast and glows in hot gas lines. An outburst from a hidden X-ray binary or symbiotic star is less likely, but not ruled out. A near-infrared spectrum would settle it, and soon, before it fades away.

**Weak point:** the field is very crowded. Empty places within 13 arcseconds pick up as much as 13 mJy, so the last SPHEREx brightness could be off by several mJy. That is why we say "over 50 times" although the numbers give 77.

**Is it new?** Not in VSX, two lists of Galactic novae, a copy of the Transient Name Server, Gaia's supernova classes or Skydex, and no report in 176 VizieR tables that cover the spot. Couldn't check: SIMBAD (not answering) and the source list of the [WISE Transients Project](https://arxiv.org/abs/2611.38160), which we could not find online yet and which may hold it as an entry without a type.

**Skydex-worthy:** yes, as a candidate.

## Worth following

- **SPICY 17452** (RA 201.2586, Dec -61.7415), a young star candidate, climbed steadily since 2014, about 2 magnitudes at 4.6 µm. Fading slowly in SPHEREx.
- **SPICY 17059** (RA 199.8789, Dec -62.9781), a young star candidate, climbing since 2019 and still bright in SPHEREx.
- **SPICY 67969** (RA 268.3157, Dec -28.6549), a young star candidate, up 1.4 magnitudes at 3.4 µm since 2019 and still up in SPHEREx.
- **Gaia DR3 4094708024875918848** jumped in 2018 and has climbed since. Probably a hot star that grew a disc of gas. Not measured in SPHEREx.

Re-found: the outbursting young stars L222_10 and L222_167, and the novae V1716 Sco and V7995 Sgr.

## Tips

- The 4.5 µm bump in SPHEREx is a quick test for a nova. Try it on anything in NEOWISE that appeared from nothing and is fading.
- Roman's public pictures of the Galactic centre (programme 1054, longitude -1.4 to 1.5, latitude within 0.5) come with ready star lists. The files download in seconds from the MAST public bucket.
- Comparing Roman's 1.84 µm filter with 1.58 and 2.13 µm picks out stars with strong hydrogen glow.
- 27 of the 41 stars that passed came from one patch near the Galactic centre, and most of those look like varying giants or blends. Check "not there in 2014" cases first.
- Measure empty places around a star as well as its neighbours. In a crowd they show how far the last faint points can be trusted.

Working folder: erupt-hunt-4
