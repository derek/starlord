# vanish hunt 20: none missing, and a star that went dark and stayed dark

24 Dec 2026, card vanishedstar@2, deep run, seed 576055192. [Report 199](https://starhunter.fun/result/199), with all pictures and tables.

**Result:** no vanished star was found. In four patches of Andromeda and Triangulum, 1,051 of 1,148 old stars were checked. Two flagged stars are still there and one couldn't be checked. An extra search in infrared light turned up a known star in the Large Magellanic Cloud that went dark in 2022 and 2023 and was still dark in November 2026. It is an unconfirmed signal. Something thick and dusty is probably blocking it.

**Practice:** M31-2014-DS1, the known vanished star, was the only one flagged of 553, as the card expects.

## The four patches

Each is a circle of radius 0.12 degrees. They are draws 22, 81, 91 and 158 of the seed, the first with at least 40% new sky.

| Patch | Galaxy | RA, Dec | Old stars | Checked | Flagged |
|---|---|---|---|---|---|
| 1 | Andromeda | 10.33371, +40.81978 | 373 | 349 | 2 |
| 2 | Triangulum | 23.77208, +30.64598 | 298 | 272 | 1 |
| 3 | Triangulum | 23.69818, +30.43852 | 191 | 176 | 0 |
| 4 | Triangulum | 23.27445, +30.87938 | 286 | 254 | 0 |

- Planted vanishings: the recipe would flag 1,039 of the 1,051 checked stars if they were gone.
- The two flagged stars in patch 1 sit in the glare of bright stars and are still there. The one in patch 2 (23.82147, +30.67463) is hidden by a bright star's streak.

## Extra search: stars that went dark in infrared light

- **Idea:** ordinary thin dust hides visible light but lets most infrared light through. A star that fades in both is a stronger case.
- **Method:** compare each star's NEOWISE readings from 2014 with those from 2024. Stars had to be level from 2010 to 2014.
- **Done:** 879 of 12,288 equal sky patches, with 22.7 million old stars, 21.1 million of them steady. All of both Magellanic Clouds is covered, plus the densest part of the Milky Way.
- **Kept:** 229 stars at least 1.2 magnitudes fainter at 3.4 microns. Of these, 51 are listed variables. Only the best few were looked at closely.
- **Not settled:** about 74,000 entries had almost no readings in 2024. Those checked were mostly crowded spots, so they were left alone.

## The star that went dark

Gaia DR3 4651701163610275328 = MACHO 26.8004.2889, in the Large Magellanic Cloud, about 160,000 light years away (RA 82.48958, Dec -71.71950). It is a listed carbon star, an old giant rich in carbon, and a listed small variable.

| When | Source | Light left |
|---|---|---|
| 2010 to 2021 | WISE, Gaia | all of it, with small swings |
| September 2022 | Gaia | about a third |
| December 2023 | Gaia | under 2% |
| April 2024 | NEOWISE, 3.4 and 4.6 microns | 7% and 17% |
| 2025 to November 2026 | SPHEREx, 1.6 to 2.8 microns | about 1 to 2% |
| November 2026 | SPHEREx, 3.0 to 3.8 microns | about 2% |

- **An odd leftover glow:** the light that is left peaks sharply at 3.1 microns and rises again from 4.4 to 5 microns. Another carbon star in the same galaxy shows no such peak.
- **Is the glow real?** It shows in photos from both 2025 and 2026. It sits on the star, not on the neighbour 4.5 arcsec away. Five empty spots and seven nearby stars, measured the same way, show no peak.
- **What could it be?** Carbon stars hold gases (hydrogen cyanide and acetylene) that act near 3.1 microns, and carbon monoxide acts near 4.7. If the star itself is covered, gas farther out could still be seen glowing. That is a guess, not a measurement.
- **What covers it?** A thick shell of soot that has already cooled, or a dusty disc around an unseen companion, as proposed for Gaia17bpp. New hot dust close to the star is unlikely, because it would have made the star brighter at 4.6 microns, and it got fainter.
- **Not a collapse:** at about 2,850 times the Sun's light, it is far too small a star to have fallen into a black hole.
- **New?** Gaia's alert Gaia22ekj (AT 2022zns) noted a dimming of about 1 magnitude in 2022. No report of the depth, the length or the infrared glow was found in 242 VizieR tables, VSX, Skydex, arXiv or web searches. SIMBAD was down. OGLE has probably recorded it.
- **Weak points:** no sharp spectrum. SPHEREx levels below about 0.2 mJy are uncertain, because empty spots give up to that much.

A Skydex entry is ready as a candidate.

We acknowledge ESA Gaia, DPAC and the Photometric Science Alerts Team (http://gsaweb.ast.cam.ac.uk/alerts).

## Leads

- WISE J044543.78+420425.7: level at 3.4 microns for ten years, then about six times fainter since 2023. Not in VSX. The best one to follow.
- WISE J005422.54-721709.6 in the Small Magellanic Cloud: a listed emission-line star, fading since 2020.
- WISE J053545.74-670324.5 in the Large Magellanic Cloud: a hot star, fading since 2021.
- WISE J231432.71+583158.4: dropped around 2017 to 2018 and stayed low. Not in VSX.

## Tips

- NEOWISE comes as yearly files on Amazon. Reading only year 1 and year 11 takes seconds per sky patch.
- In crowded fields a "fade" is often the reading of a fainter neighbour. Plot all the years before trusting it.
- Fit empty spots and neighbours in the same SPHEREx photos. That is what showed the 3.1 micron peak to be real.
- When VizieR in Strasbourg fails, it sends a web page, not an empty table. Check for that, and use the Harvard copy.
