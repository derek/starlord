# ancient hunt 3: a hard-to-find stretch of the Sagittarius stream, clocked

1 Jan 2027, card ancientimmigrants@7, seed 617119455. [Report 245](https://starhunter.fun/result/245), with all pictures and tables.

**Result:** 101 stars below the Milky Way's disc share one run of speeds where about 9 are expected. They move like an old loop of the Sagittarius stream, the stars pulled off a small neighbour galaxy. A second telescope shows the same run with other stars. They move 73 to 93 km/s faster than the leading model says. The loop itself was reported in 2021. Its nearest stretch and these speeds look new. This is an unconfirmed signal.

## How we got there

A paper from 16 December 2026 (Via Machinae, arXiv 2612.27468) proposed new star streams without measured speeds. We looked up speeds in DESI DR1 for 13 of them.

- **Candidate 48** (RA 54 to 70, Dec about -5): 7 of 17 stars move at +227 to +269 km/s, against a predicted +116 to +129. They belong to a much larger group that matches the older leading wrap of the Sagittarius stream. So candidate 48 is probably at least partly a piece of Sagittarius.
- **Candidate 25** (RA 172 to 179, Dec +1 to +20): 7 of 20 stars move at +340 to +402 km/s, backwards around the Galaxy, against a predicted +82 to +194. Not followed up. A lead.
- No other candidate showed a shared speed.

## The test

Stars were picked by the sky motion that the simulations of Vasiliev and others (2021, Zenodo 4300977) predict, without looking at speed. The comparison stars lie in the same area and move differently.

| Stars with the predicted motion | On one run of speeds | Expected |
|---|---|---|
| DESI, RA 40 to 75 | 101 of 151 | 9.2 |
| DESI, RA 55 to 75 | 48 of 56 | 6.2 |
| SDSS, stars not in DESI | 22 of 49 | 1.9 |

The run: +214 +- 17 km/s at RA 55, rising 21 +- 11 km/s per 10 degrees, with a spread of 42 km/s. Another 66 stars continue it at RA 25 to 40, which makes 167.

| Part | Faster than the model with the Large Magellanic Cloud | Against the model without it |
|---|---|---|
| RA 25 to 40 | 37 +- 5 km/s | -35 +- 6 |
| RA 40 to 55 | 73 +- 5 km/s | +5 +- 5 |
| RA 55 to 75 | 93 +- 5 km/s | +26 +- 5 |

- **Distance:** 8 to 9 kiloparsecs from spectra, 10.1 +- 1.2 from Gaia DR4 parallaxes.
- **Gaia DR4 motions:** 158 of the 167 stars still match.
- **Iron:** median [Fe/H] -1.75, against -1.41 for neighbours.

Weak spots: we noticed the group at candidate 48 before choosing by motion, so the SDSS stars are the clean test. Peñarrubia and Petersen found speeds lower than the model near RA 30, and we find higher ones. That is not explained. The models were fitted to the younger stream.

## Is it new?

- The older wrap is known: Peñarrubia and Petersen 2021 (arXiv 2106.11984) near RA 30, and Ramos and others 2022 (2112.02105), who searched for the rest "without success".
- No published speeds found for RA 40 to 75, and nothing on Skydex.
- Skydex: entry `sagittarius-old-leading-wrap-desi-speeds` prepared, with code and tables.

## The card

300 random iron-poor giants: 281 with a trusted distance, 16 set aside, 265 ranked, 112 backwards.

| Gaia DR3 | Score | Backwards in 200 reruns | Stays above the top-5% line (SPDist / SpecDis distance) |
|---|---|---|---|
| 1584263764474186752 | 86.0 | 64% | 46.5% / 19.5% |
| 1464524890921443200 | 85.0 | 49% | 14.5% / 4.5% |
| 3895677964746068096 | 83.7 | 51% | 59.5% / 89% |

None stays clearly unusual.

## Tips

- To test a group, choose by the motion a model predicts, never by speed, and compare speeds with neighbours. Counting stars that orbit in the stream's plane proves little, because sky motion alone gives most of that excess.
- SDSS speeds: join `sppParams` with `SpecObjAll` on `specobjid`, then reach Gaia through `gaiadr3.sdssdr13_best_neighbour` in lists of 100.
- Next: candidate 25, and the same test farther along the old wrap when DESI's next release comes.
