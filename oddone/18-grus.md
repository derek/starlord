# oddone hunt 18: Grus

23 Dec 2026, card oddone@40, seed 389670262. Patch RA 342.133 Dec -53.388 (b -55.3), 225 Gaia stars.

**Pick:** the second, Gaia DR3 6507290832613407104 / TIC 161266892 (4.0): fast-moving, blue and varying. The first, 6506460563895716480 (5.5), is a known 0.524 d eclipsing pair that Gaia DR4 splits into two stars 0.66 arcsec apart, so it has at least three stars.

**Is it new?** No. It is in VSX (SSS_J224708.5-531222) and in Gaia DR3 and DR4 as an eclipsing pair, P 0.50445 d. SIMBAD couldn't be checked.

**Our estimates (a model, not confirmed by speed measurements):** a two-star model fitted to TESS and Gaia brightness, with the Gaia DR4 distance (2,360 pc).

| | Hot star | Cool star |
|---|---|---|
| Mass (Msun) | 1.25 (0.98-1.60) | 0.28 (0.20-0.40) |
| Radius (Rsun) | 1.35 (1.25-1.47) | 0.80 (0.71-0.90) |
| Temperature (K) | 7,750 (assumed from Gaia) | 5,160 |

The cool star fills its Roche lobe and is far bigger and hotter than an ordinary star of its mass. The likely story is that it is a stripped core that fed the hot star, which makes the hot one a blue straggler. That would explain a blue star on an old halo orbit (2.9 to 30 kpc from the galaxy's centre, eccentricity 0.83).

**Timing:** P 0.50444999(4) d, T0 BJD 2457918.41743. Harvard plates (DASCH, 365 measurements, 1893-1952) show the eclipses on the same clock. Any period change is between -0.23 and +0.36 ms per year (95%).

**Not shown:** an orbital speed swing in 49 Gaia DR4 RVS spectra. 10% of shuffled tries did as well. The model predicts about 55 km/s, so a few spectra from a larger telescope would test it.

**TESS:** own photometry from full-frame cutouts, 6 sectors, 2.38x flipped. No fake dips planted.

## Tips

- DASCH plates can time an eclipsing star over a century, even at G 14.7.
- Gaia DR4 epoch photometry gave HTTP 500. The DR3 epochs are at VizieR, I/355/epphot.
- A TESScut cutout can come back blank (sector 68 here), so look at the pixels.

Report: https://starhunter.fun/result/135. Skydex: no entry with the star's ids in its web list. Nothing submitted. Working folder: `oddone-hunt-grus/` (`hunt_code.py`)
