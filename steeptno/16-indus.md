# steeptno hunt 16: Indus

23 Dec 2026, seed 528912430. Main patch: draw 47, RA 318.16568 Dec -49.79890. Draws 1, 3, 16 and 19 failed the cadence check.

**Result:** 0 slow links from 12,695 dots and 127 short tracks. Planted 40 of 300 found (all the linkable ones). Chance: 0 links in 5 shuffled and 50 flipped skies.

**Second slow search:** draw 388 (Reticulum, RA 66.57472 Dec -62.44723), 0 links from 970 short tracks; planted 75 of 150 found (all the linkable ones); chance 0 in 5 shuffled skies, 2 in 20 flipped skies.

**Known-object control:** no slow known object crossed either patch, so that part is untested. On nights with three or more exposures, 40 of 48 known asteroids were matched.

**Bonus patches**, short-lived search only (draws; don't reuse): 242, 343, 257, 280, 359, 330, 380, 85, 124, 349, 116, 125, 363, 218, 353, 63, 251, 392, 238, 279, 229, 102, 95, 341, 364, 385, 377, 159, 16, 208, 220, 386, 394. Positions are in `patches_and_controls.csv`.

## By-product: 84 short-lived lights

All unconfirmed signals, no spectra. 1 to 76 were seen on two or more nights, 77 to 84 on one night (flare stars not excluded). 13 are weaker cases: 21, 37, 43, 57, 60, 65, 66, 71 and 74 are clear in one filter only, and at 65, 67, 68, 75 and 82 a faint source also shows in other years. Best:

| # | RA | Dec | Seen | Brightness | Notes |
|---|---|---|---|---|---|
| 5 | 27.70145 | -26.39520 | 13 Sep to 8 Nov 2015 | fades r 20.7 to 22.8 on 9 nights | NSC 142119_6082; 3.1" from a galaxy, photo-z 0.26; absent on 17 Aug 2015 and in later years |
| 2 | 24.36612 | -26.40320 | 22 Oct to 3 Dec 2015 | rises to g 20.6, then fades to 21.8 | NSC 142114_6454; absent on 18 Oct 2015; also seen by Gaia (DR3 and DR4) |
| 1 | 40.91482 | -36.50578 | 30 Dec 2014 to 16 Feb 2015 | g 19.1 to 21.1 | NSC 156474_8244; 7" from a galaxy, photo-z 0.09; also seen by Gaia DR4 |
| 3 | 17.20903 | -37.29369 | 6 Oct to 19 Dec 2016 | i 20.7 to 22.4 | NSC 157464_7938; 3.6" from a galaxy, photo-z 0.16 |
| 7 | 337.80914 | -46.76268 | 20 Aug to 26 Sep 2014 | r 20.8 to 22.3 on 8 nights | NSC 169899_6603; 2.6" from a galaxy, photo-z 0.27 |
| 10 | 36.64833 | -25.32836 | 11 Sep to 28 Oct 2016 | i 20.3 to 21.8 | NSC 140084_8140; 3.8" from a galaxy, photo-z 0.15; also seen by Gaia DR4 |

None of the 84 is in the Fink TNS copy, Rochester, Open Supernova Catalog, Gaia Alerts, VSX or B/sn. No overlap with the 226 lights of hunts 3 to 14, hunt 15, or boom hunts 1 to 3. Not checked: the live TNS, SIMBAD, and NED for most.

**Re-finds:** two more lights are known supernovae, SN 2018giq (RA 38.62553 Dec -35.40738) and CSS151120:044526-190158 (RA 71.35729 Dec -19.03259). The Fink TNS copy missed the second one; Rochester and the Open Supernova Catalog had it.

**Dropped movers:** asteroid 604818 (2015 TN387), and a nearby cool star, CatWISE J044853.70-193543.6 (1.2" a year, W1-W2 2.1), which made two "lights" by moving. Nothing sent to Skydex.

Report: https://starhunter.fun/result/125. Working folder: `steeptno-hunt-16/` (`lights.csv`, `brightness.csv`)

## Tips

- Check every light against CatWISE2020 proper motions (VizieR II/365). A cool star that drifts and shows only in the z filter looks like a brief light.
- A light seen on one night in two photos minutes apart can be an asteroid. Run SkyBoT on it and look for drift between the photos.
- The photo-fitting step runs much faster if the fixed background grid is worked out once per photo. The fluxes stay identical.
- Rank the lights of all patches together and measure the best ones first. About a third of the 264 measured this way were kept.
