# oddone hunt 21: Leo

24 Dec 2026, card oddone@43, seed 479135286. Patch RA 150.590 Dec +16.668 (b +49.6), 151 Gaia stars. Scores are flat at the top: 4.2, then six stars at 4.0.

**Pick:** XZ Leo, Gaia DR3/DR4 622859597535110016 / TIC 337710543 (4.0). A known pair of touching stars, G 10.4, circling every 11.7 hours, about 1,215 light-years away.

**What Gaia lists:** DR4 has an EclipsingSpectroSB1 solution with K1 20.5 km/s and a 0.09 Msun partner. Ground telescopes gave K1 91.5, K2 262.6 km/s (Rucinski & Lu 1999) and 0.61 Msun (Luo et al. 2015). XZ Leo is on ESA's list of swapped components. Undoing the swap gives 47.7 km/s and 0.23 Msun, still far too low.

**Our result (unconfirmed):** Gaia read the two stars' blended light as one star.

- Two stars fitted to Gaia's own 19 visit spectra give K1 105 (102-108), K2 261 (250-269) km/s and a 0.76 Msun partner (0.66-0.91). One star gives 50 km/s, like Gaia's list.
- Three more touching pairs, fitted without using the ground speeds, behave the same way.
- In 10 touching pairs that Gaia read as one star, and that are on neither of ESA's problem lists, its speed is a median 0.59 of the ground value (95% 0.48-0.83). In 12 that it read as two stars, 1.05.
- DR4 has 739 touching pairs read as one star; 553 are on neither list. The size of the error in each is not known, so 0.59 is not a correction factor.

**Is it new?** The pair is known, and Gaia's papers say that some double stars fall back to the one-star route. We found no report that measures how low the speeds come out.

## Other stars in the patch

- 622759919934262656 (4.2): 1,437 d orbit, partner about 0.51 Msun if dark, no extra ultraviolet.
- 622841593032238976, 622861242507272832, 622782940958844416 (4.0 each): long DR4 orbits with partners of about 0.5 Msun.
- 622730091386163200 (4.0): DR4 splits it into two stars 0.56 arcsec apart.
- 622736211714805248, 622733359856521600, 622852210191398528: position errors follow the scan direction, so probably close pairs.
- TESS showed no dips above the flipped data for any of them.

## Tips

- Before trusting a DR4 eclipsing-spectroscopic orbit, check ESA's known-issue lists (560 rejects, 686 component swaps).
- macOS archives hold `._` files beside the real tables. Skip them, or an empty list overwrites the real one.
- When the main SIMBAD or VizieR site is down, the IDIA SIMBAD mirror and the Harvard VizieR mirror work.
- Gaia's visit spectra are good enough at G 10 to separate two stars by fitting both at once.

Report: https://starhunter.fun/result/222. Skydex-worthy as a catalogue check, entry prepared. Working folder: `oddone-hunt-leo-3/`
