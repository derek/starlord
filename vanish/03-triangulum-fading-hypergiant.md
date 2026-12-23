# vanish hunt 3: a rare giant star in Triangulum at half its old brightness

23 Dec 2026, card vanishedstar@1, seed 539936394. [Report 148](https://starhunter.fun/result/148), with all pictures and tables.

**Result:** nothing vanished. 2,165 old stars (Pan-STARRS, 2010-14, magnitude 14 to 19.5) were compared with ZTF photos from August 2025 to July 2026. The recipe flagged 61 and we looked at all of them: 59 still there, 1 couldn't be checked in the glare of a bright star, and 1 was a mistake in the old list.

**Practice:** M31-2014-DS1, the known vanished star, was the only one flagged of 553, as the card expects.

## The four patches

Each is a circle of radius 0.12 degrees.

| Patch | Galaxy | RA, Dec | Old stars | Checked | Crowded, left out | Too few photos | Too bright | Flagged |
|---|---|---|---|---|---|---|---|---|
| 1 | M31 | 10.2632, +40.5374 | 443 | 383 | 42 | 0 | 18 | 1 |
| 2 | M33 | 23.5672, +30.7268 | 1,693 | 1,082 | 599 | 0 | 12 | 48 |
| 3 | M31 | 10.6245, +41.7312 | 372 | 325 | 7 | 27 | 13 | 1 |
| 4 | M31 | 10.7627, +41.0984 | 482 | 375 | 24 | 59 | 24 | 11 |

The checked numbers include 189 stars near chip edges that needed photos beyond the best five.

Planted vanishings: with each star's own entry deleted from the new lists, the recipe would flag 2,103 of 2,165 (97%).

We also measured 2,906 stars, crowded ones included, directly on the photos from both surveys. The 43 with a new fit under 55% of the old one, or a fit that failed, were looked at by eye too, and one was truly fainter: the pick below. Near the galaxy centres many listed "stars" are clumps of glowing light, so "still there" often means the light looks the same then and now.

## Pick: Gaia DR3 303387418821579648 (known star)

RA 23.49173, Dec +30.76106, in Triangulum. It is also LGGS J013358.05+304539.9, a [yellow hypergiant candidate](https://arxiv.org/abs/1612.06853) and one of the brightest kinds of star. The recipe did not flag it, because it is 0.75 magnitudes fainter and the limit is 1.2.

| When | Red light | Yellow-green light (V) |
|---|---|---|
| 2010 | 16.02 (Pan-STARRS) | |
| 2012 | 16.23 (Pan-STARRS) | 16.32 |
| 2014 | 16.44 (Pan-STARRS) | 16.44 |
| 2018 | 16.61 (ZTF) | 16.70 |
| 2021 | 16.76 (ZTF) | 16.83 |
| 2024 | 16.83 (ZTF) | 16.92 |
| 2025-26 | 16.87 (ZTF) | 17.02 |

The V numbers are from the public UIS Barber Observatory table.

- Measured the same way on Pan-STARRS and 2026 ZTF photos, the star gives 49 to 51% of its old light. Of 94 nearby stars of similar brightness, half are within 5% of no change.
- Blue light fades more slowly than yellow-green, so the star has become slightly bluer. Ordinary dust would make it redder.
- Gaia sees no sideways motion, so it is not a nearby star.
- NEOWISE infrared readings are blended with neighbours and can't show whether dust plays a part.

**What it may be:** hypergiants change their brightness and temperature over decades. A new spectrum would show what changed.

**Is it new?** The star is known, and a 2017 paper describes an earlier dimming around the year 2000. We found no paper on the fade since 2010, but the public Barber Observatory table shows it. SIMBAD couldn't be checked.

**Skydex-worthy?** Not yet. It needs a full search of papers and a new spectrum. Nothing has been submitted.

## The star that never was

PS1 158030107596362190 (RA 10.75954, Dec +41.69292) is listed at magnitude 18.1 and is not there now. It never was that bright. Two bad readings 16 minutes apart on 26 Oct 2012 pulled the average up. The other readings show a faint red star near magnitude 22.

## Also seen

A dot of about magnitude 18.3 in the bulge of Andromeda on 21 Sep 2025, missing in August 2025 and January 2026. It matches a possible nova already reported on 16 Sep 2025, [PNV J00424264+4111245](http://www.cbat.eps.harvard.edu/unconf/followups/J00424264+4111245.html).

## Tips

- Measure Pan-STARRS stacks and ZTF photos the same way and compare those. List brightness misleads in crowded or glowing places.
- Before believing a vanished star, read its single Pan-STARRS measurements (`dr2/detection.csv`). Two bad ones can fake a bright star.
- The recipe's 1.2 magnitude limit misses slow faders. Sort the measured ratios as well.
- If the IRSA table service hangs for NEOWISE, IRSA's older Gator service may still answer.

Working folder: `vanish-hunt-3/`
