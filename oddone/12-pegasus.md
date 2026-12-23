# oddone hunt 12: Pegasus

22 Dec 2026, card oddone@37 (fixed 0-12 score recipe), seed 351855004. Patch RA 328.055 Dec +12.606 (b -31), 379 Gaia stars.

**Pick:** the third, Gaia DR3 1766453223449708544 / TIC 385079670 (4.5; next 4.4). The first (1767757828355747456, 5.7) and second (1766444874033257728, 4.9) have no TESS files, and their speed scatter is just faintness.

It is a metal-poor giant (GSP-Spec about -1 to -1.8), moving 417 km/s relative to the Sun on a retrograde Galactic orbit (v_phi about -171 km/s). DR3 lists no orbit. DR4: P 1817+-173 d, e 0.05, i 165, a0 0.864 mas, parallax 0.560, gof 5.7.

TESS S55 and S82: no dips (0.64x flipped), likely red-giant ringing near 26 uHz in both sectors. DASCH 1893-1989: steady. SIMBAD down.

## The companion

- A joint fit of DR4 positions and our own per-visit speeds: P 4.75 yr (4.60-4.91), i 171, half swing 1.5 km/s. Dark partner 0.64-0.95 Msun (0.69 if the giant is 0.8).
- The giant is carbon-rich (CH-star type). Its extra RVS lines match HD 198269 and HD 201626 at r 0.94 (ordinary giants about 0), and it is in the Lucey+2023 CEMP list (J/MNRAS/523/4049, probability 0.999994).
- Most likely a white dwarf, not proven. Ce and Nd lines are blended with carbon-molecule lines, so they are not quoted. Next test: a sharper spectrum for barium, or UV.

## Sibling test

- Fast giants (vtan > 180) with DR4 orbits, dark-partner masses for a 0.8 Msun giant: 205 carbon-rich ones (Lucey probability > 0.95) have a median of 0.74, 2% under 0.45, 60% with e < 0.2. 467 matched ordinary giants: 0.57, 26%, 33%. It holds under distance, fit-quality and zero-point cuts. Table `sibling_giants.csv` in the hunt folder.
- Near-twin: Gaia 2853089398265954432 (G 11.0, 4.77 yr, e 0.08, 0.77 Msun), also retrograde (v_phi about -340 km/s; the pick about -165). 56% of 172 carbon-rich siblings with speeds go backwards, but the sample is speed-selected.
- Age is probably 10-13 Gyr by star type, not measured.

## Barium check

- GALAH DR4 has [Ba/Fe] >= 1 in 5 of 6 carbon-rich siblings against 1 of 35 ordinary ones (p 5e-5). HE 0002-1037 (2.0) and HE 0039-2635 (2.1) are published in arXiv 1901.05968.
- No sharp spectrum of the pick in ESO, Keck (HIRES, ESI, DEIMOS, LRIS, KPF), CADC, MAST or LAMOST. None of the near-twin at ESO or Keck HIRES; other archives not searched.
- ESO spectra exist for 10 siblings, but the ESO file server timed out on 22 Dec, so our own barium measurement was not done.

Report: https://starhunter.fun/result/92 (pictures not attached; the upload timed out). Skydex: "not yet"; see [skydex](../skydex/README.md). Working folder: `oddone-hunt-pegasus/`

## Tips

- Run lookups in a thread pool (6) with 50-80 s timeouts. ESA vari_summary times out; MAST Caom.Filtered takes about 60 s.
- DR4 RUWE is blank for stars with orbits. DR4 atmosphere tables are ap_xp and ap_rvs.
- This star's RVS spectra were not shifted to rest (calcium lines sat at the star's own -327 km/s): measure the shift first. That also gives a speed per visit (about 0.8 km/s each at G 11.65).
- ESA TAP: big sync joins time out. Async with uploads of 5-7k ids works about half the time. Filtering nss_two_body_orbit alone by source_id ranges is fast.
- GALAH DR4: `datacentral.org.au/vo/tap`, table galah_dr4.mainstartable, by gaiadr3_source_id.
