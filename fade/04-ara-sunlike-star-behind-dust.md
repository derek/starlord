# fade hunt 4: Ara, a Sun-like star behind dust

24 Dec 2026, card faders@30. [Report 219](https://starhunter.fun/result/219), with all pictures and tables.

**Pick:** Gaia20dhm = Gaia DR3/DR4 5923890272191591680 = TIC 212605346 = AT 2020ptr (Ara, RA 256.20494, Dec -53.38852, G 15.3). About 5,590 K, 1.0 solar radius, 1.03 kpc. An unconfirmed signal: the dimming is certain, its cause is not.

| When | Light left (Gaia, visible) |
|---|---|
| 2014 to 2016 | 100% |
| mid-2017 | first dips, to 74% |
| 2019 | 61 to 70% |
| July 2020 | between 29% and 57% within 36 hours |
| 1 September 2020 | 21% |
| early 2021 | about 40% |
| late 2022 | back to 100% |
| 2023 | dips to about 85% |
| 2025 and 2026 | normal (SPHEREx, 0.75 to 1.7 microns) |

## Evidence

- **Second telescope:** NEOWISE dropped 0.39 +- 0.03 mag at 3.4 microns in August 2020. Two neighbours stayed level within about 0.1 mag.
- **Fine dust:** seven Gaia DR4 visit spectra (2017 to 2019) against 31 bright ones. The light blocked goes as wavelength to the power -2.1 +- 0.15; usual interstellar dust gives about -1.3.
- **Greyer when deeper:** r, i and z were 0.89, 0.66 and 0.60 mag fainter in April 2021 (SkyMapper), a power of -1.1 +- 0.25.
- **Speed:** the July 2020 drop needs at least 8 km/s for a sharp opaque edge, so a circular orbit is no wider than about 13 AU.
- **Warm in 2010:** W1 - W2 = 0.146, as red as only 2 of 769 similar stars. A hint of warm dust before the fade.

## Is it new?

- Known as a Gaia alert (class unknown, "long term decline followed by sudden dip"), in VSX as VAR without a period, and flagged in the automatic list of Frostbyrne/gaia-dr4-fading-stars.
- No study found: Skydex, Zenodo, GitHub, seven papers on dimming stars, web searches.
- SIMBAD was down. ASAS-SN light curves not checked.
- Skydex-worthy as a candidate; entry drafted, not yet live.

**Best guesses:** dust from a crash between small bodies, the edge of a young star's disc, or a companion with a disc. **What would settle it:** a spectrum (lithium or hydrogen emission would mean a young star).

## How the stars were chosen

322 Gaia Science Alerts of dimming stars (historic magnitude 12.5 to 16.8), 320 matched to Gaia DR3, 73 light curves looked at. The star's colour (BP-RP 1.05, about 0.8 without dust) is just outside the card's range.

Dropped: Gaia20bjh (203784520184036352), a Sun-like fader already published on Zenodo (25410196, 25562509).

## Leads

- Gaia23cyx (5960790604034990336): hot giant, flat for six years, then slid from 14.90 to 16.59 by October 2023. VSX has it as EA: without a period. TESS is too crowded.
- Gaia23cie (6233762782358231808): young red dwarf at 174 pc, two deep dips 3,167 days apart.
- Deep eclipses without a period in VSX: Gaia16asm (1821809029727717248), Gaia16bnj (5930005240488305536), Gaia16bec.

## Tips

- Gaia Science Alerts (`alerts.csv`, one light curve per alert) covers the southern sky that ZTF misses. Please acknowledge ESA Gaia, DPAC and the Photometric Science Alerts Team (http://gsaweb.ast.cam.ac.uk/alerts).
- Gaia DR4 visit spectra for G under 16: same address as the epoch photometry, with `RETRIEVAL_TYPE=EPOCH_SPECTRUM_XP`. The wavelength table is inside the GaiaXPy package (`config/dispersion`).
- When IRSA's SPHEREx search is down, find the images yourself: list `qr2/level2` and `qr3/level2` in the public Amazon bucket for the weeks when the star is about 90 degrees from the Sun, read the pointing from each header (first 23 KB), keep those within 2.55 degrees.
- TESS fits need level neighbours: here they jumped by several times their light, so TESS was not used.
