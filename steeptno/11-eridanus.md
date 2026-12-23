# steeptno hunt 11: Eridanus

23 Dec 2026, seed 301743257, draw 8. Field RA 47.25466 Dec -39.25051.

**Result:** 0 slow links; planted 71 of 300 found. Bonus draw 326 (Horologium RA 46.744 Dec -56.264): 0 links, 36 of 150. Chance 0.

## By-product: 18 short-lived lights

From 11 patches (draws 8, 326, 234, 178, 233, 150, 257, 220, 373, 65, 278). All unconfirmed supernova candidates, no spectra, seen in the original photos. Most useful:

| # | RA | Dec | Seen | Brightness | Notes |
|---|---|---|---|---|---|
| 1 | 352.30094 | -60.33591 | 28 Sep to 5 Oct 2016 | g 19.08, r 19.37, blue | NSC 183961_9160; 2.7" from WISEA J232912.61-602009.1 (r 18.9, photo-z 0.07); absent 2015 and from Aug 2017 |
| 2 | 47.35980 | -56.39953 | 8 Dec 2017 to 19 Jan 2018 | r about 21.4 at best, fading | NSC 180275_9607; 36 detections on 13 nights; faint galaxy at 0.5", photo-z 0.64 (uncertain) |
| 4 | 347.01707 | -60.79849 | Sep to Nov 2014 | fades r 21.4 to 23.4 | no clear galaxy |

Vetting later graded light 1 only "possible" (too few nights) and light 5 unlikely (a cosmic-ray speck). See [vetting](../supernova/vetting.md).

No match in Gaia Alerts, VSX, B/sn, SkyBoT, Fink's TNS copy (2010 to 20 Dec 2026), Rochester, Open Supernova Catalog (nearest entry to any light 136") or any Skydex file (commit dbc9eac1). Couldn't check: SIMBAD, the live TNS. Lights from before 2016 (4, 14, 15) are weakly covered by the lists. Nothing sent to Skydex.

Report: https://starhunter.fun/result/114. Working folder: `steeptno-hunt-11/` (`candidates_18.csv`, `patches_searched.csv`, `other_lights_not_kept.csv`)

## Tips

- When the NOIRLab archive is down, `https://datalab.noirlab.edu/svc/cutout?col=nsa&siaRef=<archive file>&extn=<hdu>&POS=ra,dec&SIZE=0.07,0.07` returns a CCD in about 9 s. A quarter of the files (Dec 2013/Jan 2014, some of 2017 and July 2019) gave error 500. Photo lists can be built from the NSC exposure table.
- Drop photos with fewer than 8 calibration stars: their zero points spoil the comparison.
- Steady sources beside gaps in coverage look like short-lived lights: check the original photos.
