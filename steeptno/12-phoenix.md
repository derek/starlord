# steeptno hunt 12: Phoenix

23 Dec 2026, seed 596850292. Main patch: draw 12, RA 23.62118 Dec -49.08472. Bonus slow search: draw 39 Cetus.

**Result:** 0 slow links. Planted 34 of 300 and 21 of 150 found (55 of the 57 linkable).

## By-product: 39 short-lived lights

All unconfirmed signals, no spectra, not yet graded by the vetting method. 1 to 19 are clearer, 20 to 32 fainter, 33 to 39 seen on one night. Best:

| # | RA | Dec | Seen | Brightness | Notes |
|---|---|---|---|---|---|
| 1 | 66.11125 | -37.30968 | 27 Nov 2014 to 12 Feb 2015 | g 21.46, rises then fades | NSC 158046_8045; 2.3" from a galaxy, photo-z 0.15 |
| 2 | 59.14842 | -18.60493 | Nov to Dec 2015 | r 21.47 to 23.10 | hostless |
| 3 | 58.96473 | -46.89790 | Jan 2018 | g 20.07 | brightest, but in a bright star's glare |
| 4 | 37.68772 | -21.04134 | Dec 2014 to Jan 2015 | z 20.43, fading | 2.6" from a galaxy, photo-z 0.10; no photo from before |

**Patches used (draws; don't reuse):** 12 Phoenix, 17 Fornax, 39 Cetus, 44 Eridanus, 66 Indus, 70 Phoenix, 78 Caelum, 89 Phoenix, 91 Eridanus, 96 Phoenix, 147 Reticulum, 150 Bootes, 171 Horologium, 184 Horologium, 191 Lepus.

None in the Fink TNS copy, Rochester, Open Supernova Catalog, Gaia Alerts, VSX, B/sn, Skydex files (commit 71b4c45d) or earlier hunts' lights. Not checked: the live TNS, SIMBAD, NED for 14 lights. AT 2023txj was re-found. Nothing sent to Skydex.

Report: https://starhunter.fun/result/117. Working folder: `steeptno-hunt-12/` (`lights.csv`, `brightness.csv`, `lights_not_kept.csv` with the 49 dropped)

## Tips

- When TAP jams, use `datalab.noirlab.edu/query/query?sql=...&ofmt=csv&async=False` with Data Lab's public anonymous-access header.
- **Trap:** Legacy Surveys exposures-tgz cut-outs clipped by a chip edge (a side under about 98 px) can put the spot up to 4" off, giving false "absent" photos.
- Whole-chip fallback: `code/ccd2.py`, 20 to 30 s per light.
- Two lights that DR10 did not show were also absent in the original photos.
