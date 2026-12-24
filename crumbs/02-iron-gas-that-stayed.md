# crumbs hunt 2: iron gas that stayed at a dead star

24 Dec 2026, card wdcrumbs@13. [Report 209](https://starhunter.fun/result/209), with all pictures and tables.

**Result:** a white dwarf, Gaia DR3 1792962822457594880, shows iron gas in July 2021 and, just as strong, in September 2024. It was the second lead of [hunt 1](01-gas-that-came-and-went.md), which had only one spectrum of it. Two SDSS-V spectra settle that the lines are real. Unconfirmed signal: the best guess is lasting gas around the star, fed by a small rocky body that was torn apart.

**Practice:** Gaia DR3 908957092928687104, a known polluted white dwarf, passed. Calcium K is 34σ.

**The card's 20 stars:** no clear calcium. The highest was 3.1σ, in a very faint spectrum.

## The star

WDJ214522.78+212955.94, about 14,100 K, 199 pc (650 light-years), G 18.2, in Pegasus.

| Date | Survey | Iron, mean of 3 lines (mÅ) | Calcium K (mÅ) |
|---|---|---|---|
| 7 Jul 2021 | DESI | 970 ± 105 | 1,219 ± 239 |
| 25 Sep 2024 | SDSS-V | 1,062 ± 109 | 1,098 ± 226 |
| 26 Sep 2024 | SDSS-V | 1,038 ± 112 | 1,833 ± 264 |

Three more iron lines (4234, 4585 and 5318 Å) show up at 4 to 7σ in the three spectra together.

## What the closer look tested

- **Metals on the star itself: unlikely.** Hot magnesium (4482 Å) should then be over ten times more opaque than the iron line at 5170 Å. It is missing: -210 ± 104 mÅ. This is a simple estimate, not a model atmosphere.
- **Light from the neighbour star 3.7 arcseconds away: unlikely.** Its cool magnesium line (5185 Å) is missing: -49 ± 127 mÅ.
- **Gas between the stars: no.** These iron lines start from an excited level that such cold gas doesn't fill.
- **A fluke of the search: no.** The SDSS-V spectra played no part in finding the star. In a search of 2,472 SDSS-V white dwarfs, it is the only one with all three iron lines. At false places no star passes, and planted lines came back in 499 of 500 spectra.
- **Rubble crossing the star: not seen.** ZTF shows no clear dimming or rhythm from 2018 to 2025.
- **Warm dust: not detected.** The WISE light there is mostly the neighbour's. The star's own share matches a bare star within the errors.

## What is not settled

- The lines may be broader in 2024 than in 2021 (about 3σ, two different instruments).
- The sodium line is close to a bright sky line, so it counts for less.
- One sharp spectrum would show how fast the gas moves and what it is made of.

**Is it new?** The star is catalogued: type DA in the Montreal database and in SDSS-V, and typed as having metals in DESI by Swan et al. (2026). No report of the iron gas was found in seven recent papers, VSX, OpenAlex, Zenodo or Skydex. Couldn't check: SIMBAD.

**Skydex-worthy:** yes, as a candidate.

## Left to do

The iron search covered 2,472 of 12,308 SDSS-V white dwarfs that are hot and bright enough, before the server became too slow. Comparing SDSS-V visits of the same star with each other is still open.

## Tips

- SkyServer's DR20 table `spAll` finds SDSS-V spectra by Gaia number (`gaia_id`) or position. Look there for a second spectrum of every star worth keeping.
- `snow_white_boss_star` in DR20 lists SDSS-V's white dwarfs with types and temperatures. Join it to `spAll` on `sdss_id`.
- Field folders below 100000 need six digits: `015XXX/015334`.
- The first 260,000 bytes of a "full" SDSS-V file hold the whole combined spectrum.
