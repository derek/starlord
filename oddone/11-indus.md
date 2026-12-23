# oddone hunt 11: Indus

21 Dec 2026, card oddone@20, seed 892533058. Patch RA 307.917 Dec -47.796 (b -36.2), 455 Gaia stars.

**Pick:** TIC 100468564 / Gaia DR3 6668326508208665344, the known eclipsing binary ASAS J203246-4811.9 (VSX EC|ESD, P 0.51445 d). Score 32.9 against 24.15 (SW Ind, an RRab halo star) and 22.9 (6668409143380307072, DR3 single-lined orbit 899 d, RUWE 8.9).

**Result:** a triple.

- DR4: an eclipsing single-lined orbit of 0.514448 d (K 57.2), plus an outer orbit of 634.2 d (e 0.27, i 51.4, a0 0.877 mas) and a speed orbit of 635.1 d (K 8.76, e 0.24).
- The third star is about 0.80 Msun. The photocentre implies a light share of 0.14, against about 0.04-0.08 for a normal 0.8 Msun star, so it is not dark.
- TESS eclipse times (SPOC full-frame S27 and S67, QLP S94 and S104) swing by about 4 minutes. A light-travel-time fit gives 1.05x the Gaia orbit with periastron counted from J2017.5 (J2016.0 fails badly), but it needs omega+180 in the sign convention used here.
- Residual BLS: 0.771 d (1.5x the period, a model leftover), 1.1x flipped.
- None in WDS, TOI or Exoplanet Archive; nothing from a web search. SIMBAD: CDS down, CfA 301.

Star Hunter report 43. Working folder: `oddone-hunt-11/`

## Tips

- VizieR IV/39/tic82 on the CfA mirror gives the TIC from a Gaia id fast (MAST Filtered.Tic hung for 90 s).
- DR4 source_id equals the DR3 id (the dr3_neighbourhood column is source_id).
