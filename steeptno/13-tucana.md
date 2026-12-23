# steeptno hunt 13: Tucana

23 Dec 2026, seed 100528442. Main patch: draw 3, RA 9.41832 Dec -64.78691.

**Result:** 0 slow links; planted 45 of 300 found (all 45 linkable); chance 0 in 55. Bonus draw 8 (Dorado RA 75.419 Dec -55.211): 0 links, 26 of 150 (27 linkable).

## By-product: 48 short-lived lights

All unconfirmed signals, no spectra. 1 to 29 are clearer, 30 to 42 fainter or weaker, 43 to 48 seen on one night only. Best:

| # | RA | Dec | Seen | Brightness | Notes |
|---|---|---|---|---|---|
| 1 | 29.90577 | -49.63661 | 21 Oct to 9 Dec 2017 | r 21.70 to 20.03 in 6 days | no galaxy within 6" |
| 4 | 2.72896 | -45.24297 | 11 to 29 Dec 2013 | r 20.32 | 1.6" from a faint galaxy |
| 5 | 5.60515 | -51.49401 | 28 Sep to 27 Nov 2016 | r 20.71 to 22.64 | |
| 6 | 17.16114 | -43.51834 | 19 Oct to 12 Dec 2017 | r 21.13 | 8 photos |
| 7 | 349.06998 | -60.99128 | 28 Sep to 28 Oct 2016 | r 21.25 to 22.75 | |

**A 49th light is known:** RA 78.17821 Dec -49.97330 (Feb 2018, r 19.5) is AT 2018pl = OGLE18pl. The Fink TNS copy missed it; Rochester and the Open Supernova Catalog had it. Always use all the lists.

None of the 48 is on the four lists. No SkyBoT asteroid within 15", and none within 10" of the lights of hunts 7 to 12 or 14. Not checked: the live TNS, SIMBAD, Skydex files; NED failed for most. Nothing sent to Skydex.

**Weak spots:** patch 327 (lights 2, 28, 42) had few calibration stars, so 2 and 42 have no calibrated magnitudes. The r photos of 34 subtract badly.

**Another by-product:** RA 21.9499 Dec -63.1822 is a fast-moving, cold, brown-dwarf-like object (CatWISE J012747.99-631055.5, W1-W2 2.2). It is already in CatWISE; whether anyone has studied it is unknown (SIMBAD down).

Report: https://starhunter.fun/result/119. Working folder: `steeptno-hunt-13/` (`lights.csv`, `brightness.csv`; `patches_searched.csv` lists all 23 patches, don't reuse)

## Tips

- Data Lab cutouts give about 30 to 50 photos a minute in total, however many workers.
- SkyBoT can return an error text with status 200 ("Connection closed"): treat it as a failure and retry, not as an asteroid.
