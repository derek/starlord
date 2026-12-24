# cold hunt 1: two cold objects hiding in the Milky Way band

24 Dec 2026, card coldnbr@13. [Report 173](https://starhunter.fun/result/173), with all pictures and tables.

**Result:** two likely brown dwarfs (balls of gas too light to shine like stars) that no brown dwarf list we could check has. Both are unconfirmed signals.

| | CWISE J090140.27-530850.8 | CWISE J063558.83+214616.9 |
|---|---|---|
| Constellation | Vela | Gemini |
| Height above the Milky Way's plane | -4.5° | +6.5° |
| W2, W1-W2 | 15.14, 2.20 | 15.74, 1.41 |
| Motion | 0.35"/yr, 10.3σ | 0.60"/yr, 10.8σ |
| J | 17.22 (VISTA) | 17.26 (UKIRT, measured by us) |
| Likely type | T6 (T5 to T7) | T4 to T5 |
| Distance estimate | 90 light-years (75 to 140) | 140 light-years (120 to 190) |
| Brown dwarf pattern in SPHEREx | 13.1σ | 10.9σ |
| Best of the blank spots beside it | 5.1σ (14 spots) | 3.1σ (12 spots) |

Types and distances come from colours and brightness, not from a proper spectrum or a parallax.

**Practice:** WISE J174124.26+255319.5 was found again, moving 1.5" a year.

**Main patch** (seed 979014862, Pegasus, RA 339.608 Dec +5.022, 0.5°): 23,740 sources, 78 with the right colour, one with a 4σ motion. Its light does not move in the pictures, so nothing real.

**Bonus:** 156 circles of 2° radius near the Milky Way's plane. Quality cuts left 611 fast, cold-looking sources. 325 had been tested in moving pictures when this was written.

## Why they look real

- Both move in WISE pictures from 2010 to 2024 (22.5σ and 10.7σ). With the dates shuffled 300 times the best chance results were 14.7σ and 6.1σ.
- The Dark Energy Camera saw the Vela one shift between 2016 and 2018, by the same amount and in the same direction.
- The Gemini one is nearly invisible in Pan-STARRS red light and bright in the UKIRT infrared picture.
- SPHEREx shows the 4-micron peak and the 3.3-micron methane gap in both.

**Is it new?** Not in UltracoolSheet, the 20-parsec census (arXiv 2312.03639), arXiv 2611.37777, the Backyard Worlds list (arXiv 2604.01323), ten other brown dwarf papers, Skydex or VSX. VizieR (162 and 219 tables) has them only in general sky surveys. Couldn't check: SIMBAD.

**Skydex-worthy:** yes, as candidates.

## Re-found along the way

CWISE J053046.20+440849.2 moves 1.4" a year and looked new until the 20-parsec census turned out to list it.

## Open leads

CWISE J045232.51+342106.7 in Auriga (W2 14.96, W1-W2 1.54) moves 0.25" a year and its light shifts in the WISE pictures. It is not in the brown dwarf lists we checked, and 185 of 186 VizieR tables answered with nothing beyond general sky surveys. SPHEREx sees it (about 8σ) but fits every type from T5 to Y about equally well, and Pan-STARRS shows nothing at the exact place. No blank-spot test was finished, so it is not a pick.

CWISE J095524.08-671923.3 in Carina (W2 16.15, W1-W2 1.49) turned up at the very end. It moves too, about 0.36" a year. Only the quick comparison with known lists was done.

## Tips

- arXiv 2611.37777 searched the whole sky for these objects in 2026 but skipped everything within 10° of the Milky Way's plane. New ones are more likely there.
- Check the 20-parsec census (tables in the arXiv source of 2312.03639). UltracoolSheet lacks some of its objects.
- CatWISE motions in crowded sky are mostly false. Take the unWISE pictures one visit at a time (WiseView), subtract the average picture for each scan direction, and fit a light moving at the listed speed. Listed brown dwarfs scored 8σ or more.
- Traps: glare near fast bright stars (Luyten's star, mu Cassiopeiae) copies their motion, and infrared echoes near Cassiopeia A really move.
- SPHEREx confirms or rejects a candidate in about five minutes. Run the same fit at blank spots.
- Astro Data Lab: the plain query address with circles of 2° is quick, but it returns 502 errors under load. IRSA has the same catalogue. WiseView needs one request at a time.
