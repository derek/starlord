# steeptno hunt 6: Hercules

22 Dec 2026, seed 123111914, draw 14. Field RA 248.2407 Dec +10.8244 (16-18 Aug 2014 UT).

**Result:** 0 slow links in the 0.5- and 1-degree boxes. Planted 193 of 300 found, the best so far (193 of the 196 linkable). Chance: 12 of 100 scrambled skies. Known asteroids 2018 PN7 and 2011 SE233 were re-found on 2 and 3 nights.

**Bonus patches**, 0 links, no controls run: draw 23 Caelum RA 70.3527 Dec -36.2544, draw 100 Serpens RA 237.2341 Dec +10.9883. A blue dot in a spiral at RA 237.3657 Dec +10.7913 is steady (also in SDSS, Pan-STARRS and Gaia DR3 1189140555792961024): not a supernova.

Report: https://starhunter.fun/result/110. Not Skydex-worthy: Skydex already has high-latitude-nsc-decam-parallax-null (5,559 steep-sky fields, no new object), so one more empty patch adds nothing. Working folder: `steeptno-hunt-6/`

## Tips

- Known asteroids are too fast for the slow linker, so test with a fast straight-triple search (5-100"/h, same filter, 3 exposures of one night, 0.6" middle dot). It gave exactly the 2 known ones.
- link() takes 0.4 s on 3 consecutive nights if only the first/last night pair is used.
- A one-season search (ndet >= 2, deltamjd < 15) is swamped by saturated stars and blended galaxy pieces. Keep r 16.5-22 and class_star > 0.45, compare with Pan-STARRS, then look at SDSS against Legacy cutouts.
- VizieR Strasbourg gave 404 on 22 Dec 2026; vizier.cfa.harvard.edu works in 0.25-degree tiles (a full degree cuts off).
