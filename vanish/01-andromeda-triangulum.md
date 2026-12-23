# vanish hunt 1: is any star missing from Andromeda or Triangulum?

23 Dec 2026, card vanishedstar@1, seed 102436584. [Report 143](https://starhunter.fun/result/143), with all pictures and tables.

**Result:** nothing vanished. All 1,222 stars on the old list (Pan-STARRS, 2010-14, magnitude 14 to 19.5) still show in ZTF photos from August 2025 to July 2026. The 35 stars brighter than magnitude 14 were not checked.

**Practice:** M31-2014-DS1, the known vanished star, was the only one flagged of 553, as the card expects.

## The four patches

Each is a circle of radius 0.12 degrees.

| Patch | Galaxy | RA, Dec | Old stars, 14 to 19.5 | Checked by the recipe | Left out as crowded | Flagged |
|---|---|---|---|---|---|---|
| 1 | M31 | 10.4708, +40.6216 | 301 | 285 | 16 | 2 |
| 2 | M33 | 23.1367, +30.4266 | 303 | 280 | 18 | 0 |
| 3 | M33 | 23.6804, +30.5325 | 400 | 336 | 52 | 0 |
| 4 | M33 | 23.3363, +30.9798 | 218 | 200 | 18 | 0 |

The other 17 stars, near a chip edge, had too few photos for the recipe. The extra fit below covered 14 with two or more photos and 3 with one; those 3 are at 93% or more of their old brightness.

## The two flagged stars

- **Gaia DR3 369147151989332352** (RA 10.5026, Dec +40.7371): still there. A bright star's trail runs beside it, so the new star list missed it on two of three nights. ZTF has it steady at red magnitude 18.8 from 2018 to 2025. Gaia sees it as slightly blurred, so it may be a small cluster or a blend. Gaia DR4 flags it as variable.
- **Gaia DR3 369147220706022144** (RA 10.4911, Dec +40.7403): still there, about 7 arcseconds from a magnitude 11 star. It shows on both new nights once the glare is subtracted.

VSX and the TESS planet list have neither. SIMBAD couldn't be checked.

## Extra tests

- **Crowded stars.** The recipe leaves out 104 stars with a close neighbour. We fitted each star and its neighbours together in the full ZTF frames. None is gone. The fit put 13 stars below 60% of their old brightness (including both flagged ones); all 13 are visible in the photos. The causes were bright trails, glare, glowing gas, a star listed twice, and one nearby star that had moved.
- **Planted vanishings.** We deleted each star's own entry from the new lists. The recipe flagged 1,078 of 1,101 (98%). In the crowded fit, 100 of 104 would drop below a third of their old brightness.

## Side notes

- Gaia DR3 369143819094119936 is a nearby star that moved about 2 arcseconds between the old and new photos (187 milliarcseconds a year).
- Two known variable giants swing by more than a magnitude and come back: Gaia DR3 369281597349134208 (M31, practice patch) and 303361855173402112 (M33, patch 3; 20.1 in red light in 2025, its faintest year since 2018). A single faint photo proves nothing.

**Skydex-worthy?** No: nothing found, and about 1,200 stars over 12 years is too few to say much about how often stars disappear quietly.

## Tips

- Look for ZTF photos at several points around a patch, not only its centre. In patches 2 and 3 the best five photos missed 54 and 59 stars near a chip edge.
- Full ZTF frames are about 40 MB each and took under a minute for nine. After that the fit takes about 2 seconds for everything, and cut-outs are instant. Fetching cut-outs one at a time took over two minutes for three stars.
- Fill or skip blank pixels before any smooth interpolation, or the whole cut-out goes blank.
- Set the picture stretch from the sky level and noise. A bright trail or neighbour otherwise hides the star you want to see.

Working folder: `vanish-hunt-1/`
