# oddone hunt 10: Cetus

21 Dec 2026, card oddone@20, seed 726806368. Patch RA 41.385 Dec +10.252 (b -43.5), 157 Gaia stars, none with a DR3 NSS orbit. Scores were soft-capped, 10*(1-exp(-z/10)), so that a huge RUWE still ranks. The top is flat (10.49, 10.43, 9.94, 9.87).

**First:** Gaia DR3 21869702889077376, the known contact binary CSS_J024412.7+101022 (P 0.3229 d), split into a 0.26" pair in DR4. There is no TESS file under TIC 381131228.

**Pick (second):** Gaia DR3 22031670400344832 / TIC 387442222, a subgiant (G 12.7, Teff about 5650, R 2.0).

- DR4 AstroSpectroSB1: P 766.5 d, e 0.141, i 67.3, a0 1.248 mas, parallax 1.868 (535 pc), K 8.13. nss_masses: m1 0.98, m2 0.48 (0.41-0.56), flux ratio -0.015 (upper 0.023).
- The wobble to speed orbit ratio is 1.09+-0.13, so the partner looks dark. But a 0.5 Msun red dwarf would add only about 1.7% light, under Gaia's limit: can't tell a red dwarf from a white dwarf.
- TESS-SPOC S42, 44 and 70 plus QLP S43: BLS 13.23 d at SNR 9.7 against 5.9 flipped is just 2 events in S70. One fails in SAP. The other (BTJD 3227.8, 2,470 ppm, 6.8 sigma) starts right after a momentum dump (quality 32 at 3227.66). Ruled out.
- Not in check_known (DR3); none in VSX or WDS within 2', TOI, CTOI or Exoplanet Archive. SIMBAD: CDS 404, CfA timed out.

Star Hunter report 50 (marked as a re-find). Working folder: `oddone-hunt-cetus-2/`

## Tips

- MAST Filtered.Tic by Gaia id often times out. A cone on CfA VizieR IV/39/tic82 works (TIC uses DR2 ids).
