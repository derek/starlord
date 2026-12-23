# boom hunt 1: Libra

23 Dec 2026 (UTC), card supernova@1, seed 788656099. Patch RA 222.66436 Dec -16.25201. "starhunt boom" is the supernova card.

**Result:** no supernova. 94 lights passed the search: 42 were glare from Alpha Librae, 37 known asteroids at standstill, 13 steady or noise, 1 a probable unlisted asteroid (126013_13165, 7 Mar 2016) and 1 a slow mover. The search found 15% of planted fakes. Bonus draws 2, 5 and 9 were not checked (Data Lab down).

## The slow mover (unconfirmed signal)

NSC 124989_13502, VR 22.6, is on one path in all 20 DECam VR photos of 20-24 May 2015.

- Position: RA 223.17366 Dec -15.84073 at MJD 57166.008, moving about -2.9" east and +0.8" north per hour.
- The fit puts it at about 38 AU (2-sigma 31-47). For a circular orbit at 40 AU: a 38.7, i 5.5. Chance match per photo: 0.2%.
- The Minor Planet Center checker shows nothing known within 1' on 4 nights (V < 24). SkyBoT's nearest slow object is 33' away.
- Not checked: JPL (timeout), and the Minor Planet Center's unlisted or pending reports (others mine the same photos).
- Nothing sent to the Minor Planet Center or Skydex. A longer arc is needed first.
- **Next step:** find photos from 13 Apr 2015 near RA 224.012 Dec -16.068 (good to 0.3'), or from late Jan to Jul 2015 (`slow_mover_where_to_look.csv`). This needs a Data Lab nsc_dr2.exposure query, which was failing ("too many clients").

Report: https://starhunter.fun/result/120. Working folder: `boom-hunt/`

## Tips

- Patches near the ecliptic fill with asteroids standing still. Run SkyBoT (-rd is degrees, -rs arcsec) on every light. It later blocked our address (403).
- Avoid patches with naked-eye stars. Check leftovers for drift between photos.
- Cutouts from `datalab.noirlab.edu/svc/cutout` with SIZE and the right extn work when the archive is down. `code/chip.py` works out which chip holds a position.
