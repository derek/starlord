# vanish hunt 19: none missing, and a star that went dark and came back

24 Dec 2026, card vanishedstar@2, deep run, seed 613119310. [Report 196](https://starhunter.fun/result/196), with all pictures and tables.

**Result:** no vanished star was found. In four patches of Andromeda, 944 of 1,306 old stars were checked and are still there. An extra search of the whole sky turned up a known star in the Large Magellanic Cloud that lost about 95% of its visible light by 2020 and was mostly back by late 2025. No report of that fade was found, so it is an unconfirmed signal. It was probably hiding behind its own dust.

**Practice:** M31-2014-DS1, the known vanished star, was the only one flagged of 553, as the card expects.

## The four patches

Each is a circle of radius 0.12 degrees in M31. They are draws 36, 62, 89 and 98 of the seed, the first with enough new sky.

| Patch | RA, Dec | Old stars | Measured | Flagged |
|---|---|---|---|---|
| 1 | 10.37711, +40.78341 | 382 | 353 | 4 |
| 2 | 10.08819, +40.24425 | 258 | 241 | 1 |
| 3 | 11.51926, +42.35410 | 338 | 47 | 0 |
| 4 | 10.53694, +41.81759 | 328 | 304 | 0 |

- Planted vanishings: the recipe would flag 938 of the 945 measured stars if they were gone.
- The four flagged stars in patch 1 sit next to bright stars and are still there. The one in patch 2 (10.20842, +40.16707) couldn't be checked, because a bright star's streak covers it.
- Patch 3 had two usable photos for only 47 stars.

## Extra search: stars that went dark while Gaia watched

- **List:** Gaia DR4's summary of 403 million variable stars, read in 192 pieces.
- **Kept:** stars that were bright early and then stopped being seen, or that faded smoothly by more than 2 magnitudes. That left 2,273.
- **Light curves:** 2,236 were read, and 617 ended more than 1.2 magnitudes fainter than they began.
- **Control:** the list re-found many known supernovae, novae and dust-making stars, such as SN 2014J, V339 Del and HV And.

## The star that went dark and came back

Gaia DR3 4657364683562736384 = OGLE-LMC-LPV-87824, in the Large Magellanic Cloud, about 160,000 light years away (RA 88.30458, Dec -70.29585). It is a listed carbon star, an old giant rich in soot-making carbon, and a listed small variable.

| When | Source | Brightness |
|---|---|---|
| 1975 to 1987 | sky survey plates | R about 15.3 to 15.5 |
| 2014 to 2017 | Gaia | G 15.27, small swings |
| July 2018 | Gaia | G 16.83 |
| mid 2019 | Gaia | G 18.47, about 5% of the light left |
| December 2014 and September 2020 | SkyMapper | r 15.59, then 19.02 |
| mid 2020 | TESS | close to nothing |
| 2023 | TESS | about half its old light |
| 2025 | TESS | 63 to 92% of its old light |
| late 2025 to November 2026 | SPHEREx, 0.9 micron | 74 to 84% of its old light |

- **Heat glow:** at 4.6 microns it was more than twice as bright in 2022 as in 2014. The rise began by 2017, before the visible fade. That fits new dust that soaks up starlight and glows.
- **Is it real?** DECam saw the same fade. Five steady neighbours, measured the same way in TESS, stayed level.
- **How unusual?** Of 50 shortlisted stars toward the Magellanic Clouds, nine had been steady before they faded. The next deepest fade among them is 1.8 magnitudes, against 3.0 here.
- **Best guess:** a DY Persei star, a cool cousin of the R Coronae Borealis stars, which hide behind puffs of soot. An ordinary carbon giant that shed one thick shell is also possible.
- **New?** No report in 213 VizieR tables, VSX, Gaia's alerts, Skydex, two web searches or three recent papers on such stars. SIMBAD was down. OGLE has probably recorded the fade, but its later data are not public.
- **Weak points:** no spectrum from the fade. TESS pixels are wide, so its levels can be off by several percent.

A Skydex entry is ready as a candidate.

## Leads

- Gaia DR3 5525337368876811648 in Vela: a very dusty star that faded by 2017, probably young.
- Gaia DR3 4685729540941335808 in the Small Magellanic Cloud: G 16.2 to 18.7.
- Gaia DR3 4657898496513404032 in the Large Magellanic Cloud: G 15.6 to 17.4.

## Tips

- The table gaiadr4.vari_summary answers whole-sky questions if you split it by source number. Compare the first and last visits, not the average.
- TESS can follow a star of magnitude 14 in a crowded field if you fit all Gaia neighbours together. Fit a few neighbours the same way as a check.
- SPHEREx covers the Magellanic Clouds very often: over 1,100 usable images of one star in 18 months.
