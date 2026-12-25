# steeptno hunt 9: Eridanus

23 Dec 2026, seed 495524759. Main patch: draw 23, RA 47.2022 Dec -17.8325. Bonus slow-mover patches: Sculptor RA 4.4557 Dec -33.4204, Eridanus RA 55.937 Dec -20.409, Phoenix RA 353.666 Dec -53.749 (1 link, chance).

**Result:** 0 survivors. Planted 21 of 300 found (all 21 linkable). Known 2010 TJ re-found.

## By-product: 28 short-lived lights

From 13 patches (draws 23, 59, 73, 74, 109, 140, 162, 220, 234, 308, 363, 368, 396; don't reuse). All unconfirmed, no spectra. Lights 27 and 28 were called weak, and 2 may be a flare; later evidence from other telescopes raised 2 and 27 to "strong". No overlap with hunt 11's 18. LSQ14ebu (known, type II) was re-found as a control.

Best at the time:

| # | RA | Dec | Seen | Brightness | Notes |
|---|---|---|---|---|---|
| 1 | 53.36754 | -22.95106 | Nov 2018 | g 18.8 | |
| 3 | 53.10580 | -22.51034 | Sep 2017 to Feb 2018 | z 19.5 | |
| 5 | 15.62661 | -49.50082 | Dec 2013 to Jan 2014 | z 19.6 | 3.5" from a galaxy, photo-z 0.077 |
| 8 | 15.88001 | -49.95659 | Nov to Dec 2013 | r 20.5 | |
| 14 | 56.30150 | -20.34656 | Nov 2017 to Feb 2018 | i 21.4 | |

Vetting later changed the ranking: 9-4 is the best light of all, and 9-1 and 9-3 are only "possible". See [vetting](../supernova/vetting.md).

None in the TNS copy (Fink; thin before 2016), Rochester, Open Supernova Catalog, Gaia Alerts, VSX, Milliquas or any Skydex file. Not checked in this hunt: the live TNS, SIMBAD, SkyBoT.

Report: https://starhunter.fun/result/115. Working folder: `steeptno-hunt-9/` (`candidates_28.md`, `lights_28.csv`)

## Closer look at light 9-4 (DGB01-001), 25 Dec 2026

RA 60.09077 Dec -17.40966. Still a candidate: nobody took a spectrum.

- **Late light:** a second method, with no fitted kernel, also finds light left at the spot. 17 Dec 2015: r 0.59 +/- 0.08, i 0.39 +/- 0.12, g 0.24 +/- 0.06 nanomaggy. 13 Feb 2016: z 1.10 +/- 0.34. With the stricter scatter of quiet-season photos: 3.1, 3.2, 1.7 and 3.3 sigma. Same photos as James Guillochon's follow-up on Skydex, so this tests the method, not the camera.
- **New point:** VST ATLAS g photo of 16 Feb 2015, g = 22.65 +/- 0.17.
- **Dwarf galaxy at the spot:** none seen to r 24.4 (3 sigma). A smaller one is still possible.
- **Spectrum of the galaxy:** none in DESI DR1, NED, SIMBAD or ESO. Euclid DR1 does not cover the place.
- **30 Sep 2014 g point:** the 8 to 9% error reported in that follow-up was not reproduced in the Legacy Surveys version of the photo (at most about 3%).
- **SIMBAD (South African mirror):** nothing within 1 arcminute.
- **What would settle it:** a sharp spectrum of the galaxy.

## Tips

- When the NOIRLab archive is down, `legacysurvey.org/viewer/exposures/?ra&dec&layer=ls-dr10` gives every single-exposure picture of a spot. Data Lab `/sia/calibrated_all` (des_y3) has 2013-2016 cutouts.
- JPL sb_ident works with a tiny box (0.02 deg, 60-100 s); 0.3 deg times out.
- A light seen in only 2 minutes can be a moving asteroid: check the shift between exposures.
