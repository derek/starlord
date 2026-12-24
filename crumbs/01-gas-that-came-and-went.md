# crumbs hunt 1: rocky gas that came and went at a dead star

24 Dec 2026, card wdcrumbs@13. [Report 171](https://starhunter.fun/result/171), with all pictures and tables.

**Result:** a white dwarf, Gaia DR3 3097448053583557120, showed iron, calcium, silicon and oxygen gas in January 2022. The iron, silicon and oxygen are missing from spectra taken in 2004, 2005 and 2023. Unconfirmed signal: only one spectrum shows the gas. The best guess is debris from a small rocky body that broke up near the star.

**Practice:** Gaia DR3 908957092928687104, a known polluted white dwarf, passed. Calcium K is 4,198 ± 241 mÅ (17σ).

**The card's 20 stars:** no significant calcium. The highest was 3.2σ at the wrong speed; the limit was 4.3σ. Most are too faint to test.

## The star: Gaia DR3 3097448053583557120

WDJ080808.67+063815.49, 24,100 K, 298 pc, G 17.9, in Canis Minor.

| Date | Survey | Iron, mean of 3 lines (mÅ) | Calcium K (mÅ) |
|---|---|---|---|
| 16 Mar 2004 | SDSS | -4 ± 61 | 279 ± 118 |
| 13 Mar 2005 | SDSS | 11 ± 38 | 310 ± 80 |
| 22 Jan 2022 | DESI | 735 ± 63 | 1,220 ± 114 |
| 23 Jan 2023 | SDSS-V | 131 ± 215 | 85 ± 437 |
| 19 Feb 2023 | SDSS-V | 32 ± 49 | 356 ± 104 |
| 23 Nov 2023 | SDSS-V | -43 ± 94 | 143 ± 229 |

The iron change is 10.6σ. The steady 300 mÅ of calcium may be gas between the stars.

**Why it looks real**

- The lines sit at one speed (about +28 km/s) in three separate cameras: 11.7σ in blue, 7.4σ in red, 5.1σ in near-infrared.
- Raw counts, sky, calibration and the neighbouring fibres show no fault. The brightness and hydrogen lines match the other spectra, so it is the right star.
- Of 7,684 white dwarfs with both DESI and SDSS spectra, this one's calcium changed most.
- Three iron lines were searched for in 32,047 white dwarfs without strong helium lines. Two pass 7σ; at false wavelengths, none do. WD 1145+017, the best-known star with asteroid gas, tops the full list.
- The 2022 lines planted in the 2005 and February 2023 spectra come back at 21σ and 17σ.

**What is not settled**

- The whole signal is in one 1,155-second DESI exposure.
- ZTF shows no dimming, but has nothing between 22 November 2021 and 12 February 2022.

**Is it new?** The star is catalogued, and Swan et al. (2026) already typed it as having metals in DESI. No report of the gas lines or their change was found in the white dwarf papers searched, the Montreal database, VSX, OpenAlex, Zenodo or Skydex. Couldn't check: SIMBAD.

**Skydex-worthy:** yes, as a candidate.

## Worth following

**Gaia DR3 1792962822457594880** (WDJ214522.78+212955.94, 14,100 K, 199 pc) has similar iron lines (9.0σ) and calcium K of 1,181 ± 242 mÅ in its only DESI spectrum, from 7 July 2021. It is listed elsewhere as plain type DA. A second spectrum would show whether its gas is still there.

## Tips

- SPARCL refused connections. The DESI coadd files on the public AWS copy can be read one row at a time by byte range: 45,000 spectra in about six minutes.
- SDSS-V DR20 is out and has repeat spectra of many white dwarfs. It settled that the gas was gone. The files are at dr20.sdss.org, and SkyServer's DR20 table `spAll` finds them by position.
- `tsnr2_bgs` measures how deep an exposure is, not how bright the star is. Rank by blue signal-to-noise instead.
- Use vacuum wavelengths with DESI (calcium K is 3934.8 Å), and put the false test position on the blue side: 30 Å redward is close to a hydrogen line.
- In helium white dwarfs, helium lines near 4923 and 5017 Å look like iron. Check the 5169 Å line too.
