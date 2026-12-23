# oddone hunt 15: Cancer

22 Dec 2026, card oddone@38, seed 316388899. Patch RA 121.605 Dec +25.913 (b +27), 381 Gaia stars.

**Pick:** the third, Gaia DR3 682003496225208704 / TIC 95618351 / TYC 1935-715-1 (4.9), F-type, R about 2.0, G 9.16.

- DR3 orbit 1766 d. DR4 AstroSpectroSB1: 1824.6 d, e 0.376, i 59.9, a0 7.10 mas, parallax 6.07 (the DR3 parallax of 4.47 is biased), K 6.5 (6.09 from speeds only).
- Dark partner: 0.57 Msun (star 1.12, Gaia) to 0.65 (star 1.4). Our fit of the raw DR4 positions: 1835+-21 d, e 0.373, a0 7.17. Our spectra speeds: K 6.0+-0.5.
- GALEX FUV is normal against 475 similar stars: no white dwarf hotter than about 12,000 K (blackbody estimate). An orange dwarf or a cooled white dwarf, undecided.
- TESS (S44-46, 71, 72): no dips. Best 8.86 d is 1.03x flipped; planted 3-Earth dips 7 of 8 found.

**First and second:** 681886466956516608 (5.8) and 681886432596779008 (5.1), 42" apart and unrelated. VSX and DR3 list them as DSCT|GDOR|SXPHE. The second's Gaia brightness follows scan direction (R2 0.75), the first's partly (0.29, driven by a few points), and TESS shows no wiggle over about 300 ppm. They are likely unresolved close pairs. The DR4 id of the first is 681886466957158272.

Report: https://starhunter.fun/result/96 (pictures not attached; the upload timed out). Working folder: `oddone-hunt-cancer/`

## Tips

- edit_report works signed in, but does not allow new picture uploads.
- For high-scoring "variable" stars, first test Gaia brightness against scan angle (EPOCH_PHOTOMETRY joined to EPOCH_ASTROMETRY by transit_id).
