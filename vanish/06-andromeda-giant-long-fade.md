# vanish hunt 6: nothing gone, and an Andromeda giant whose fade outlasted the published one

23 Dec 2026, card vanishedstar@2, seed 775770336. [Report 153](https://starhunter.fun/result/153), with all pictures and tables.

**Result:** no star vanished. 1,276 old stars (Pan-STARRS, 2010-14, magnitude 14 to 19.5) were compared with ZTF photos from August 2025 to June 2026, and 1,127 could be checked. The recipe flagged 6: 3 are still there, 1 has faded, and 2 are lost in the glare of bright stars (couldn't check).

**Practice:** M31-2014-DS1, the known vanished star, was the only one flagged of 553, as the card expects.

## The four patches

Each is a circle of radius 0.12 degrees: the first random draws at least 0.24 degrees from the patches of hunts 1 to 5.

| Patch | Galaxy | RA, Dec | Old stars | Checked | Flagged |
|---|---|---|---|---|---|
| 1 | M31 | 10.05544, +40.77487 | 483 | 403 | 2 |
| 2 | M33 | 23.69755, +31.02412 | 213 | 199 | 0 |
| 3 | M31 | 9.78050, +41.01317 | 293 | 262 | 1 |
| 4 | M31 | 9.49043, +40.27143 | 287 | 263 | 3 |

The other 149 were too bright or crowded. Planted vanishings: the recipe would flag 1,117 of the 1,127 checked stars if they were gone.

## Bonus search, past the card's limit

We fitted Pan-STARRS and ZTF pictures the same way, down to about r 20.6, over all of M33 (about RA 22.9 to 24.0, Dec +30.1 to +31.2) and the area around the M31 patches. 23,383 stars were measured, and 22,823 of them would have been caught if gone. None is gone.

35 stars had lost more than about 38% of their light. About a dozen are nearby stars that moved sideways, one is glare, and the rest are variable stars and quasars that ZTF still sees. Among them are the known M33 Var C and hunt 3's hypergiant.

## Pick: Gaia DR3 380754490083950080 (known star, new measurement)

RA 9.336001, Dec +40.277141, on the outskirts of Andromeda. Also LAMOST J0037+4016 and LGGS J003720.65+401637.7. It is a known luminous blue variable, a heavy and unstable giant that swells up in outbursts lasting years (Huang et al. 2019, arXiv 1909.04832).

| When | Source | Brightness |
|---|---|---|
| 2010 | Palomar and Pan-STARRS, red | 15.3 |
| late 2013 | Pan-STARRS, red | 16.05 |
| Jan 2015 | Gaia, wide band | about 16.5 |
| spring 2017 | Gaia, wide band | about 16.8 |
| 2018 to 2025 | ZTF, red | 16.8 to 17.0, level |
| June 2026 | ZTF, red, our own fit | 17.0 |
| 2010, then 2018 to 2024 | WISE infrared (W1) | 14.2, then about 15.7 |

- The 2019 paper puts the minimum around January 2015 and calls the star quiet from then to late 2018. Gaia shows about 0.3 magnitudes more fading into 2017, and infrared light fell by about 0.5 magnitudes over the same time. The paper used neither.
- The star now gives about a quarter of its 2010 red light, and has been level for eight years.
- 14 comparison stars nearby mostly stayed within 0.2 magnitudes between Pan-STARRS and ZTF. Nine infrared comparison stars mostly stayed within 0.1.

**What it means:** most likely an outburst ended. A star like this shrinks and gets hotter afterwards, so more of its light moves into the ultraviolet. Gaia's colour does turn a little bluer from 2015 to 2017. Hiding behind dust alone doesn't fit, because the infrared faded too. We have no new spectrum, so today's temperature is a guess.

**Is it new?** The star isn't. We found no report of the longer fade. We asked the 254 VizieR tables that cover the spot one by one (253 gave a complete answer, 83 list the star), the papers that cite the 2019 one, the five papers in SIMBAD, VSX and Skydex. The Transient Name Server was not checked.

**Skydex-worthy?** Not yet. It is a small update to a known star doing what its type does. A new spectrum, showing how hot it is now, would settle whether it matters. Nothing has been submitted.

## Tips

- M33 is now searched to about r 20.6 with photos up to July 2026, so later runs can aim elsewhere.
- Fitting star shapes on full ZTF frames covers a whole galaxy in about a minute, once the frames are downloaded.
- Gaia's visit-by-visit brightness (VizieR I/355/epphot) fills the gap between Pan-STARRS and ZTF, 2014 to 2017.
- NEOWISE reads this star near its limit, so check it against comparison stars of similar infrared brightness.
- To see a star in a bright neighbour's glare, subtract the neighbour's brightness ring by ring. If it still isn't clear, write "couldn't check".
- Among stars that seem to have vanished in a deep search, check Gaia's motions first.

Working folder: `vanish-hunt-6/`
