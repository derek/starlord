# steeptno hunt 4: Eridanus, two patches

22 Dec 2026, seed 656888947. Draws 6 (Pavo) and 10 (Bootes) failed the cadence test.

- **Patch A:** draw 14, RA 32.6311 Dec -48.6106. One 3-night, 5-dot link (r 23.4, about 27 AU), **ruled out**: 33 of 100 scrambled skies fake one, and 7 DECam images show nothing at the third-night spot.
- **Patch B:** draw 17, RA 67.2396 Dec -25.8726. No links, also none in a 1-degree box. 2022 SZ257 and 2015 RT359 were each caught on one night.

Planted movers found: 50 of 300 (A), 17 of 300 (B). That is all that had 5+ dots on 3+ nights.

Star Hunter report 104. Not Skydex-worthy. Working folder: `steeptno-hunt-4/`

## Tips

- "Could not get JDBC Connection" means just retry.
- One join replaces the IN() chunks (about 30 s): `FROM nsc_dr2.object AS o JOIN nsc_dr2.meas AS m ON m.objectid=o.id WHERE` an o.ra/o.dec box `AND o.ndet<=4`.
- Screen cadence in 2 s with the NOIRLab archive adv_search first.
- Chip order can differ by one HDU between files: check EXTNAME.
- SkyBoT sits about 5-6" from the real dots.
