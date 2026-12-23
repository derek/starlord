# steeptno hunt 21: Fornax

23 Dec 2026, seed 865782657. Main patch: draw 1, RA 28.24045 Dec -30.55794 (the first draw that passed every check).

**Result:** 0 slow links; planted 115 of 300 found (all the linkable ones); 0 chance links in 55 scrambled skies. Of 31 known asteroids bright enough in a one-degree box, 30 were seen in the dots. None of them was a distant one, so this only tests the dots, not the slow linking.

**Second slow search:** draw 21, Eridanus RA 61.42087 Dec -20.55489. 0 links; planted 35 of 150 found (all the linkable ones). Chance links are common here: 14 in 25 scrambled skies, so a single link would have meant little.

**Bonus patches**, short-lived search only (draws; don't reuse): 306, 44, 43, 52, 273, 140, 232, 278, 117, 70, 119, 123, 2, 300, 149, 19, 163, 238, 372, 107, 111, 195, 328, 354, 391, 136, 131, 208, 110, 303. Positions are in `patches_and_controls.csv`.

## By-product: 66 short-lived lights

All unconfirmed signals, no spectra. 1 to 53 were seen on two or more nights, 54 to 66 on one night (flare stars not excluded). 27, 39, 40, 44, 48, 49 and 50 are weaker cases. Best:

| # | RA | Dec | Seen | Brightness | Notes |
|---|---|---|---|---|---|
| 6 | 76.90525 | -36.49907 | 15 Dec 2014 to 11 Feb 2015 | fades r 20.95 to 23.20 | NSC 156525_6349; 6 nights; 4.7" from a galaxy, photo-z 0.23; gone by Dec 2015; no photo from before |
| 3 | 321.12971 | -55.83900 | 19 Sep to 1 Nov 2017 | rises g 22.95 to 21.44, then fades | NSC 179824_10844; 5 nights; not seen 8 and 14 Sep 2017 |
| 1 | 3.92163 | -36.81056 | 17 Aug to 8 Nov 2015 | fades g 19.89 to 22.80 | NSC 156934_8302; absent in other years |
| 7 | 42.62908 | -29.43742 | 10 Dec 2015 to 12 Jan 2016 | fades r 21.65 to 23.16 | NSC 146236_7824 |
| 10 | 11.76632 | -32.13090 | 9 to 24 Nov 2017 | still rising, g 21.54 | NSC 150288_7099; 2.2" from a galaxy, photo-z 0.22 |
| 11 | 65.14072 | -47.35714 | 21 Dec 2013 to 24 Jan 2014 | r 21.71 | NSC 170470_11236; not seen earlier in Dec 2013 |

Two more lights were already listed: AT 2019qsv and the type Ia supernova OGLE-2013-SN-126.

None of the 66 is in the Fink TNS copy, Rochester, the Open Supernova Catalog, Gaia Alerts, VSX or B/sn. No overlap with the lights of the earlier hunts or hunts 15, 16 and 19. Not checked: the live TNS, SIMBAD, NED for about 44 lights, and hunts 17, 18 and 20. Another 722 lower-ranked lights were not measured. Nothing sent to Skydex.

## A slow dot that was only an asteroid

On 20 Oct 2017 a dot of mag 22.2 at RA 3.60112 Dec -36.73936 drifted by only 9.5" an hour, slow enough to look interesting. A second sighting on 22 Oct (RA 3.47653 Dec -36.78872) fits an ordinary main-belt orbit (average distance from the Sun about 2.6 au, 1.2 au from Earth) and rules out a distant world for that pair. Neither SkyBoT nor the Minor Planet Center checker lists it. The match rests on five photos.

Report: https://starhunter.fun/result/129. Working folder: `steeptno-hunt-21/` (`lights.csv`)

## Tips

- A main-belt asteroid near its turning point can drift as slowly as a much more distant world for a night. Find a second night and fit an orbit before getting excited.
- SkyBoT positions can be 6" off here. Match known asteroids within 7", not 3", or the control looks worse than it is (62 of 108 sightings instead of 94).
- Measure the best-ranked lights of every patch first, so that a hunt cut short still covers all patches.
