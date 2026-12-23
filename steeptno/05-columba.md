# steeptno hunt 5: Columba

22 Dec 2026, seed 803343714, first draw. Field RA 78.7955 Dec -37.5231.

**Result:** 0 slow links in the 0.5- and 1-degree boxes. Planted 47 of 300 found (all 47 linkable). Chance: 0 in 50 scrambled skies. Bonus patches with 0 links: Fornax RA 40.4130 Dec -35.8303, Pictor RA 75.1518 Dec -44.5274.

## By-products: two lights

1. **Supernova candidate, unconfirmed.** RA 78.41506 Dec -37.49248 (NSC DR2 157551_9151). z 21.31 (8 Dec 2017), i 21.09 (11 Dec 2017), r 21.65 and g 22.48 (11 Feb 2018; the r corrects a first 21.84). Absent in 24 photos of 2014-2016 (r > 23.8) and 6 of Dec 2018 (r > 24.0). It is 4.7" from a galaxy of photo-z 0.47. If it belongs there it is superluminous (about -21), so the galaxy may be a chance neighbour. Template fits decide nothing. No spectrum.
2. **Weaker.** RA 78.57856 Dec -37.53705 in the edge-on spiral PGC 621642 (photo-z 0.046), z 21.2, i 22.1, r 23.4, with galaxy light hard to subtract. Later graded **unlikely**: it was already shining in 2015-2016. See [vetting](../supernova/vetting.md).

**Checks on the first:** not in Gaia Alerts, VSX, any Skydex file (22 Dec 2026) or a web search. Transient Name Server searched by hand on 22 Dec 2026 (10"), no results. NED lists only the galaxy WISEA J051340.01-372931.2. SIMBAD down. The second was not searched on the live TNS.

Skydex draft: des-j051340-372933-supernova-candidate; see [skydex](../skydex/README.md).

Report: https://starhunter.fun/result/111. Working folder: `steeptno-hunt-5/`

## Tips

- Short-lived dots: object table with ndet >= 2 and deltamjd < 120, then require deeper photos at other dates that miss it (1,030 checked, 3 worth a look).
- Dots with catalogue fwhm < 0.6 are cosmic rays.
- After about 28 Dec 2016 DECam files hold CCD S30 again, so the chip HDU is +1.
- The NSC object table has no `ellipticity`.
- JPL sb_ident two-pass works when SkyBoT fails, but took over 20 minutes for the nights: do few nights and save each.
