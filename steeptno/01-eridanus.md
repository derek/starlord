# steeptno hunt 1: Eridanus

21 Dec 2026, card steeptno@1, seed 526108812, 7th draw. A search for moving objects in NSC DR2, field RA 66.576 Dec -27.271 (ecliptic latitude -48.1, b -42.6). 5,089 single-detection objects over 48 nights from Dec 2013 to Nov 2018 (22 nights with 2+ exposures).

**Verdict:** ruled out. 3 slow short tracks, all on night MJD 57718 with the same shift of about 1.1" between exposures c4d_161126_064518 (r_ls9) and _065907 (i_v1), are likely an image offset. No links over 3 nights. 111 fast pairs against a mean of 115 in 5 shuffles (chance). SkyBoT: 6 known asteroids of V < 23 near the field, none on imaged dots (exposures covered only part of the box).

Star Hunter report 49. Working folder: `steeptno-hunt/`

## Tips

- Data Lab TAP works (about 45 s per query; IN() of 1000 ids is fine).
- SkyBoT answers HTTP 204 with an empty body when nothing is there.
- Caveat for the card: NSC merges detections within about 0.5" into one object, so slow movers on nights with exposures minutes apart have ndet >= 2, and an ndet = 1 recipe can't see them.
