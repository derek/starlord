# eclipse hunt 1: two Sun-like stars that take turns hiding each other

1 Jan 2027 (UTC), card eclipsers@32, seed 348193391 (a patch in Aquila), then the whole sky. [Report 244](https://starhunter.fun/result/244), with all pictures and tables.

**Result:** the patch held nothing unlisted. A wider search turned up TIC 170081245, a bright pair of Sun-like stars 450 light-years away that eclipse every 13.14 days. We could weigh and measure both. Gaia's own eclipse table gives the orbit as 631 days, which is wrong. Unconfirmed, and it may already be in a database we could not open.

**In plain words:** when two stars circle each other edge-on to us, each one hides the other once per orbit and the light drops. How deep and how long the drops are gives the stars' sizes. How fast the stars swing back and forth gives their weights.

## The patch

Three pairs in the 2-degree patch were bright enough (brighter than 13). All three are already in VSX, the main list of variable stars, which has taken in Gaia's 2022 eclipse list.

| Gaia DR3 | Magnitude | Period (days) | In VSX | TESS agrees |
|---|---|---|---|---|
| 4231207888016533248 | 11.45 | 0.7197 | yes | yes |
| 4231367665096887552 | 12.13 | 0.4228 | yes | not run |
| 4232297748854405632 | 12.98 | 0.8380 | yes | not run |

## The wider search

- Gaia's December 2026 release lists 7,153 eclipsing pairs brighter than 11. 725 of them had no VSX entry.
- We used TESS light for 710 of those, and Gaia's speed measurements of both stars for 85.
- In 31 pairs the TESS dips fell on the line-ups that Gaia's speed orbits forecast.
- 22 of the 31 are in a 2024 list of hot eclipsing stars (IJspeert et al.). Nine are not. Four of those nine were noticed elsewhere: three are in tables on Skydex, and SuperWASP volunteers listed one as variable. Five are left.

## Gaia's eclipse table often has the wrong orbit

For 20 of the 31 pairs, the period in Gaia's eclipse table differs from the one that TESS and Gaia's speed orbit agree on. Four of the 20 are simple multiples. The others are unrelated numbers, probably because Gaia looks too rarely to catch short dips. A Skydex entry on 172 such conflicts found the same kind of error. So for pairs wider than about 7 days, try the speed orbit's period too.

## The five

| TIC | Gaia DR4 | Period (days) | Gaia's eclipse table | Weights (Suns) | Widths added together (Suns) |
|---|---|---|---|---|---|
| 170081245 | 3037915310035746432 | 13.14011 | 630.8 | 0.940 ± 0.012, 0.881 ± 0.012 | 1.76 ± 0.03 |
| 148094503 | 5569544956154883328 | 13.21565 | 9.68 | 1.22 ± 0.03, 0.98 ± 0.03 | 2.20 ± 0.04 |
| 397106960 | 5945178019874693376 | 7.64632 | 4.39 | 1.36 ± 0.02, 1.31 ± 0.02 | 2.94 ± 0.05 |
| 173507235 | 5560514632798222720 | 4.65154 | 3.17 | 1.46 ± 0.07, 1.22 ± 0.06 | 2.6 ± 0.2 |
| 148478890 | 5576469852185715200 | 7.24133 | 28.97 | 1.49 ± 0.06, 1.46 ± 0.07 | 4.2 ± 0.3 |

TIC 173507235 is listed as a member of the young star cluster Collinder 135, which makes it worth a second look: weights and sizes of stars with a known young age are scarce.

## Trying to break TIC 170081245

**Held up**

- 16 eclipses in four TESS sectors, 2019 to 2025, 52% and 41% deep, all within about 40 minutes of Gaia's forecast.
- A second, separate treatment of the TESS pictures gives the same widths added together, to 0.3%.
- The widths fit the star's infrared brightness and distance to about 4%.

**Weaker, or still open**

- How the total width splits between the two stars is less sure: about 0.88 each, give or take 0.04.
- The weights rest on Gaia's speeds alone. We made Gaia's speed errors 2.3 times larger, as a December 2026 paper (arXiv 2612.47379) recommends.

**Is it new?** Not in VSX, SIMBAD, Kostov et al. 2025, IJspeert et al. 2021 and 2024, the TESS eclipsing binary list, ASAS-SN, ATLAS, the EMONT list or Skydex. Couldn't check: the Villanova database of Gaia eclipsing pairs, which is locked while its paper is under review and may well hold it, and two Zenodo tables (24867256 and 24923266).

**Skydex-worthy:** not yet. Everything passed except "is it new?".

## Next

- Look the five up once the Villanova database opens.
- The next deep eclipses of TIC 170081245 are on 11 January 2027 at 22:40 UTC and 25 January at 02:02 UTC. It is magnitude 10.4, at right ascension 121.11, declination -10.69, so a small telescope can see it lose half its light.

Data: ESA Gaia (DPAC) and NASA's TESS mission, through MAST.
