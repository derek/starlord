# oddone hunt 5: Libra ("Shadow Dancer")

20 Dec 2026, card oddone@16, seed 748877142. Patch RA 228.475 Dec -17.504 (b +33.6), 348 Gaia stars.

**Pick:** TYC 6174-522-1 / Gaia DR3 6257647851398552960 / TIC 432253941, a subgiant (MG 2.67, BP-RP 1.10, 472 pc), nicknamed "Shadow Dancer". Score 22.9 against 18.0 for the second (halo giant 6258982413699911808, RV +335).

**Verdict:** worth a second look. The partner leans towards a white dwarf or two red dwarfs; this is not proven.

## Evidence

- DR4 AstroSpectroSB1: P 647.17 d, e 0.185, a0 1.3375 mas. nss_masses: m1 1.33, m2 0.646 (0.60-0.69), flux ratio about 0 (upper 0.010) against about 0.014-0.022 expected for a K dwarf. AMRF 0.392.
- DR4 rvs_two_body_orbit agrees (646.9 d, K 7.34); fraction_double_lined 0. GSP-Spec: Teff 5190, logg 3.2, [M/H] -0.24. FLAME M1 1.53-1.74.
- The wobble orbit is 0.631 AU against 0.601 AU from speeds (ratio 1.05, no dilution). A normal-star partner (Mamajek table) would add 0.9-3.7% light, against Gaia's limit of 1.0%.
- RAVE DR6 (2009: -32.64, -32.53) and GALAH DR3 (2017-02-20: -26.37; Teff 5070, logg 3.54, [Fe/H] -0.29, Ba not enhanced) match the DR4 orbit to under 0.4 km/s only if DR4 t_periastron counts from J2017.5 (the DR4 ref_epoch). With J2016.0 they miss by 2.6-5.5 km/s.
- Old positions (Tycho-2 1991, UCAC4 1985, 2MASS 1999, against DR4 proper motion 6.32/6.25): Tycho-2 and UCAC4 disagree in opposite directions (+3.1 and -2.7 sigma in Dec); UCAC5, 6.4/6.0 +-1.0, agrees. No convincing third body.
- DASCH: 1,143 good plates from 1889 to 1989, steady at about 12.1 mag (5-year medians 12.03-12.16), no period, nothing at 647 d.
- TESS: only QLP/TARS full-frame S91; BLS 0.334 d SDE 12.0, below 14.9 flipped. K2 C15 EVEREST (EPIC 249807685): no dips (SDE 3.8 against 3.6 flipped).

## Checks

- None in VSX, WDS, Exoplanet Archive, TOI, eRASS1, ROSAT, ASAS-SN, ASAS-3 variables, APOGEE or LAMOST. A web search found no papers.
- Gaia DR3 already had an AstroSpectroSB1 orbit (P 650.6 d).
- Couldn't check: CDS SIMBAD (down), UV (GALEX never covered the spot), the Shahaf+2024 white dwarf census (arXiv 2309.15143; VizieR id not found).

Star Hunter report 36. Page with an animated orbit: https://claude.ai/artifact/6zFxS5mjkUtXxocPskpUqM. Skydex status: see [skydex](../skydex/README.md). Working folder: `oddone-hunt-libra/`

## Tips

- MAST Filtered.Tic took about 75 s but worked. Use QLP DET_FLUX, not SAP, for BLS.
- DASCH works with no key: POST `https://api.starglass.cfa.harvard.edu/public/dasch/dr7/querycat` with `{refcat:"apass",ra_deg,dec_deg,radius_arcsec}`, then `/lightcurve` with `{refcat,ref_number,gsc_bin_index}`. The public `/cutout` gives plate FITS cutouts (base64 gzip).
