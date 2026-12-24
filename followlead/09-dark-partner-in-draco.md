# followlead hunt 9: lead 38

24 Dec 2026, card followlead@32. Lead: KIC 11904671 = TIC 405683868 = Gaia DR4 2133653685808783872 (DR3 2133653681509923840), our own runner-up from Star Hunter report 40 (an oddone patch in Draco). A Sun-like star, G 11.4, about 780 light years away, in the Kepler field.

**Verdict:** explained, as a candidate. Something of 0.6 Suns circles it and gives no light we can find. Most likely a white dwarf.

- **Orbit (known, Gaia DR4).** 1397.7+-1.9 d, e 0.154, i 94.2. Our blind refit of 82 Gaia visits gives 1398.3 d and cuts the leftover from 1.9 to 0.044 mas.
- **Partner.** 0.590 Msun (0.574 to 0.605) if dark. The pair is 2.9 times as far apart as Earth and the Sun.
- **Old speeds.** SDSS MARVELS measured the star 42 times on 21 dates in 2009 and 2010. Grieves et al. (2017) fitted those speeds, then dropped the star because three stars on its plate varied alike. Gaia's orbit, made from later data, matches them to 0.20 km/s (0.67 if the star never moved). Of 59 other stars on the plate, 58 fit the orbit worse than no motion. APOGEE's 2014 speed fits too: -39.64 measured, -39.66+-0.23 predicted.
- **No second star in the light.** An ordinary partner should give about 17% of the near-infrared light. The APOGEE spectrum shows 0.5+-0.5%; planted partners were found in 161 of 161 similar stars, with no false alarms. Infrared colours agree (828 similar stars).
- **Not fully excluded:** a tight pair of small red dwarfs. 2 of 828 planted cases look as dark, and our red dwarf template is too warm to test it well.
- **Ultraviolet.** No excess in GALEX, so a white dwarf must be cooler than roughly 10,000 to 13,000 K.
- **Spin and dips.** About 12.3 d (already in McQuillan et al. 2014). No dips: best 2.18 d, 0.83 times the flipped data. Planted planets of 3 Earth widths: 4 of 4 found; 2 widths: 3 of 4; 1.5 widths: 0 of 4. The orbit misses a line-up by far, so no flash is expected.
- **Age hint.** The spin suggests 1 to 1.5 billion years, Gaia's age is about 4.5. Gas from the dying partner may have spun the star up. Barium is not raised (three LAMOST spectra against 120 similar stars), so this stays a hint.
- **A disagreement.** The GAMS catalogue says the wobble alone allows an ordinary partner. That is true of the wobble; the missing light is what argues against it.
- **Known lists.** Listed: VSX (ROT), Gaia variable, Gaia DR4 orbit, SIMBAD (15 papers, no title on a partner). Not listed: TOI, CTOI, TESS-EB, WDS. Couldn't check: NASA ADS.

Report: https://starhunter.fun/result/221. Skydex entry `kic-11904671-dark-partner` is on Derek's fork. Working folder: `followlead-hunt-9/`

What would settle it: a sharp near-infrared spectrum for the red dwarf pair, or a far-ultraviolet spectrum to see the white dwarf itself.

## Tips

- MARVELS speeds (2009 to 2012, about 3,300 bright stars) sit in SkyServer's `marvelsVelocityCurveUF1D`. They reach back five years before Gaia. Plates drift: subtract the median of the steady stars on the same plate, and run the same test on all of them.
- SIMBAD's list of papers can point to forgotten data. Its mirror https://simbad.idia.ac.za/simbad/ answers when Strasbourg is down.
- To look for a hidden red dwarf, plant one in the spectra of similar stars and search those the same way. APOGEE spectra come from dr17.sdss.org when data.sdss.org times out.
- Kepler-field near-ultraviolet magnitudes: Olmedo et al. 2015, `J/ApJ/813/100` on the CfA VizieR mirror.
