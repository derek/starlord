# fade hunt 3: Monoceros, a stripped giant

22 Dec 2026. 174 fresh stars checked.

**Pick:** Gaia DR3/DR4 3058138794907540480 = TIC 187516123 (Monoceros, G 13.5). Total eclipses every 50.0931 d: a hot star is hidden for 28.6 h behind an orange giant. TESS S7 (second eclipse), S87 and S111 (whole eclipse) confirm it. Next mid-eclipse: 24 Jan 2027 19:44 UTC.

**Current best weights** (these replace a first estimate of 3.9 + 0.9):

| | Hot star | Giant |
|---|---|---|
| Mass (Suns) | 3.5 (3.0-4.1) | 0.62 (0.44-0.88, under 1.1 at 95%) |
| Radius (Suns) | 2.3 | 10.2 |
| Temperature | about 13,350 K | about 4,510 K |

Distance 4.3 kpc, E(B-V) 0.20. The giant is lighter than its partner, which means past mass transfer.

## Evidence

- Three clues agree: the giant's speed of 79.7+-4 km/s (46 Gaia DR4 RVS visits); the DR4 parallax of 0.193 minus tentative_parallax_bias of -0.063, giving 0.256 mas (the first round forgot this correction); and a twice-per-orbit light wave. Without the bias correction the giant is 1.1 (0.8-1.6).
- Stress tests: planted speeds are recovered for the giant (79 in, 79-80 out, +-2). The hot star's own speed is not measurable (planted 79 came back 22+-44), so none is quoted. The odd speed group was one bad visit (MJD 58802.73); dropping it changes nothing.
- Leftovers: a cosine term of about 14 km/s in the speeds is unexplained, and the wave is bigger in Gaia RP than theory.
- Evolution: the giant fills about 46% of its Roche lobe, L about 39 Suns. A bare shrinking core at 50 d should be about 4-5x brighter and hotter, so a helium-burning, partly stripped giant fits better (rough formulas, no computed models).

## Is it new?

- CORRECTED 26 Dec: the eclipses ARE listed, as ASASSN-V J072207.51-060402.8 (VSX, type EA, P 50.090 d), placed on the blended neighbour 8.2 arcsec away; the first search used 4 arcsec and missed it.
- No hits in Skydex (fresh clone, 22 Dec), Kostov 2025, the ATLAS and ZTF lists, about 600 Zenodo files, all four big plain-text Zenodo tables, or the post-mass-transfer catalogue (arXiv 2605.31290).
- The only listing is a bare id in the 12,269-star preselection of Frostbyrne/gaia-dr4-fading-stars.
- SIMBAD and VizieR were down on 22 Dec: retry before any entry. Worthy of Skydex as a candidate; nothing drafted or submitted.

Report: https://starhunter.fun/result/107. Working folder: `fade-hunt-3/` (`hunt_code_weighing.py`, `hunt_code_stress_tests.py`)

## Closer look, 26 December 2026

- **Already known:** ASAS-SN catalogued the 50.09-day eclipses under the neighbouring star (its pixels blend the two). New here: which star is eclipsed, that the eclipse is total, the giant's swing, and the mass function.
- **Blind re-analysis** (raw data only, not told the result): same eclipses; period 50.0924 +- 0.0003 d; giant's swing 75 +- 4 km/s (first analysis 79.7 +- 4); mass function 2.2-2.6 Suns, so the hot star is the heavier one. It could not pin down the giant's weight: 0.2 to 2 Suns are allowed. The 0.6 Suns above depends on Gaia's tentative parallax correction and the eclipse geometry.
- **Speed pattern:** the speeds lead the eclipse clock by about 0.02 cycles, probably because the hot star's hydrogen lines blend with the calcium lines. The calcium lines are not clearly deeper in eclipse, so light from the neighbour in Gaia's spectra is not excluded.
- **Next mid-eclipse:** 24 January 2027, 19:36 UTC +- 15 min (blind fit; first fit 19:44), then 15 March 2027, about 21:53 UTC.
- **ASAS-SN's own light curve** (V, 2015-18, blended with the neighbour): 7 points within 0.6 d of our predicted mid-eclipse, all 0.33-0.38 mag faint. ASAS-SN assigned the eclipses to the neighbour (a star about 3,100 light-years away).
- **Harvard plates** (DASCH DR7, 407 clean plates 1900-89, blended): 7 plates from 1931-52 are 0.35-0.64 mag faint within a day of predicted mid-eclipse. A period scan peaks at 50.093 d; 600 random clocks reach 0.42 mag at most. So the period has held for 96 years.
- **Not checked:** SIMBAD (mirror refused 8 tries on 26 Dec).
- **Skydex:** entry `tic-187516123-stripped-giant-eclipse` prepared with code and tables.
- **Would settle it:** sharp spectra near 12 January and 6 February 2027 and during the eclipse.
- Lesson: search VSX and ASAS-SN out to 20 arcsec, not 4.

**Left open, not in VSX:** 2917199000712697088 and 4066630930346466176 (irregular dips in ZTF and Gaia; literature not checked).

## Tips

- A known eclipse clock plus stacked epoch RVS spectra gives speeds even at S/N of about 2 per visit.
- DR4 parallaxes: always subtract tentative_parallax_bias.
- Test deep dimmers for a period first. mast.stsci.edu/tesscut works for quick TESS checks.
- Slow faders with negative parallax off the Milky Way are mostly quasars.
- gaiadr4.vari_summary works as 8 async jobs split by source_id (one big query times out).
- DR4 epoch photometry: `gea.esac.esa.int/data-server/data?RETRIEVAL_TYPE=EPOCH_PHOTOMETRY&ID=Gaia DR4 <id>&RELEASE=Gaia DR4&FORMAT=csv`.
