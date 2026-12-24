# vanish hunt 17: 63,844 Magellanic Cloud stars compared, none missing

24 Dec 2026, card vanishedstar@2, deep run, seed 714198841. [Report 189](https://starhunter.fun/result/189), with all pictures and tables.

**Result:** no vanished star was found. In four patches of Andromeda and Triangulum, 2,049 of 2,397 old stars could be checked. 79 were flagged, and none was found gone. One is a known unstable giant that faded. An extra search compared 63,844 bright stars of the Magellanic Clouds: 14 looked over 90% fainter, and all 14 have an ordinary explanation.

**Practice:** M31-2014-DS1, the known vanished star, was the only one flagged of 553, as the card expects.

## The four patches

Each is a circle of radius 0.12 degrees. They are the first draws of the seed with at least 40% new sky (draws 6, 25, 33 and 84).

| Patch | Galaxy | RA, Dec | Old stars | Checked | Flagged |
|---|---|---|---|---|---|
| 1 | M31 | 10.34815, +40.41589 | 255 | 241 | 0 |
| 2 | M31 | 11.26718, +41.86689 | 551 | 482 | 1 |
| 3 | M31, core | 10.66419, +41.35458 | 944 | 782 | 76 |
| 4 | M33 | 23.46449, +30.87392 | 647 | 544 | 2 |

- Not checked: 49 were magnitude 14 or brighter, 271 were too close to another star, and 28 had fewer than two usable new photos.
- Planted vanishings: the recipe would flag 1,919 of the 2,049 if they were gone.
- Patch 3 covers the bright core. The 12 brightest flagged spots show no clear single star even in the old photo, only glow and dust, so they count as "couldn't check". The other 64 were skipped.
- Patch 4: 23.47782 +30.81212 and 23.47219 +30.76429 are both still there.

## The star that faded: known

Gaia DR3 375299533725244544 (RA 11.36087, Dec +41.83505), also LGGS J004526.62+415006.3. The variable star list VSX has it as a luminous blue variable, a heavy and unstable giant. [Hunt 4](04-andromeda-hidden-supergiant.md) noted it too.

| When | Source | Green (g or V) | Red (r or R) |
|---|---|---|---|
| about 1990 | Magnier 1992 | 16.31 | 16.02 |
| 2000 to 2002 | LGGS | 17.16 | 16.84 |
| late 2009 | Pan-STARRS | | 17.11 |
| 2011 to 2013 | Pan-STARRS | 16.5 | 16.2 to 16.3 |
| 2018 | ZTF | 17.53 | 17.37 |
| early 2022 | ZTF | 16.64 | 16.37 |
| 2024 to 2025 | ZTF | 18.0 | 17.7 to 17.9 |

- The three newest photos (August 2025 to January 2026) put it 1.6 to 1.7 magnitudes below the 2010-14 average, about red magnitude 18.0. That is the faintest value in this table.
- The filters differ a little between telescopes, so small steps are not real.

## Extra search: the Magellanic Clouds

- **Old list:** Massey 2002 (VizieR II/236), photos of 1999 to 2001, to about magnitude 18. It covers parts of both Clouds.
- **New list:** Gaia DR3 (2014 to 2017), adding up all Gaia light within 5 arcseconds of each old place.
- **Counted:** the 63,844 stars with at least two old measurements (34,080 in the Large Cloud, 29,764 in the Small Cloud).
- **Sensitivity:** for 41,182 of them, a lost star would surely be noticed. The others have neighbours that would hide part of the loss. Among 495 bright red stars, the kind that may collapse quietly, it is 476.

What the 14 suspects are:

| How many | What | Why it looked missing |
|---|---|---|
| 9 | soft objects: star clusters or far galaxies | Gaia leaves out or splits soft light; SkyMapper or older surveys still see them |
| 2 | nearby stars that moved | they slid 5 to 11 arcseconds; found again from Gaia's motions |
| 1 | glowing gas with young stars | still magnitude 12.4 in SkyMapper |
| 1 | listed eclipsing pair | still magnitude 17.2 in SkyMapper |
| 1 | error in the old list | impossible colours; plates of 1989 and photos of 1996-99 already give today's brightness |

- Another 268 entries looked missing but were in only one old photo. Two of them are nearby stars that moved. The rest may be flaws in that photo and count as "couldn't check".
- Smaller fades: 155 single stars in the Large Cloud looked 40% or more fainter. For 113 of the 123 with a DENIS infrared measurement from the 1990s, that matches today's within 0.3 magnitudes, so the old list was too bright there, probably from blended neighbours.

## Tips

- Gaia leaves out soft objects. Check SkyMapper or 2MASS before calling a star gone.
- Move Gaia's fast stars back to the old photo's date first.
- A third star list from the same years quickly sorts real fades from list errors.
- SIMBAD, VizieR in Strasbourg and the Gaia archive in Spain did not answer. The VizieR copy at Harvard and NOIRLab's Data Lab did.
- NEOWISE and the Transient Name Server were not checked.
