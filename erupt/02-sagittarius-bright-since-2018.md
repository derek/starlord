# erupt hunt 2: a hidden star that rose about 100-fold and stayed bright

23 Dec 2026, card eruptingstar@1, seed 271828182. [Report 160](https://starhunter.fun/result/160), with all pictures and tables.

**Result:** one unconfirmed signal. WISE J175512.92-255422.9, inside a dark cloud in Sagittarius, rose between 2018 and 2020 and was still bright in September 2026. At 2.2 µm it gained at least 4.9 magnitudes (90 times), most likely about 5.8. We found no report of the brightening.

**Practice:** Gaia18dvy, a known outburst, passed: it rose 2.74 magnitudes at 3.4 µm and stayed up.

## The count

460,289 stars in 12 patches (radius 0.9 degrees) were compared between the 2014 and 2024 NEOWISE lists. 19 brightened by the card's rule: 2 climbed, 16 went up and down, 1 had too few points.

| Patch centre (RA, Dec) | Stars | Brightened |
|---|---|---|
| 271.0859, -26.0852 | 79,476 | 5 |
| 265.9878, -30.6571 | 84,076 | 6 |
| 105.1472, -3.4010 | 9,155 | 1 |
| 282.1368, -4.6110 | 80,478 | 0 |
| 278.8249, -8.4881 | 72,959 | 6 |
| 98.7304, +11.8388 | 6,724 | 0 |
| 89.1906, +22.5843 | 7,234 | 0 |
| 56.9277, +53.4045 | 8,098 | 0 |
| 117.8720, -29.3547 | 11,623 | 0 |
| 47.6740, +57.2852 | 9,650 | 1 |
| 262.6852, -31.6705 | 81,738 | 0 |
| 52.6722, +58.9792 | 9,078 | 0 |

The other climber, at 278.44394 -8.905971, is a known variable star (GDS_J1833465-085421) with no sign of dust.

## Pick: WISE J175512.92-255422.9

RA 268.80384, Dec -25.906359. Magnitudes, where smaller is brighter:

| When | 2.2 µm | 3.4 µm | 4.6 µm | Source |
|---|---|---|---|---|
| 2010 to 2017 | 17.66 (fainter than 17.04 at 3 sigma) | | | VISTA |
| Aug to Sep 2018 | 15.95 | 12.97 | 10.90 | VISTA, NEOWISE |
| Aug 2019 | 14.64 | 12.69 | 10.76 | VISTA, NEOWISE |
| Mar 2020 | | 11.17 | 9.82 | NEOWISE |
| Sep 2020 | | 10.78 | 9.61 | NEOWISE |
| Mar 2024 | | 10.68 | 9.60 | NEOWISE |
| Aug 2025 to Sep 2026 | 11.87 (11.65 to 12.16) | 10.62 | 9.58 | SPHEREx |

- **The light is real.** VISTA and SPHEREx, neither used to find it, both show it. VISTA separates it from a steady red neighbour 1.9 arcseconds away.
- **It stayed up:** level in NEOWISE from late 2020 to 2024, and at the same brightness in SPHEREx.
- **It has company.** 49 red stars lie nearby, where 13 are expected, and a cold dense clump (AGAL003.689-00.274) is 14 arcseconds away.
- **Clearing dust alone falls a little short.** It would give 2.5 to 3.2 magnitudes at 4.6 µm, and at least 3.3 is seen. The margin is thin, so dust may have helped.
- It is not in Gaia, so its distance is unknown.

**What it might be:** a baby star swallowing gas from its disc, as FU Orionis stars do. Two stars merging, or a slow nova, is not ruled out. One near-infrared spectrum at about magnitude 12 would settle it.

**Is it new?** The spot is in general sky surveys; the brightening is not in VSX, SPICY, the published list of eruptive young stars, Skydex or any of 217 VizieR tables that cover it. SIMBAD has only the clump and SPICY 68681, a different object 6.8 arcseconds away. Couldn't check: the full tables of Lucas et al. (2024) and of arXiv 2504.21237.

**Skydex-worthy:** yes, as a candidate.

## Worth following

- **WISE J183417.43-092721.8** flared five-fold at 3.4 µm in 17 hours in late March 2024 and was faint again by 2025. It sits on a reddened star. Cause unknown.
- From 48 bonus patches with the same seed (1,937,415 stars, 90 brightened, 43 climbed), seven climbers are real in the pictures and in none of the lists we could check. SIMBAD did not answer for them, and papers on Cygnus X were not searched for the three at RA 20h.

| Star | 3.4 µm, before to after |
|---|---|
| WISE J092248.83-515532.5 | 14.3 to 10.3 in late 2018, now 11.9 |
| WISE J202134.74+372112.3 | 14.1 to 11.2 |
| WISE J203221.05+410754.5 | 12.8 to 9.6 |
| WISE J101528.87-585949.1 | 13.8 to 12.0, rose 2021 to 2023 |
| WISE J101151.10-585312.6 | 10.6 to 8.9, still climbing in 2024 |
| WISE J100545.89-573900.8 | 11.2 to 9.5 |
| WISE J203050.54+411439.3 | 14.7 to 13.0 |

Re-found: SPICY 109331 (WISE J202432.55+374949.3), a known outburst.

## Tips

- The NEOWISE picture search can return nothing for 2024 where pictures exist. Take the picture numbers (scan_id, frame_num) from the catalogue readings and build the address from them. It is also about ten times faster.
- An old Spitzer or WISE brightness can be a blend. Ours sat between the star and a neighbour, so it was only an upper limit. Check with VISTA.
- Look at neighbours before reading a SPHEREx spectrum. Ours had ice dips, and so did the stars around it: the ice is in the cloud.
- Measure empty places too. They give honest error bars for faint sources in crowded fields.

Working folder: erupt-hunt-2
