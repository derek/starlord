# steeptno hunt 18: Sculptor

23 Dec 2026, seed 644721286. Main patch: draw 2, RA 359.63568 Dec -38.50297 (first point, passed the cadence check). Second slow search: draw 86, Indus RA 307.65103 Dec -51.68625.

**Result:** 0 slow links in both patches.

| Patch | Short tracks | Planted worlds found | Chance links |
|---|---|---|---|
| Sculptor | 37 | 44 of 300 (45 linkable) | 0 in 5 shuffled and 50 flipped skies |
| Indus | 493 | 38 of 150 (38 linkable) | 0 in 5 shuffled and 20 flipped skies |

"Linkable" means the planted world landed in enough photos to be linked at all. No known distant object crossed either patch, so the slow linker is untested on a real one.

**Patches used for the short-lived search** (draws of this seed; don't reuse): 2, 86, 110, 275, 302, 233, 163, 351, 149, 212, 234, 238, 142, 9, 366, 136, 356, 116, 223, 379, 270, 397, 291, 336, 253, 209, 316, 398, 315, 194, 266, 217, 256, 282, 390, 245, 173, 363. Positions are in `patches_and_controls.csv`.

## By-product: 82 short-lived lights

All unconfirmed signals, no spectra. 1 to 67 were seen on two or more nights, 68 to 82 on one night (flare stars not excluded). 42, 45, 60, 62, 63 and 72 are weaker cases. Best:

| # | RA | Dec | Seen | Brightness | Notes |
|---|---|---|---|---|---|
| 1 | 35.26695 | -44.28901 | 28 Oct 2013 to 2 Jan 2014, 8 nights | g 19.86, fading to r 22.3 | no galaxy within 6" |
| 2 | 2.25981 | -53.14070 | 28 Sep to 4 Nov 2016 | g 19.88 | 3.0" from a galaxy, photo-z 0.13; absent 27 days earlier |
| 4 | 359.48018 | -42.20501 | 4 Sep to 5 Dec 2016, 6 nights | g 20.76 | on a faint galaxy, photo-z 0.08 +- 0.16 |
| 5 | 9.45089 | -34.49243 | 18 Nov to 15 Dec 2014, 5 nights | r 20.35, steady fade | on a faint galaxy, photo-z 0.19 +- 0.19 |
| 8 | 35.03204 | -40.62561 | 20 Nov to 14 Dec 2017 | r 20.88 | 3.4" from a galaxy, photo-z 0.24 |
| 10 | 357.28070 | -53.15310 | 16 Oct to 9 Nov 2017 | r 20.80 | 4.1" from a galaxy, photo-z 0.43; Gaia DR4 saw it in the same half-year only |

**Already listed, found again:**

- SN 2016eic, type Ia (RA 43.41256 Dec -17.55550).
- RA 73.63964 Dec -39.56232, 27 Nov to 25 Dec 2014, r 17.94 and g 17.80. Not on the four supernova lists, but Gaia DR3 4817066479735597568 is sorted as a supernova by Gaia's own classifier (DR3 score 0.92, DR4 1.00). Its Gaia DR3 light curve fades from G 17.3 to 20.4 between Dec 2014 and Apr 2015.
- RA 35.93388 Dec -44.02684, Dec 2017, r 22.23. Gaia DR4 4949555569300188544 is sorted as a supernova (score 0.90).

**Dropped as asteroids:** 2019 YX22, 2014 UE263 and 2014 UY273, plus one unnamed light that drifted 0.21" in two minutes (RA 33.1690 Dec -30.2406, 7 Dec 2016).

None of the 82 is in the Fink TNS copy, Rochester, the Open Supernova Catalog, Gaia Alerts, VSX or B/sn. No asteroid known to SkyBoT was within 60" of any of them. Three were also found by hunts running at the same time: 16 and 34 by hunt 17 (its 36 and 64), and 29 by hunt 20 (its 28). Light 16 is 10.6" from AT 2023shk, which came nine years later. Not checked: the live TNS, NED (503), SIMBAD (down), Gaia DR4 epoch photometry (500). 401 lower-ranked lights were not measured. Nothing sent to Skydex.

Report: https://starhunter.fun/result/132. Working folder: `steeptno-hunt-18/` (`lights.csv`, `brightness.csv`)

## Tips

- **Check Gaia's own supernova class.** `gaiadr3.vari_classifier_result` has `best_class_name='SN'` (about 3,000 sources) and `gaiadr4.vari_classifier_result` has `classifier_best_class_name='SN'` (about 2,200). Neither is part of the usual supernova lists. In the lights of earlier hunts they also match light 14-1 of hunt 14 (DR3 score only 0.31, and not in the DR4 class) AT 2018abx, the known one found again in hunt 19 (DR4 0.99), and light 2 of hunt 17 (DR3 0.76, DR4 1.00).
- **One-night lights: measure the drift.** Compare the catalogue positions in two photos minutes apart, against the stars around them. A slow asteroid moves 0.2" to 0.4" in two minutes and still looks like one steady dot.
- **SkyBoT:** use `-observer=W84`. With `-loc=W84` positions came out a few arcseconds off for a nearby asteroid (2014 UE263: 4.4" off against 0.5"), as if seen from the Earth's centre. Look at every hit within 10", not only the closest ones.
- Gaia DR3 epoch photometry still downloads while the DR4 one gives error 500.
