# steeptno hunt 20: Caelum

23 Dec 2026, seed 202817626. Main patch: draw 10, RA 65.8748 Dec -45.1824, the first point tried. It passed the cadence check.

**Result:** 0 slow links from 9,895 dots and 114 short tracks (half-degree box). Planted 62 of 300 found (all the linkable ones). Chance: 0 links in 5 shuffled and 50 mirrored skies.

**More slow searches, half-degree boxes:** draws 135 (Dorado), 60 (Indus), 323 (Phoenix) and 275 (Eridanus). One link, in draw 135, where chance gave 11 in 20 mirrored skies. Planted 134 of 600 found.

**One-degree boxes on all 35 patches:** 8 patches gave links, all ruled out on the photos. Planted 160 of 1,320 found.

| Draw | Links | Why ruled out |
|---|---|---|
| 88 (Phoenix) | 410 | all at one galaxy group near RA 17.06 Dec -47.10, with thousands of false dots on three nights |
| 153 (Dorado) | 38 | chance gives 48 per sky; none seen in every photo that covers it |
| 135 (Dorado) | 8 | chance gives 8 per sky; none seen in every photo that covers it |
| 24 (Eridanus) | 1 | its dots are three faint still galaxies |
| 275 (Eridanus) | 1 | starts on an extended blob; missing in other photos of the same nights |
| 223 (Fornax) | 1 | missing in two deep 300-second photos |
| 82 (Sculptor) | 1 | seen in 2 of 8 photos that cover it |
| 28 (Eridanus) | 1 | seen in 2 of 26 photos that cover it |

**Known-object control:** in the main patch, asteroid 2004 FZ1 was found in 3 of 3 sightings. Over the first five patches, 41 of 63 sightings were found on nights with three or more exposures. No known object moved slower than 5" an hour, so truly slow objects are untested. Comet C/2019 T4 crossed draw 275 in September 2014, five years before it was found, but it does not show in 11 photos or in a stack of 7.

**Bonus patches** (draws of this seed; don't reuse): 135, 60, 323, 275, 153, 185, 14, 353, 287, 82, 77, 95, 129, 233, 28, 398, 111, 27, 375, 190, 351, 222, 107, 88, 138, 238, 372, 223, 199, 24, 64, 56, 246, 376. Positions are in `patches_searched.csv`.

## By-product: 102 short-lived lights

All unconfirmed signals, no spectra. 1 to 81 were seen on two or more nights, 82 to 102 on one night (flare stars not excluded). Weaker cases: 40, 59 and 69. A faint catalogued source sits at the same place for 39 of them (marked in `lights.csv`): it can be the home galaxy, the light itself in added-up photos, or a flickering galaxy core. Best:

| # | RA | Dec | Seen | Brightness | Notes |
|---|---|---|---|---|---|
| 18 | 74.24893 | -60.36804 | 19 Jan to 20 Feb 2018 | r 21.9 to 23.6 on 5 nights | NSC 183390_22563; 4.9" from an elongated galaxy, photo-z 0.19; absent on 28 Nov 2017 and 3 Dec 2018 |
| 2 | 18.88178 | -44.07166 | 3 Oct 2013 to 14 Jan 2014 | r 20.2 to 21.4 on 10 nights | NSC 166621_2705; 2.9" from a big galaxy, photo-z 0.13 |
| 7 | 28.94696 | -23.46090 | 17 Aug to 15 Nov 2015 | r 21.1 to 22.8 on 12 nights | NSC 137513_8094; faint source at the same place; also seen by Gaia DR4 |
| 12 | 66.06375 | -45.17919 | 7 to 29 Dec 2013 | r 21.5 to 22.7 on 4 nights | NSC 168135_9471; in the main patch, 5.0" from a galaxy, photo-z 0.20 |
| 10 | 31.82960 | -58.08840 | 16 Nov to 3 Dec 2018 | i 21.1 on 5 nights | NSC 181674_9267; 5.7" from a galaxy, photo-z 0.11; absent on 21 Sep 2018 |
| 5 | 50.46010 | -44.14932 | 6 to 18 Dec 2016 | i 21.1 to 20.8, 2 nights | NSC 166664_10730; 2.7" from a galaxy, photo-z 0.19; absent on 7 Nov 2016 |
| 1 | 17.00096 | -46.47797 | 30 Aug to 27 Nov 2016 | r 19.2 to 21.9 on 3 nights | NSC 169485_8647; faint source at the same place, so a flaring galaxy core is possible; in Gaia DR3 and DR4 |

None of the 102 is in the Fink TNS copy, Rochester, Open Supernova Catalog, Gaia Alerts, VSX or B/sn. No overlap with the 226 lights of hunts 3 to 14, or with hunts 15, 16 and 21. Light 25 was also found by boom hunt 3 and light 41 by hunt 19. Light 28 was also found by hunt 18 (its 29). No overlap with hunt 17. Not checked: the live TNS, SIMBAD, and NED for most.

**Re-finds:** three more lights are already listed: AT 2016iwn, AT 2017hit (Gaia17cpf) and OGLE15rc (type Ia).

**Dropped movers:** asteroids 2002 AT11, 2015 LP43 and 2006 BD127, and one unnamed mover (171258_10006, 0.6" in four minutes). Nothing sent to Skydex.

Report: https://starhunter.fun/result/130. Working folder: `steeptno-hunt-20/` (`lights.csv`, `brightness.csv`, `slow_world_controls.csv`)

## Tips

- For every slow link, check whether its dots belong to objects also seen at the same place on another date. Faint still galaxies with noisy positions can pass as slow movers.
- Then check the link on every other photo that covers its path. A real object must show in all the deep ones.
- One-degree boxes are cheap to add, but busy patches give many chance links. Compare each patch with its own mirrored skies.
- Hundreds of links at one spot mean a bad photo or a bright galaxy, not many worlds.
