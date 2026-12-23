# partner hunt 1: Eridanus

23 Dec 2026, card invisiblepartner@1, seed 583920417. The card asks for a star swung around by a partner that can't be seen: weigh the partner, say what it probably is, and look for a gravity flash in TESS.

**Practice (Gaia BH1):** 8.69 Suns from the speed and 9.90 from the wobble, as the card expects.

**The draw:** 376 stars in the list, 20 drawn. Darkness grades: 1 strong, 4 fair, 15 weak. The two weights agree within 15% for 19 of the 20; the exception is 2978347480888326784 (wobble weight 17% lower). In the whole list: 44 strong, 71 fair, 261 weak.

**Pick:** Gaia DR4 4950454488774163328 / TIC 49619179 / TYC 7555-251-1, the only strong one. An orange, spotted star of 0.86 Suns, G 11.3, 424 light-years away, RA 38.079 Dec -41.476.

- Orbit 12.4198 d, nearly round (e 0.009), tilt 92.0 +- 1.1 degrees.
- Partner 0.87 Suns (0.85-0.89). Our weights: 0.87 from the speed, 0.90 from the wobble.
- One ordinary star of that weight would be as bright as the star itself. Two small stars would add 7% of its light; Gaia allows about 1% (2% at 3 sigma).
- Infrared: G-K is normal to -0.004 mag, with a scatter of 0.030 among 2,962 similar stars. Two small stars would add roughly 0.2 mag.

**Verdict:** probably a white dwarf, unconfirmed. The main rival, a tight pair of small red stars, fits badly. It is too light for a normal neutron star. Telescope spectra would settle it.

**Is it new?** The star and orbit are known: Gaia DR3 and DR4 list the orbit, and VSX lists the star as a rotating variable. We found no paper on the partner (web search by its names, plus a text search of about 15 papers on Gaia's hidden partners). SIMBAD was down and Skydex was not searched. The December 2026 TESS flash search (arXiv 2612.16695) appears to leave this star out: it took partners of 0.3-1.4 Suns only for orbits of 50-1000 d, and shorter orbits only from 1.2 Suns up.

**Flash test (same star, line-up chance 39%):** no flash.

- Expected if lined up: 604 ppm for 2.8 h, or 467 ppm after the light a white dwarf blocks.
- TESS sectors 3, 30, 97 and 104-107. 11 predicted times have data; none of them is in sector 3.
- Measured -80 +- 43 ppm (error from 50 other places in the orbit, 46 of which were higher).
- Planted 467 ppm flashes came back at about 340 ppm, 50 of 50. Planted 200 ppm: 47 of 50 above every control.
- Moving the time and period within 3 sigma gives at most 114 ppm, and 4 of 50 controls did as well.
- So the partner most likely passes just above or below the star's face, at least about 1.7 degrees from edge-on. Gaia's own best tilt says the same.

## Tips

- For near-round orbits, use the correlation between `t_periastron` and `arg_periastron` (0.99995 here). The flash time is then good to 0.5 h, not 23 h.
- The Gaia DR3 orbit gives an independent time. It landed 44.00 orbits from the DR4 one, 0.2 h off, which also supports the J2017.5 clock for DR4.
- The 1.2-day running median eats about 27% of a 2.8 h flash. Correct heights with planted ones.
- TESScut had sectors 105-107 before any ready-made light curves did.
- GAMS (gams-triage.org) uses the wobble alone, so it can't rule out a pair here. Wobble plus speed is a sharper light test.

Report: https://starhunter.fun/result/140. Working folder: `partner-hunt-1/`
