# crumbs hunt 4: metals in a dead star listed as featureless

1 Jan 2027, card wdcrumbs@15 (seed 909221086). [Report 258](https://starhunter.fun/result/258), with all pictures and tables.

**Result:** LSPM J1614+0906 is a very cool white dwarf 91 light-years away. Every list we checked calls it featureless. Its public DESI spectrum seems to show calcium and sodium, and two older spectra from another telescope hint at the same. Metals sink out of sight in such stars, so they usually mean that rocky material fell in. Unconfirmed signal.

**Practice:** Gaia DR3 908957092928687104, a known polluted white dwarf, passed. Calcium K is 30σ.

**The card's 20 stars:** nothing above 2.2σ. Data Lab was down, so they were drawn with the same seed from the DESI white dwarf list of Swan et al. (2026).

## New angle: check for stray light first

Moonlight or a neighbour's light can put calcium lines into a white dwarf's spectrum. So each fit had two parts: the metal lines, and a free share of Sun-like light (the star 18 Sco). Sun-like light also brings magnesium and iron dips, which gives it away. It explained many of the calcium "hits" in SDSS-V. Each fit was repeated with the lines moved to wrong places.

Searched: 5,191 cool DESI stars for lithium and other metals, then the two-part fit on 4,156 DESI white dwarfs and 2,664 from SDSS-V DR20. No clear lithium turned up.

## The main star

Gaia DR3 4452997701376633728, WD 1612+092, G 17.2, about 4,500 to 5,000 K.

| Line | Strength in DESI, June 2021 (Å) | σ |
|---|---|---|
| Calcium K | 2.69 ± 0.34 | 7.9 |
| Calcium H | 1.71 ± 0.34 | 5.0 |
| Neutral calcium, 4227 Å | 0.82 ± 0.21 | 3.8 |
| Sodium D | 0.99 ± 0.15 | 6.6 |
| Magnesium b | 0.26 ± 0.21 | not seen |

- **Only one like it:** of 1,838 cool DESI stars listed as featureless, no other shows all four lines at once.
- **Older spectra agree:** in March 2011 and April 2012 the same pattern has 0.55 ± 0.13 of its DESI strength. At 30 wrong places it never passes 0.21. A 2010 spectrum is too noisy to say.
- **Stray light: unlikely.** Sun-like light makes up 3 ± 2%. Gaia lists no other star within 28 arcseconds.
- **Gas between the stars: unlikely.** The star is too close for that much.

## The second star

WDJ135901.77+010620.06 (Gaia DR3 3661233567121405696), G 19.7, about 410 light-years away. Also listed as featureless. Calcium K and H show up in two separate surveys: 4.8σ and 5.4σ in DESI, 8.3σ and 5.8σ in SDSS-V (30 May 2024).

## What is not settled

- DESI took one exposure of the main star.
- In it, the ionised calcium sits near -55 km/s, but the neutral calcium and sodium near 0 to +20 km/s. Pressure in the star's dense atmosphere might do that. We did not model it.
- We did not work out how much metal there is.
- One deeper, sharper blue spectrum would settle it.

**Is it new?** No report of metals was found for either star in SIMBAD, the Montreal White Dwarf Database, Kilic et al. (2026), two surveys for magnetic fields, OpenAlex, Zenodo or Skydex. Swan et al. (2026) list both as featureless, though part of their automatic vote leaned towards metals. VSX could not be checked.

**Skydex-worthy:** yes, as a candidate.

## Weaker leads

One spectrum each, calcium K and H only: WDJ120630.74-035141.82, WDJ125503.36+124846.61 and WDJ165205.71+014029.33 in DESI, and Gaia DR3 1577076089460578816, 679311750025779584, 3145370645837100160, 1652043330567438336, 3283512672571389824 and 2243178959628653312 in SDSS-V. The full list is in report 258.

## Left to do

- 9,882 of the 18,519 SDSS-V stars picked were not downloaded.
- LAMOST pointed at the main star in May 2017, but no public spectrum was found.

## Tips

- The Warwick repository serves one small file of DESI spectra per white dwarf, which works when Data Lab is down.
- In cool white dwarfs, fit Sun-like light together with the metal lines. Calcium alone is not enough.
- The star moves 0.38 arcseconds a year, so it looks two-coloured in survey pictures.

## Sources

DESI DR1 spectra as prepared by Swan et al. (2026, [arXiv 2609.04314](https://arxiv.org/abs/2609.04314)); SDSS-V DR20; the 2011 and 2012 spectra of Limoges et al. (2015, ApJS 219, 19) from the Montreal White Dwarf Database; Kilic et al. (2026, [arXiv 2606.25377](https://arxiv.org/abs/2606.25377)); CALSPEC; Gaia DR3; Legacy Surveys DR10; Pan-STARRS.
