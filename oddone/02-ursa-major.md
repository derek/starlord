# oddone hunt 2: Ursa Major

20 Dec 2026, seed 52019. Patch RA 175.75 Dec +35.38, 128 Gaia stars with G < 15.

**Pick:** TIC 5079267 / Gaia DR3 4032068950493536256, a red giant with a single-lined orbit (P 250 d, e 0.32, K 4.3 km/s, minimum partner 0.13-0.20 Msun). Score 20.3 against 18.7 for the next. Each sign is capped at 10, because uncapped RUWE dominated. TESS is flat, with no dips. DR4 gives the giant a 466 d orbit against DR3's 250 d.

**Runner-up:** TIC 101642147, an M dwarf with a 4.96 d spot wave of about 3-4%. In DR4 it has a 1568 d astrometric orbit (e 0.23, a0 1.654 mas). A dark partner would be about 0.057 Msun; Gaia nss_masses gives m2 0.068-0.58. No flares in QLP.

Star Hunter report 32. Working folder: `oddone-hunt-2/`

## Tips

- There are no SPOC 2-minute data here, and astroquery `download_products` hung. Direct curl of QLP files works: `archive.stsci.edu/hlsps/qlp/sNNNN/0000/0000/TTTT/TTTT/hlsp_qlp_tess_ffi_sNNNN-<16-digit TIC>_tess_v01_llc.fits`.
- `Catalogs.query_region` for TIC works now. CfA VizieR is fine; CDS SIMBAD is still down.
