# oddone hunt 8: Lepus

20 Dec 2026, card oddone@20, seed 108976828. Patch RA 84.754 Dec -16.072 (b -23.1), 449 Gaia stars.

**Pick:** Gaia DR3 2971931796182559616 / TIC 46531643, Sun-like (Teff about 5460-5620, [M/H] -1.0 from GSP-Phot). Score 24.0 against 18.8 for the second.

**Verdict:** worth a second look. Likely a triple, with an extra close partner.

- VSX ROT 4.0 d (Gaia rotation modulation). DR3 Acceleration7. DR4 orbit: 2269.3 d, e 0.141, a0 1.478 mas, parallax 1.661 (602 pc). nss_masses: m1 0.90, m2 0.27-1.48. A dark partner would be at least 0.30 Msun.
- DR4 speed scatter is 52 km/s (66 epochs, abbe 0.91), against about 3 km/s expected from the 6.2-year orbit. fraction_double_lined 0.
- TESS: only QLP S6, 32 and 98 full-frame data, swamped by the contact binary ASAS J053758-1602.9 (49" away, P 0.323178 d, 36-62% peak to peak). After removing it, BLS 0.65 d is 0.67x flipped. Planted 12 Re dips: 4 of 6 found.

## Digging deeper

- 72 RVS spectra (shifted to rest per visit): 54 line up within 15 km/s and 18 are off by 22-145 km/s. With DR4 std 52 and MAD 48 km/s, that means real speed swings (K about 74). The bad visits are unrelated to the scan geometry of a neighbour 13" away (p 0.85).
- Minimum inner partner: 0.42 Msun at 1 d, 0.78 at 4 d. DR4 rotation is best at 3.2 d, but the segments are unsteady. GSP-Spec failed (a nonsense Teff of 3300). The star is 0.34 mag above the patch's main sequence (spread 0.5).
- ZTF: 669 points from 2018 to 2025, steady at about 1.5-2% rms, no periods beyond daily aliases, no eclipses.
- eRASS1 source 48" away is the contact-binary neighbour; the star is undetected.
- None in WDS, TOI, Exoplanet Archive, RAVE, GALAH, APOGEE, LAMOST or SDSS, and nothing from a web search. Nothing in DR4 nss_multiple_orbits, nss_multiplicity, rvs_two_body_orbit or rv_constrained_*.
- Couldn't check: SIMBAD (CDS down, CfA empty), ESO (502), UV (GALEX never covered it; nearest source 52'), DR4 vari_compact_companion and rv_combined_orbital_solutions (503), EPOCH_PHOTOMETRY (500, twice).

Star Hunter report 45. Working folder: `oddone-hunt-lepus/`

## Tips

- DR3 gaia_source has vbroad (not astrophysical_parameters).
- MAST Filtered.Tic can take over 150 s; Caom.Filtered by target_name is fine.
- obs_time_tcb in the epoch astrometry is in ns since J2010 (first CCD). Fit transit_id to time linearly.
- ZTF through IRSA nph_light_curves works (POS=CIRCLE ra dec 0.0005, FORMAT=csv).
