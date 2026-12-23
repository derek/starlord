# steeptno hunt 15: Caelum

23 Dec 2026, seed 925083469. Main patch: draw 10, RA 66.04404 Dec -44.15050.

**Result:** 0 slow links from 10,462 dots and 123 short tracks. Planted 104 of 300 found (all the linkable ones). Chance: 0 links in 5 shuffled skies, 2 in 40 flipped skies.

**Second slow search:** draw 13 (Cetus, RA 40.88792 Dec -20.16917), 0 links; planted 54 of 150 found (55 linkable); 0 chance links in 25 scrambled skies.

**Known-object control:** no known object bright enough lay in the main patch, so this ran on draws 13, 14 and 22. Of 15 known asteroids that were fast, brighter than V 23 and had three or more photos, 11 were matched.

**Bonus patches**, short-lived search only (draws; don't reuse): 146, 230, 14, 379, 22, 118, 96, 140, 279, 302, 276, 51, 104, 117, 212, 55, 246, 219. Positions are in `patches_and_controls.csv`.

## By-product: 48 short-lived lights

All unconfirmed signals or weak candidates, no spectra. 1 to 39 were seen on two or more nights, 40 to 48 on one night (flare stars not excluded). 31 and 39 are weak. Best:

| # | RA | Dec | Seen | Brightness | Notes |
|---|---|---|---|---|---|
| 1 | 51.32720 | -14.93215 | 19 Oct to 7 Nov 2018 | rises r 21.1 to 20.0 | NSC 123209_7554; 3.5" from a galaxy, photo-z 0.10; no later photos |
| 2 | 15.70986 | -56.19012 | 30 Aug to 9 Oct 2016 | g 20.3 to 20.5 | NSC 179879_9816; 3.4" from a galaxy, photo-z 0.15; absent in other years; Gaia DR4 saw it in the same half-year |
| 4 | 314.43459 | -53.53466 | 11 Sep to 18 Oct 2015 | r 20.7, later z 21.9 | NSC 177546_11235; on a faint catalogued source; Gaia DR4 saw it in the same half-year |
| 5 | 340.67545 | -56.14611 | 12 Oct to 1 Nov 2017 | r 21.5 | NSC 180208_9793; before and after photos empty |
| 8 | 23.23397 | -28.50430 | 4 Sep to 7 Nov 2015 | i 21.0 to 22.3 | NSC 144673_6870; seen on 6 nights; Gaia DR4 saw it in the same half-year |
| 17 | 43.20673 | -27.11229 | 30 Dec 2014 to 16 Feb 2015 | r 22.1 to 23.1 | NSC 143165_3547; seen on 9 nights |

None of the 48 is in the Fink TNS copy, Rochester, Open Supernova Catalog, Gaia Alerts, VSX or B/sn. No overlap with the 226 lights of hunts 3 to 14 or those of boom hunts 1 to 3. Not checked: the live TNS (403), SIMBAD, and NED for most.

**Re-finds:** two more lights were already listed, AT 2016iib = PS16feg (RA 51.86096 Dec -14.79752) and AT 2016jhc = SMT17bt (RA 40.83531 Dec -20.10737). Two others were known movers and were dropped: 2014 XZ47, a scattered world beyond Neptune at 35 au (RA 40.72108 Dec -19.71146, 16 Nov 2018), and asteroid 727219 (2010 FP8). 13 more lights could not be measured because no calibrated photo from their nights was available. Nothing sent to Skydex.

Report: https://starhunter.fun/result/124. Working folder: `steeptno-hunt-15/` (`lights.csv`, `gaia_dr4_sightings.csv`)

## Tips

- When the Data Lab query service says "too many clients already", use its TAP address (`datalab.noirlab.edu/tap/sync`). It has its own connections and kept answering.
- A slow world can look like a short-lived light. Run SkyBoT on each light and compare the offset with the predicted path.
- Gaia DR4 `all_source_astrometry` has `which_matched_semesters`, a bit mask of the half-years in which Gaia saw a source. Counting from 25 Jul 2014 fits both listed supernova candidates (this start date is inferred). It works when the visit-by-visit photometry service returns errors.
