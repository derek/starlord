# ancient hunt 4: more stars that travel with a dormant black hole

1 Jan 2027, card ancientimmigrants@7, seed 312600643. [Report 250](https://starhunter.fun/result/250), with all pictures and tables.

**Result:** ED-2 is a known, very old star stream. The black hole Gaia BH3 travels in it. We found 102 stars farther away that seem to move with the stream, in two sky surveys. 87 of them are not in the member lists we could check, and about 8 of the 102 should be there by chance. They show that the stream's speed changes with distance from us. This is an unconfirmed signal.

## The test

Each star's full speed in space comes from its line-of-sight speed, its Gaia motion and a distance from its spectrum. We described the stream as one speed that changes steadily with place, then counted the stars that fit. Iron content was not used to choose them.

| Distance (kiloparsecs) | DESI stars on the stream | Expected |
|---|---|---|
| 1 to 2 | 20 | 0.3 |
| 2 to 3 | 18 | 0.4 |
| 3 to 4 | 14 | 0.7 |
| 4 to 5 | 7 | 1.1 |
| 5 to 6 | 4 | 1.7 |
| 6 to 8 | 4 | 2.8 |

So there are 59 stars at 1 to 5 kiloparsecs, where 2.6 are expected. 46 of them are not in the earlier lists. The trail fades beyond 5.

| Direction | Speed change per kiloparsec |
|---|---|
| outward from the Galaxy's centre | -6.3 +- 0.5 km/s along the direction of the Galaxy's spin |
| around the Galaxy | +5.1 +- 1.2 km/s |
| up and down | +3.8 +- 0.8 km/s |

## Checks

- **Second survey:** among SDSS stars that DESI did not observe, 43 match. Shifted copies of the stream catch 4 and 4, and the average control 5.2. 41 of the 43 are unlisted.
- **Iron:** the median is [Fe/H] -2.29, and 55 of 56 stars are below -1.8. Neighbouring stars have -1.72. That is what ED-2 should look like.
- **Gaia DR4 motions:** all 59 still match.
- **Distances:** the average Gaia DR4 parallax is 0.461 +- 0.006, against 0.469 expected. The SDSS stars come out about 6% closer than their spectra say.
- **The black hole:** the trend, followed back to the place of Gaia BH3, gives (-134, -282, -126) km/s. The black hole moves at (-131, -293, -114).
- **Other distances:** a second set of distances gives slopes of -7.3, +7.2 and +8.1. The signs hold, the sizes are less sure.
- **A simple simulated stream** gives an outward slope of -6.9, but its speeds are off by 8 to 11 km/s.

Weak spots: we saw the clump in the DESI data before writing down the test, so the SDSS stars are the clean check. The speed trend was fitted to the same DESI stars that we count. About 8 of the 102 are probably strangers, and we can't say which.

Brightest good example: Gaia DR3 841851458743736064, magnitude 16.7, -316.6 km/s, [Fe/H] -2.46.

## Is it new?

- The stream and its link to Gaia BH3 are known (Dodd and others 2023, Balbinot and others 2024).
- 13 of the DESI stars are in Kim and others 2025 and 2 in Dodd's list.
- We found no paper and no Skydex entry with the other stars or the speed trend. A 2026 paper (arXiv 2604.24874) says that fainter members are missing because they have no measured speeds.
- Skydex: entry `ed-2-stream-bh3-new-members-speed-gradient` prepared, with code and tables.

## The lead from hunt 3

Candidate 25 (RA 172 to 179, Dec +1 to +20) is not a narrow stream. Its fast stars belong to a broad group about 30 degrees wide that moves backwards and upwards: 33 stars against 9.5 expected, median [Fe/H] -1.50. It looks like the known Sequoia and Antaeus debris.

## The card

300 random iron-poor giants: 284 with a trusted distance, 20 set aside, 264 ranked, 86 backwards.

| Gaia DR3 | Score | Stays unusual in reruns (SPDist / SpecDis distance) |
|---|---|---|
| 2533878078682222848 | 88.8 | 97% / 94% |
| 1163003373398612864 | 85.3 | 63% / 80% |
| 4557702716227036672 | 84.5 | 34.5% / 35% |

The first star is a good one. It runs backwards, goes out to about 73 kiloparsecs, and a LAMOST spectrum agrees with DESI on its speed (-421 +- 12 km/s) and iron ([Fe/H] -1.51). It is in none of the lists we could check.

## Tips

- Look for tight clumps in full space speed among all DESI stars, not only the card's 300. Then fit a speed that changes with place, because a stream is not one speed.
- For SDSS stars, leave the distance free and ask whether any sensible distance fits. Run the same test on shifted copies of the stream.
- ESA's Gaia archive often answers "busy" (503). Waiting and trying again works.
- Next: clumps near the disc at (265, 65) and (90, -55), and one in the south at (160, -80).

Data: DESI DR1 (CC BY 4.0), SDSS, LAMOST and ESA's Gaia mission.
