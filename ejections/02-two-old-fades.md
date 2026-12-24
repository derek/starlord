# ejections hunt 2: a blue giant that lost half its light twice

24 Dec 2026, Skydex hunt "Episodic mass ejections in massive stars", Milky Way only. [Report 175](https://starhunter.fun/result/175), with all pictures and tables.

**Result:** two unconfirmed signals on Harvard's glass plates (DASCH DR7).

- HD 54786, the blue star behind the X-ray transient MAXI J0709-159, faded suddenly by 0.8 mag in early 1930 and again in spring 1946.
- IRAS 12515-6241, a luminous red star, sank slowly by 1 mag from 1933 to 1942.

## The search

- 3,874 class I, Wolf-Rayet and luminous blue variable stars: 2,985 new ones from Skiff's list of spectral types, plus the 889 of hunt 1. 3,213 had usable histories (about 93,000 star-years).
- Two rules: 0.5 mag fainter over 150 days, or over 500 days. Then count how many cameras agree.

| Test | Result |
|---|---|
| Known events | found without help: rho Cas in 1946, VY CMa, V383 Sco, Nova Aquilae 1918 |
| 574 ordinary stars | 0 fades |
| Planted fades, 0.85 mag and about 110 days | 28% found |
| Planted fades, 1 mag and 170 days | 40% found |
| Planted fades, 1 mag and 4.3 years | 54% found |

Few planted fades are found between 1950 and 1979 (at most 17% in a decade).

## Pick: HD 54786 (LY CMa)

Gaia DR3 2935943990338336000, RA 107.404083, Dec -16.096333, type B1/2Ib with emission lines.

| Fade | Dates | Depth | 44 neighbours |
|---|---|---|---|
| First | end of 1929 to March 1930, slow return by 1932 | 0.82 mag, 11 nights | scatter 0.06 mag |
| Second | March to April 1946, normal by late 1946 | 0.83 mag, 8 nights | scatter 0.06 mag |

- Four cameras show the first fade and six the second. One of the four had been left out by our own quality cut, so it is an independent check.
- Not a clock: 16.2 years, or any fraction of it, needs a fade near late 1913. About 25 plates show none.
- Losing its bright gas disc is not enough: it sank 0.3 to 0.4 mag below its steady faint level of 1962-84 and 2000-04.
- Our own plate measurements are rough (0.15 to 0.4 mag). They show the 1930 fade clearly and the 1946 one only weakly.

**Not proven:** gas thrown off and passing in front is possible, but no colour or spectrum exists from either fade.

## Second object: IRAS 12515-6241

Gaia DR3 5863019556117407744, the lead left by hunt 1.

- Fitted depth 0.99 mag (0.7 to 1.2), lowest 1937.6, 4.3 years wide at half depth. About 0.5 mag faint in 1904-09 too.
- 26 equally red neighbours stayed steady, and 60 plates measured again agree.
- Its Gaia spectrum leaves too little blue light for a hidden hot partner to matter (0.1 to 0.4 mag at most).
- Slow changes of the star itself are possible: Tang et al. 2010 found K giants that do this on the same plates.

## Third lead

IRAS 02462+6212: 0.5 mag fainter in 1927-28 on four cameras, 11 neighbours steady. Not followed up.

## Couldn't check

SIMBAD, ASAS-SN, NEOWISE, and KWS (under maintenance).

## Tips

- DASCH refuses more than about 10 requests at a time.
- `cutout` always gives a picture 20 arcmin wide at 1.44 arcsec per pixel. For bright stars, fetch four more around the star to get enough comparison stars, and fit magnitudes star by star: simple apertures saturate.
- Plates dropped by a quality flag can serve as an independent check afterwards.
- Gaia DR4 visit-by-visit brightness downloads work if DATA_STRUCTURE is left out.
- Test red stars against equally red neighbours.

Working folder: ejections-hunt-2.
