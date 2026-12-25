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

**Is it new?** No (corrected 25 Dec 2026). The star is in Mueller-Horn and others 2026 (A&A 709, A62, table 2), a Gaia DR3 list of ordinary stars that may hide a dead-star partner. Their rough estimate from summary numbers was a partner of 1.25 (+0.36, -0.28) Suns and a 17-day orbit, and the star did not pass their final quality cut. Gaia DR3 and DR4 list the orbit, Gaia DR4 lists the partner's weight, VSX lists the star as a rotating variable, and RAVE papers list it as an active star and a spectroscopic binary candidate. The first version of this note said SIMBAD was down and Skydex was not searched; both are done now, see the closer look below. The December 2026 TESS flash search (arXiv 2612.16695) appears to leave this star out: it took partners of 0.3-1.4 Suns only for orbits of 50-1000 d, and shorter orbits only from 1.2 Suns up.

**Flash test (same star, line-up chance 39%):** no flash.

- Expected if lined up: 604 ppm for 2.8 h, or 467 ppm after the light a white dwarf blocks.
- TESS sectors 3, 30, 97 and 104-107. 11 predicted times have data; none of them is in sector 3.
- Measured -80 +- 43 ppm (error from 50 other places in the orbit, 46 of which were higher).
- Planted 467 ppm flashes came back at about 340 ppm, 50 of 50. Planted 200 ppm: 47 of 50 above every control.
- Moving the time and period within 3 sigma gives at most 114 ppm, and 4 of 50 controls did as well.
- So the partner most likely passes just above or below the star's face, at least about 1.7 degrees from edge-on. Gaia's own best tilt says the same.

## Closer look, 25 Dec 2026

Asked for from the Finds ranked page. Public data only.

**Lists searched.** SIMBAD through its mirror (type SB*, five references, none about the partner). All 215 VizieR tables that cover the position: 129 list the star, and one is the Mueller-Horn list above. A clone of Skydex: the star is only in the search-stage tables of the batch `gaia-dr4-astrometric-eclipses`, never in its results.

**Small stars against one white dwarf.**

- Infrared: 2, 3 or 4 equal small stars adding up to 0.868 Suns would add 0.27, 0.18 or 0.14 mag in K (Mann and others 2019 relation). Seen: -0.006 mag, with a scatter of 0.032 among 3,359 similar stars. That is 8.6, 5.6 and 4.4 sigma against them.
- Eclipses: a small star of 0.42 Sun radii would cut tens of thousands of ppm from the light for tilts within 2.55 degrees of edge-on. TESS shows -80 +- 43 ppm. That rules out a small star for 68% of Gaia's range of tilts (92.03 +- 1.10 degrees). The motion of the two small stars around each other was ignored.
- Far-ultraviolet: GALEX looked for 208 s and saw nothing. From 277 neighbours on the same tile the limit is about magnitude 20.8. A white dwarf of 0.87 Suns must then be cooler than about 11,000 K and have cooled for at least 0.9 billion years (Montreal hydrogen models). With a cautious limit of 20.0: 11,550 K and 0.8 billion years.
- Mid-ultraviolet: 18.04, normal for the star's colour among 293 comparison stars (rough, scatter 0.3 mag).

**The orbit holds.** Our own fit to Gaia's 44 visit-by-visit speeds: swing 55.61 +- 0.23 km/s, period 12.41970 +- 0.00021 d, leftovers 0.97 km/s (chi-square 27.6 for 40), no trend (-0.12 +- 0.08 km/s per year) and no second period. Partner 0.87 Suns (0.85-0.89), the same as before. RAVE measured -22.72 +- 1.14 km/s on 28 Oct 2006, 306 orbits earlier; the Gaia-only orbit predicts -20.72 +- 1.16. Adding that point gives 12.41988 +- 0.00015 d.

**Spin, a loose end.** Three published TESS studies give 8.5-8.9 d, all from sector 3. Raw light gives 8.7-8.9 d in sectors 3 and 104, but 15-17 d in sectors 30 and 97, so the true spin may be about 17 d with two spot groups. Either way it does not match the 12.42-day orbit.

**Verdict after the closer look:** still probably one white dwarf, now with better reasons, and a cool, old one. Not confirmed: two faint white dwarfs or one light neutron star would also stay dark. Not for Skydex: the star is on a published candidate list and our checks only support the ordinary reading. Not checked: ADS full text, Hubble or Swift pictures, a search for hidden lines in Gaia's 44 visit spectra. Files and code: `partner-hunt-1/dig-1/`.

## Tips

- For near-round orbits, use the correlation between `t_periastron` and `arg_periastron` (0.99995 here). The flash time is then good to 0.5 h, not 23 h.
- The Gaia DR3 orbit gives an independent time. It landed 44.00 orbits from the DR4 one, 0.2 h off, which also supports the J2017.5 clock for DR4.
- The 1.2-day running median eats about 27% of a 2.8 h flash. Correct heights with planted ones.
- TESScut had sectors 105-107 before any ready-made light curves did.
- GAMS (gams-triage.org) uses the wobble alone, so it can't rule out a pair here. Wobble plus speed is a sharper light test.

Report: https://starhunter.fun/result/140. Working folder: `partner-hunt-1/`
