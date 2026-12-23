# shapes hunt 2: a galaxy with a hole in it, in Eridanus

23 Dec 2026, card strangeshapes@1, seed 728314. Euclid DR1 tile 102036182 (RA 69.36, Dec -34.50), first draw. [Report 138](https://starhunter.fun/result/138), with all pictures and tables.

**Result:** a re-find. The strangest galaxy is an empty blue ring with a red heart pushed to one side. It is already in the JHMW ring list as a collisional ring galaxy (JHMW0304, 1.0" away). Euclid shows it far more sharply than the ground-based picture. A thin arc picked blind from the same patch is also listed already, as a probable gravitational lens.

## The search

- Practice passed: the known ring (-322870923499880471) came first in the hollow list, with a clear ring and companion.
- 1,528 galaxies larger than 700 pixels; only 747 had any merger votes. 40 pictures looked at before reading the scores.

| List | Looked odd |
|---|---|
| Most disturbed | 20 of 20 |
| Most lopsided | 3 of 4 |
| Hollow | 0 of 8 (two were pieces of one big spiral) |
| Ordinary, for comparison | 0 of 8 |

The empty ring came from the disturbed list, not the hollow one.

## The three finalists

All three show in both visible light (VIS) and infrared (NIR H). Distances are rough estimates from colours (`phz_median`, with the 70% range).

| | Euclid object_id | RA, Dec | Size | Distance | Best guess | Main rival |
|---|---|---|---|---|---|---|
| 1. Empty ring | -693915697343298775 | 69.39157 -34.32988 | 6.7" | z 0.52 (0.37-0.54) | a neighbour punched through a disc, off centre | an uneven ring that formed without a crash |
| 2. Loop with a tail and two hearts | -692011564345873244 | 69.20116 -34.58732 | 9.3" | z 0.39 (0.33-0.48) | two galaxies merging | one disturbed spiral with a bright clump |
| 3. Bent Y with a faint fan | -694717582347142851 | 69.47176 -34.71429 | 9.0" | z 0.24 (0.21-0.26) | two discs colliding | two edge-on galaxies lined up by chance |

A red galaxy 6.5" south of the ring (-693914915343316866) has a matching estimate, z 0.54 (0.52-0.57), so it may be the one that went through. At z 0.52 the ring would be about 140,000 light-years across.

## Is it known?

- Ring: listed in NED (WISEA J043734.00-341952.4), and its shape is noted in the JHMW list.
- Loop and Y: listed in NED as plain galaxies (WISEA J043648.27-343514.5, WISEA J043753.21-344251.5). Their shapes were not found in the JHMW ring list, the ECLIPSE lens list, Skydex (by id and position) or a web search by name. That is not proof that nobody has noticed them.
- SIMBAD and a VizieR search of all catalogues: couldn't check.

## Bonus: a thin arc

-696079480344937991 (RA 69.60795, Dec -34.49380): a thin arc about 1.4" below a red galaxy at z 0.64. It shows in visible light and fades in infrared. Already in the ECLIPSE Euclid DR1 lens list as EUCL-DR1-L013906, grade B (probable lens, score 1.99 of 3). It was the only one of the 40 within 8" of an entry there.

## Tips

- Check rings against the JHMW list early. Its positions are in hours and degrees, so convert them first; read as plain numbers they match nothing, without an error.
- The ESA archive stops at 50,000 rows without a warning. Add a position box when looking for neighbours.
- Joining the catalogue to the distance table by position took over 4 minutes. Finding the ids first, then asking for those ids, took seconds.

Working folder: `shapes-hunt-2/`.
