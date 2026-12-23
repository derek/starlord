# oddone hunt 17: Hercules

22 Dec 2026, card oddone@38, seed 661526101. Patch RA 250.648 Dec +50.047 (b +40.9), 265 Gaia stars.

**Pick:** the second, Gaia DR3 1412296435038577280 / TIC 274312051 / TYC 3505-398-1 (4.4). The first is the halo giant 1412261976517315456 (4.7, no TESS). An F star, G 10.3, 287 pc, with a 258 d orbit already in DR3 and DR4: re-find.

**Puzzle:** DR4 nss_masses gives a partner of 0.62 Msun with a flux ratio of 0.08, which is too bright.

**Our result (unconfirmed):** splitting 38 DR4 RVS spectra into two moving line patterns shows the partner. K1 19.2 and K2 27.5 km/s, log-likelihood gain 152 against 18.5 for the best with shuffled dates. Partner 0.98 Msun (0.89-1.09, with the main star guided by the Gaia luminosity mass of 1.28; 0.90-1.20 without), G flux ratio about 0.22. An ordinary Sun-like star.

**TESS, 9 sectors:** no dips (16.75 d, 1.12x flipped); planted 3 Earth radii 9 of 10 found.

## A pattern worth a batch

- 3 of 3 other "too bright" stars tried (5425970281128382208, 5155224579392515968, 2106272341583666304) also show partner lines and come out heavier than listed (0.70 to 1.09, 0.48 to 0.86, 0.73 to 0.86).
- In nss_masses, of 49,350 stars (ORBITAL_SB1_M1, m1 0.9-1.6, m2 < 0.8), 3,373 have fluxratio_lower > 0.04 and m2_upper < 0.75.
- Controls: one low-flux star also gave a strong signal, and two gave weak ones with too-low masses. The method needs care for faint partners.
- The star of [hunt 6](06-draco.md) has the same kind of light and mass mismatch, so the method is worth trying there. Its lines are broad (86 km/s), so it may not work.

Report: https://starhunter.fun/result/108. Skydex: ids in no file (commit cc9e48c8, 26,952 files). The single star is minor; the batch would be the worthy entry. Nothing submitted. SIMBAD down. Working folder: `oddone-hunt-hercules/` (`hunt_code.py`, functions `twin` and `analyse`)
