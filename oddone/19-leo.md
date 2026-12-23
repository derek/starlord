# oddone hunt 19: Leo

23 Dec 2026, card oddone@40, seed 342469036. Patch RA 162.534 Dec +13.667 (b +58.7), 137 Gaia stars.

**Pick:** the third, Gaia DR3 3873026036644672256 / TIC 63859656 (4.2; the top four are 4.6, 4.2, 4.2, 4.0). The first two have no TESS light curve. A slightly evolved Sun-like star, G 13.2, about 740 pc.

**The orbit is already listed:** DR3 has only an acceleration solution. DR4 has a 2,365 d orbit (e 0.41, a0 2.98 mas) and a matching speed orbit (2,378 d, swing 9.5 +- 2.6 km/s). The public GAMS triage list has it too, and puts the chance that one ordinary star explains it at zero and that a close pair does at 0.85.

**Our refit:** 50 DR4 position visits give P 6.5 yr (95%: 6.1-7.1), e 0.41, i 42, a0 2.99 mas, leftover scatter 0.035 mas. That is a separate fit to the same Gaia data, not independent evidence.

**The partner:** 1.05 Msun (95%: 0.95-1.15, main star taken as 1.05 +- 0.09) if dark. One ordinary star can move the light centre by at most about 1.5 au; 2.24 au is measured. That leaves a heavy white dwarf or a tight pair of red dwarfs of about 0.5 Msun each.

**White dwarf or red-dwarf pair?** A pair should make G - K redder by about 0.035 mag. Against 2,390 comparison stars the pick shows -0.008 +- 0.020. Variants of the test run from 0.3 to 2.5 sigma against a pair; the main one gives 2.1. This leans to the white dwarf and does not settle it.

**TESS, sectors 45, 46 and 72 (TESS-SPOC full-frame):** no dips (12.6 d, 0.93x flipped); planted 6 Earth radii 17 of 20 found, 5 Earth radii 7 of 20.

**Too rough to use:** our own speeds from 24 DR4 RVS spectra (7.0 +- 2.7 km/s, no better than shuffled dates).

**Runners-up:** DR4 splits the second (3884967042160054016) and fourth (3885064245859756672) into pairs 0.47 and 0.54 arcsec apart, which likely explains their scores. The first (3885058542143186304) is a listed pulsator with a 797 d DR4 orbit.

**Is it new?** No, see above. VSX, WDS, TOI and Exoplanet Archive: not listed. SIMBAD and DESI: couldn't check. Skydex: not checked.

**Next test:** a sharp infrared spectrum, which would show a red-dwarf pair, or an ultraviolet spectrum for a white dwarf.

Report: https://starhunter.fun/result/133. Working folder: `oddone-hunt-leo-2/` (`hunt_code.py`)
