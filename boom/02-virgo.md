# boom hunt 2: Virgo

23 Dec 2026 (UTC), card supernova@1, seed 496474597. Patch RA 202.43249 Dec -8.99523 (first draw passed). Photos on 54 nights in 7 seasons, 2012 to 2018. Galactic latitude 52.7°, ecliptic latitude 0.4°.

**Result:** one unconfirmed signal, a possibly unreported supernova candidate with no visible host galaxy. No spectrum exists and none can be taken now, so it stays a candidate.

## The search

- Practice test passed: NSC 157551_9151 ranked 2nd, the cosmic-ray pair 157552_12483 was rejected.
- Cuts: 11,077 short-lived objects, then 10,094, 1,813, 1,753, 1,579, 1,197 and finally 91 lights.
- Planted fakes: 25% found overall (42% at peak magnitude 19, 31% at 20, 20% at 21, 8% at 22).
- Of the 91 lights: 69 are known asteroids (SkyBoT, within 5"), 14 are steady sources or pieces of galaxies, 7 were seen on one night only with no listed asteroid within 5" (probably unlisted asteroids or noise), and 1 survives.
- One of the one-night lights, 113695_18307 (27 Mar 2017), lies 2.7" from AT 2025ahcx, which was reported in December 2025. The dates are eight years apart, so it is not the same event, and a steady Pan-STARRS source sits there.

## The survivor: NSC DR2 114719_8430

RA 202.376906, Dec -9.494367. Verdict: **Unconfirmed signal**.

The catalogue has it on three nights (g 22.4 on 9 Mar 2018, i 22.2 to 22.5 on 10 and 11 Mar 2018). Measuring the spot in 41 original DECam photos shows more:

| Night (2018) | i | g |
|---|---|---|
| 25 Jan | not seen (> 23.2) | not seen (> 23.9) |
| 7 Mar | 22.21 ± 0.15 | |
| 8 Mar | 22.36 ± 0.22 | 22.73 ± 0.25 |
| 9 Mar | 22.58 ± 0.21 | 22.49 ± 0.16 |
| 10 Mar | 22.26 ± 0.11 | 23.03 ± 0.21 |
| 11 Mar | 22.25 ± 0.14 | 22.87 ± 0.24 |
| 7 Apr | 23.12 ± 0.25 | not seen (> 23.7) |
| 25 Apr | 23.30 ± 0.31 | |
| 14 Apr to 8 May | | not seen (> 23.4 to 23.7) |

- It is as sharp as the stars in the same photos (1.12" against 1.06" in g, 0.91" against 0.94" in i) and stayed put within about 0.3" over five nights, so it is not an asteroid. No known asteroid lies within 120".
- Control: 24 empty spots measured the same way gave 528 nightly values, none above 3 sigma.
- Nothing at the spot in Pan-STARRS, Gaia DR3, DES DR2, GALEX, CatWISE, VSX, Milliquas or ZTF. The deep Legacy Survey picture shows at most a very faint smudge, which may be the light itself.
- Known lists: not in the TNS copy at Fink, the Rochester list, the Open Supernova Catalog or Gaia Alerts (nearest entry 304" away). SIMBAD and the live TNS site could not be checked from here. [TNS search link](https://www.wis-tns.org/search?ra=202.376906&decl=-9.494367&radius=10&coords_unit=arcsec).
- What else it could be: a dwarf nova or flaring star in our galaxy (no host fits, but seven weeks is long for one), or a flare in the core of a very faint distant galaxy.
- Weak points: no photos of the spot from before 2018 were measured (the catalogue has no object there in 2013, 2016 or 2017), and the rise was not caught.

Not submitted to Skydex or anywhere else besides the hunt report.

Report: https://starhunter.fun/result/122. Working folder: `boom-hunt-2/`

## Tips

- This patch sits on the ecliptic, and three quarters of the lights that passed were asteroids caught twice a minute or so apart. An ecliptic-latitude cut, or asking for two sightings at least an hour apart, would save most of the vetting.
- SkyBoT fails on a 1.5° cone on the ecliptic (too many bodies). A 120" cone per light, at that light's first sighting, works.
- When Data Lab answers "too many clients already", keep retrying for 10 to 15 minutes, and alternate the query service (`/query/query?sql=...&ofmt=csv`) with TAP sync. The query service got through first.
- Measure every survivor in every original photo. This light was in the catalogue on 3 nights but measurable on 7, and the fade in April is only visible that way.
- Data Lab cutouts of files with `ls9` in the name return error 500. Use the other processed copies.
