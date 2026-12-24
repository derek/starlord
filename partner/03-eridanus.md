# partner hunt 3: a dead star heavier than the Sun, weighed twice, in Eridanus

24 Dec 2026 (UTC), card invisiblepartner@3, seed 861100180. [Report 210](https://starhunter.fun/result/210), with all pictures and tables.

**Result:** Gaia DR4 5088103345887995264 (TIC 121008308, an orange star, G 12.4, 578 light-years) is swung around every 21.3 days by something dark. Its pull gives 1.15 Suns. Its ultraviolet glow, weighed on its own, gives 1.20. Both fit one very heavy white dwarf. It is a candidate: nobody has taken an ultraviolet spectrum that we know of.

**Already known:** the star has been a white dwarf suspect since Parsons et al. 2016, and Gaia lists the orbit and a partner weight of 1.14 Suns. What we add is the ultraviolet weighing and the tests below.

## The search

- Practice on Gaia BH1: 8.69 Suns from the speed, 9.90 from the wobble.
- 376 stars on the card's list, the same as in hunts 1 and 2. Our 20: 2 strong, 4 fair, 14 weak.
- The card's own pick, Gaia DR4 3494029910469026432 (1.38 Suns), is the known neutron star candidate J1150-2203 of El-Badry et al. 2024.
- New angle: we looked up all 376 stars in NASA's GALEX ultraviolet survey. 194 had a match, 42 of them in far ultraviolet too. Four are as blue as a hot white dwarf (far minus near below 2): 5088103345887995264, 1141991435610545792, 5750619883999186176 and 3722651565094601600. The last two are on Skydex already.

## The pick

| | |
|---|---|
| Orbit | 21.327 days, eccentricity 0.02, tilt 118 degrees |
| Bright star | 0.81 Suns, about 4,900 K |
| Partner, from speed and tilt | 1.15 Suns (1.11 to 1.18) |
| Partner, from the wobble | 1.15 Suns (1.12 to 1.18) |
| Partner, from ultraviolet alone | 1.20 Suns (1.15 to 1.26) |
| White dwarf, using both | about 13,800 K, cooling for about 1.35 billion years |
| GALEX, deep image | far 19.77, near 18.95 |

What we tested:

- **Older data:** the orbit fitted to Gaia alone predicts 16.1 ± 1.4 km/s for October 2011. The RAVE survey measured 16.2 ± 1.1.
- **Two small stars:** they would give 30% of the bright star's light. Gaia allows about 1%.
- **Two lighter white dwarfs:** unlikely. A hydrogen white dwarf below about 0.95 Suns that makes the far ultraviolet would give more near ultraviolet than the whole system shows.
- **An active star:** unlikely. TESS and Gaia see it calm and there is no hydrogen glow. Among 345 similar stars the bluest far minus near colour is 2.18; ours is 0.82.
- **A chance neighbour:** the ultraviolet source sits 0.05 arcseconds from the star, and the nearest Gaia neighbour is 10 arcseconds away.
- **A neutron star:** still possible if the ultraviolet comes from something else.

**Limits:** two brightness points in the ultraviolet, a hydrogen surface assumed (helium gives 1.28 and fits less well), and models that stop at 1.3 Suns.

**What would settle it:** a far-ultraviolet spectrum, for example with Hubble.

## Is it known?

- Garbutt et al. 2024 plot a point that matches its minimum weight of about 0.93 Suns. We could not get their full table, so the match is by eye.
- Not in VSX, the TESS planet and eclipse lists, or the main X-ray catalogues. On Skydex only as one row in a code table.
- SIMBAD: couldn't check (down).

## Flash test

Gaia DR4 5583084926455785728 (TIC 52869343, 16.6 days, 1.27 Suns, 13% line-up chance), TESS sectors 6, 7, 33, 34 and 87, six passes.

- Expected after processing: 686 ppm. Measured: 419 ± 198 ppm; honest error from 50 other places 233 ppm, and none of the 50 was as strong.
- That is a weak hint, about 1.8 sigma. The star is already a published candidate on Skydex (tess-gaia-dr4-double-self-lensing-candidates), which reports a stronger signal.

## Leads

- Gaia DR4 1141991435610545792 (TIC 141616140): partner about 1.0 Suns and hot, about 20,000 K, so it cooled for only about 250 million years. If the bright star is old, the white dwarf may come from a merger. The bright star's spin in TESS could tell its age.
- Gaia DR4 1375764542730025728: 11.84 days, 0.96 Suns, 427 light-years, never seen by GALEX.

## Tips

- GALEX far minus near below about 2 finds hot white dwarf partners in minutes, and for a heavy one the two brightnesses and Gaia's distance give a weight.
- Check MAST for a deeper GALEX image: here the error on the far ultraviolet fell from 0.12 to 0.045.
- When VizieR in Strasbourg is down, use vizier.cfa.harvard.edu, one small cone per star, 12 at a time.
