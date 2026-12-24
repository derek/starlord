# vanish hunt 18: none missing, and a dim star that was bright in 1998

24 Dec 2026, card vanishedstar@2, deep run, seed 292042194. [Report 193](https://starhunter.fun/result/193), with all pictures and tables.

**Result:** no vanished star was found. In four patches of Andromeda and Triangulum, 1,182 of 1,687 old stars could be checked. Five were flagged, and all five are still there. An extra search of the whole sky turned up one unlisted star that was at least 75 times brighter on one night in 1998. It is an unconfirmed signal, probably a dwarf nova.

**Practice:** M31-2014-DS1, the known vanished star, was the only one flagged of 553, as the card expects.

## The four patches

Each is a circle of radius 0.12 degrees. They are draws 60, 72, 81 and 131 of the seed, the first with enough new sky.

| Patch | Galaxy | RA, Dec | Old stars | Checked | Flagged |
|---|---|---|---|---|---|
| 1 | M31 | 10.11049, +41.40181 | 269 | 247 | 0 |
| 2 | M31 | 11.63767, +42.36679 | 334 | 72 | 0 |
| 3 | M31 | 11.73844, +41.72139 | 317 | 256 | 1 |
| 4 | M33 | 23.25860, +30.47779 | 767 | 607 | 4 |

- Planted vanishings: the recipe would flag 1,157 of the 1,182 if they were gone.
- Patch 2 lost most of its stars to a gap between camera chips.
- The one real fade is a known Mira star in M33, M33SSS J01325315+3035154 (Gaia DR3 303287913017977344). It swings between red magnitude 18.9 and 21.4. ZTF gives a period of 635 days (628 to 642); older papers give 693 and 813.

## Extra search: lights of 1997 to 2001 that are missing today

- **Old list:** 2MASS, 91.4 million clean stars brighter than J 14.5, over the whole sky.
- **New lists:** Gaia DR4 and AllWISE, then unWISE photos.
- **Left at the end:** 131 lights.

| How many | What |
|---|---|
| 95 | stars that moved, found again by winding Gaia's motions back |
| 8 | asteroids that were passing by, among them 2 Pallas and 1866 Sisyphus |
| 10 | known outbursts, among them novae V4444 Sgr, V4633 Sgr and V382 Vel and the black hole KV UMa |
| 10 | variable stars, or stars that are still there |
| 7 | not settled: three without a clear match, four in crowded fields |
| 1 | unlisted: the star below |

The search re-found every known outburst within 0.26 arcseconds in the fainter half, which is a good control.

## The star that was bright in 1998

Gaia DR4 4047944622800035584 = 2MASS J18260465-3007358, in Sagittarius (RA 276.51914, Dec -30.12685).

| When | Source | Brightness |
|---|---|---|
| July 1958, July 1980, May 1992 | sky survey plates | not bright |
| 1 August 1998 | 2MASS | J 14.01, H 13.88, Ks 13.88 |
| April 2010 | VISTA (VVV) | J 18.70, together with a neighbour |
| 2010 to 2014 | Pan-STARRS | r 19.6, not bright in any photo looked at |
| 2014 to 2019 | Gaia DR4, 44 visits | G 19.55 to 20.05 |

- **Is it the same star?** Today it is 1.16 arcseconds from the 1998 light. Wound back with its own motion it lands 0.07 arcseconds away. Two close neighbours stay 0.9 and 1.0 arcseconds off.
- **Distance:** about 940 light years (850 to 1,040), from Gaia's parallax.
- **Best guess:** a dwarf nova, a dead star that pulls gas from a small companion and flares now and then. If it flares only once in decades, it may be the rare WZ Sge type.
- **Not an asteroid:** NASA's asteroid lookup lists none there, and the match with the star's 1998 place would be a strange accident.
- **New?** No report in 174 VizieR tables, VSX, supernova lists or Skydex. The list of white dwarf candidates has it, as an ordinary one. SIMBAD, ASAS-SN, ATLAS and OGLE were not checked.
- **Weak points:** one telescope, one night, no spectrum. The 2010 reading includes a neighbour's light, so 75 times is a floor.

A Skydex entry is ready as a candidate.

## Tips

- data.lsdb.io serves all of 2MASS, Gaia DR4 and AllWISE as small files, so a whole-sky comparison takes minutes.
- Most lights that seem to vanish are fast stars or asteroids. Wind back Gaia's motions first, then ask JPL's small-body lookup, one question at a time.
- Check the position of a faint match in a crowded field: the 2010 entry turned out to sit between two stars.
- SIMBAD, VizieR in Strasbourg, IRSA and the Gaia archive in Spain did not answer. The VizieR copy at Harvard did.
