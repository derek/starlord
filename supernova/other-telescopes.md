# Checking the lights with other telescopes

23 Dec 2026 (UTC). Eight of the 85 lights also show in other telescopes:

| Light | Seen by |
|---|---|
| 9-2 | SkyMapper, 29-30 Nov 2015, 18 days before our DECam night (best shape: type Ia) |
| 9-4 | Pan-STARRS, Oct 2014 to Jan 2015; VST, 20 Sep 2014 |
| 9-17 | Pan-STARRS |
| 9-13, 9-27, 10-11, 10-12, 10-21 | VST |

- 9-10 looked good but failed the blank-spot test, so it is not counted.
- 9-27 is not at its galaxy's centre (3.4" out). That galaxy has a real distance, z 0.1164 (2dFGRS).
- 10-23: the X-ray and radio source nearby is a separate object 7" away.
- No spectrum of any light in the ESO raw archive (control: LSQ14ebu's spectrum is there). No X-ray, radio or known quasar at any light.
- None of the 85 is on Skydex (commit 52ea543b, 23 Dec 2026 02:16 UTC, searched by position within 12", with two known entries found as controls). Open pull requests were not visible.
- The live Transient Name Server was searched by hand on 22 Dec 2026 for 9-2 and 9-4 (10" radius): no results for both.

## Method

`supernova-hunt/vetting/code/xtel.py` measures a light in any telescope's photo over the DECam off-season galaxy. Always run the blank-spot test: the method fails near bright galaxies.

## Routes that work

- Pan-STARRS DR2 detections (catalogs.mast.stsci.edu, dec > -30.5) and whole warp files (ps1images.stsci.edu; fitscut is flaky).
- SkyMapper DR4 TAP and SIAP cutouts (api.skymapper.nci.org.au).
- ESO ObsCore TAP finds VST and VISTA photos by position and date; files at `dataportal.eso.org/dataPortal/file/<ADP id>` (0.1-1.5 GB, minutes). ESO raw TAP: use ra/dec BETWEEN; slow but works.
- VizieR CfA mirror (many catalogues per query), NED TAP, CASDA TAP (RACS radio).

Not reachable or not done: live TNS, ATLAS (needs a login), HST and GALEX lookup (MAST TAP timed out).
