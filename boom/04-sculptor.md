# boom hunt 4: Sculptor

23 Dec 2026 (UTC), card supernova@2, seed 109780377. Patch RA 351.02373 Dec -30.21096 (third draw; the first two were too close to the Milky Way). 45 photos on 13 nights in 5 seasons.

**Result:** nothing in the main patch, where all 98 lights are steady. The four bonus patches gave five unconfirmed signals, all possibly unreported supernova candidates, and one weak candidate. The best one brightened and faded beside a spiral galaxy in the winter of 2014/15. No spectra of the lights were found, so they stay candidates.

## The main patch

- Practice test passed: NSC 157551_9151 ranked 2nd, the cosmic-ray pair 157552_12483 was rejected.
- Cuts: 10,121 short-lived objects, then 9,821, 306, 300, 291, 207 and finally 98 lights.
- Planted fakes: 0 of 30 found (95% range 0 to 11%), and 3 of 2,000 in a larger run. So finding nothing here says very little.
- All 98 are steady: 67 are stars in Gaia DR3, and the other 31 are in KiDS DR3 at about the same brightness.
- They passed because the photos they were "missing" from mostly have a gap between camera chips at that spot. On the sky map they line up in rows for the same reason.

## The best light: NSC DR2 150365_5523

RA 65.849163, Dec -32.004036, in bonus patch 3 (Eridanus). Verdict: **Unconfirmed signal**. Magnitudes with the galaxy's glow taken out:

| Night | g | r | i | z |
|---|---|---|---|---|
| 11 Dec 2014 | | | | 20.99 |
| 14 Dec 2014 | | | | 20.80 |
| 25 Dec 2014 | | | 20.57 | |
| 23 Jan 2015 | 23.21 | | | |
| 26 Jan 2015 | 23.51 | 21.90 | | |
| 27 Jan 2015 | | | | 21.40 |
| 28 Jan 2015 | | | 21.78 | |
| 11 Feb 2015 | | 22.42 | | |

- Seen in 9 photos on 8 nights over 62 days, brighter at first and then fading. Not seen on 15 nights from November 2015 to December 2018.
- It sits 3.9" from the centre of a spiral galaxy of r 17.1 (photometric redshift 0.094 ± 0.024). At that distance the peak would be about absolute magnitude -17.6, in the range of ordinary supernovas.
- Eight empty spots 3.2" away, measured the same way, showed nothing over 4 sigma.
- Weak points: no deep photo from before December 2014 could be measured, and the rise rests on two z-band nights.

## The other lights

| NSC DR2 | RA, Dec | Seen | Verdict | Notes |
|---|---|---|---|---|
| 151885_14066 | 54.083896, -32.886200 | 26 Nov 2017 to 10 Feb 2018 | Unconfirmed signal | r 20.34 to 22.94, g 20.62 to 23.68; empty on 16 nights in other years, before and after; 3.0" from a galaxy (photo-z 0.152) |
| 150861_8605 | 53.805946, -32.444575 | 1 Dec 2015, 16 Jan 2016 | Unconfirmed signal | z 20.91; the January night (r 22.3, i 22.2, g 23.2) is from the catalogue only, those photos could not be measured again; 3.3" from a galaxy (photo-z 0.229) |
| 151372_6567 | 54.075594, -32.792859 | 27 Nov 2013 to 12 Jan 2014 | Unconfirmed signal | i 21.44 in 7 photos on 2 nights, then z 22.24; gone from November 2014 on, no photo from before; 1.9" from a galaxy (photo-z 0.199) |
| 149840_8366 | 56.114545, -31.574881 | 15 to 20 Nov 2015 | Unconfirmed signal | still brightening, r 22.08 to 21.71 in four days; faint r 24.1 object at the spot |
| 149840_8855 | 56.186951, -31.509039 | 26 Nov 2017 | Weak candidate | clear on one night only, r 21.85; 2.9" from a galaxy |
| 149854_12252 | 65.909702, -31.617723 | 4 Feb 2018 | Ruled out | the photo shows a streak left by a stray particle |

## Bonus patches

The card allows four more. In each, the top lights were measured again in the original photos.

| Patch (draw) | Nights, seasons | Cuts | Fakes found | Result |
|---|---|---|---|---|
| 1, Phoenix (4), RA 4.913 Dec -50.918 | 65, 7 | 21,016 to 317 | 5 of 30 | nothing in the top lights (one of the five not measured) |
| 2, Fornax (5), RA 54.075 Dec -32.687 | 54, 6 | 7,318 to 67 | 4 of 30 | 3 unconfirmed signals |
| 3, Eridanus (10), RA 66.109 Dec -31.903 | 52, 6 | 815 to 35 | 1 of 30 | 1 unconfirmed signal |
| 4, Fornax (11), RA 56.239 Dec -31.200 | 53, 6 | 905 to 53 | 3 of 30 | 1 unconfirmed signal, 1 weak candidate (one of the top five not measured) |

## Is any of it known?

- No light in any patch is within 60" of an entry in the TNS copy at Fink, the Rochester list, the Open Supernova Catalog or Gaia Alerts.
- SkyBoT put no known asteroid on any of the 98 main lights or the top 16 of each bonus patch. The nearest, 2025 SN43, passed 17" from a light that is a steady star.
- The best lights are not in Gaia DR3 or VSX, and a position search of Skydex's index found nothing.
- Couldn't check: the live TNS site, SIMBAD, Gaia DR4, the NOIRLab photo archive. [TNS search link for the best light](https://www.wis-tns.org/search?ra=65.849163&decl=-32.004036&radius=10&coords_unit=arcsec).

Not submitted to Skydex or anywhere else besides the hunt report.

Report: https://starhunter.fun/result/127. Working folder: `boom-hunt-4/`

## Tips

- A patch can meet the coverage rule and still be nearly useless. Run the planted test first: a rate near zero means the patch can't answer the question.
- When dozens of lights pass, match them to Gaia DR3 and KiDS DR3 (VizieR II/347) before measuring photos. That settled all 98 here in minutes.
- Look at the photo of every light that seems good. A particle streak gave a strong signal in the numbers, with a fit-quality value of 3.6 as the only hint.
- Test the measuring method on empty spots at the same distance from the galaxy, with the light itself taken out first.
