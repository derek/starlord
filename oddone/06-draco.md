# oddone hunt 6: Draco

20 Dec 2026, card oddone@16, seed 7752520. Patch RA 285.366 Dec +50.389 (b +19, edge of the Kepler field), 679 Gaia stars.

**Pick:** TIC 279919473 / Gaia DR3 2133676466313603968 / KIC 12051816 / TYC 3549-277-1, a gamma Dor pulsator (VSX DSCT|GDOR; TESS-SPOC full-frame data in 11 sectors, main 1.534 c/d at 1925 ppm). Score 24.2 against 19.0 for the second, KIC 11904671 (DR4 1398 d orbit), which has Kepler data; the pick has none.

**Verdict:** worth a second look, because Gaia's own numbers disagree about the partner's mass. Leaning towards a small faint partner (about 0.25 Msun) with Gaia's speed swing too big because of broad lines, but the later spectra check below makes the speed swing look solid. Not settled.

## The mismatch

- DR4 orbit: P 919.7 d, e 0.32, i 130, a0 1.215 mas, plus a speed orbit with K 5.43.
- Speeds say m2 is 0.45. The photocentre says 0.25 (dark) or 1.07 (bright normal star). Gaia nss_masses gives m2 0.45 with flux ratio 0.115, where a normal 0.45 Msun star gives about 0.003.
- Ideas: speeds diluted by a bright partner's lines, an unresolved third star, or a hot subdwarf (long-period sdB+F class).

## Digging deeper

- Pulse timing (cleanest mode 2.457 c/d plus harmonic, 11 sectors) fits an orbit scale of 0.61+-0.35 of the speed-orbit size with the J2017.5 periastron convention; J2016 gives -1.13+-0.63. Close g-modes near 1.53 c/d can't be resolved per sector.
- DR4 all_source_rvs: vbroad 86 km/s, 29 transits, fraction_double_lined 0. XP Teff 7085, early F.
- Colours: dereddened G-Ks 0.759 equals a single F1V (0.760). An 11-33% normal partner predicts 0.80-0.84, an sdB 0.80-0.82.
- The 29 RVS spectra agree to 1.16 km/s. One visit (2019.57) is off by about 24 km/s, but including it would give K 8.6-10, so Gaia dropped it: the speed swing looks solid.
- A red-dwarf pair, Gaia DR4 2133676466310968832 and 2133676462015612800 (G 16.1 and 16.0, 0.37" or 103 AU apart, about 0.5 Msun each), sits 15.7" (4,400 AU) from the pick with the same parallax and motion within 1.1-1.2 km/s (escape 1.4). Likely a four-star system. Not in WDS.
- BLS: 36.1 d, SNR 11.57 against 11.49 flipped.
- Couldn't check: UV (GALEX never covered it). LAMOST and APOGEE VizieR tries (V/164, V/156, V/153, III/284) were empty, but the ids are unsure.

The notes record no Star Hunter report for this hunt. The star is on Skydex as `tyc-3549-277-1-mass-mismatch`; see [skydex](../skydex/README.md). Working folder: `oddone-hunt-draco/`

## Tips

- Mast.Caom.Cone hangs. The BLS "snr" objective needs dy.
- DR4 tables: all_source_rvs (vbroad, double-lined fraction), vari_rad_vel_statistics, ap_rvs, ap_xp. The nss_orbital_alternative_validation_criteria_* tables exist.
- Per-visit DR4 data come from the ESA data-server "data" endpoint with RETRIEVAL_TYPE EPOCH_ASTROMETRY, EPOCH_PHOTOMETRY or EPOCH_SPECTRUM_RVS, RELEASE Gaia DR4, FORMAT CSV, DATA_STRUCTURE DATAMODEL_STANDARD (INDIVIDUAL is deprecated).
- For this star the RVS spectra were already shifted to rest (no speed column). Other stars were not: check first.
