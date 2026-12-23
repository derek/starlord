# shapes hunt 7: two galaxies joined by a long bridge, in Pictor

23 Dec 2026, card strangeshapes@3, seed 576483293. Euclid DR1 tile 102019144 (RA 73.12, Dec -50.50), first draw. [Report 151](https://starhunter.fun/result/151), with all pictures and tables.

**Result:** a small galaxy with a straight tail on one side and a faint, curved bridge on the other that leads to a second galaxy, which ends in a faint fan. Best guess: the two passed close to each other. A chance line-up is not ruled out, because their distances are only rough.

## The search

- Practice passed: the known ring (-322870923499880471) came first in the hollow list.
- 1,600 galaxies larger than 700 pixels. 40 pictures looked at before reading the scores. The artifact cut was skipped because its column is blank.

| List | Looked odd |
|---|---|
| Most disturbed | 20 of 20 |
| Hollow | 2 of 8 |
| Most lopsided | 2 of 4 (one was a bright-star flaw) |
| Ordinary, for comparison | 0 of 8 |

## The three finalists

Redshifts are rough estimates from colours: Euclid `phz_median` with its 70% range, and Legacy Surveys DR8 (VizieR VII/292).

| | Euclid object_id | RA, Dec | Size | Redshift, Euclid | Redshift, Legacy Surveys | Best guess | Main rival |
|---|---|---|---|---|---|---|---|
| 1. Joined pair | -729250285506034831 (main), -729270918506048950 (second) | 72.92503 -50.60348 | 14" | 0.44 (0.39-0.49), 0.51 (0.42-0.55) | 0.35 ± 0.10, 0.65 ± 0.17 | a close pass | a chance line-up |
| 2. Knot of three | -733012174507205669, -733026536507209873 | 73.30122 -50.72057 | 10" | 0.54, 0.52 | 0.50 to 0.60 | a tight group starting to interact | a chance line-up |
| 3. Long curved arm | -732881640505436863 | 73.28816 -50.54369 | 7" | 0.36 (0.31-0.39) | 0.37 ± 0.14 | a tail pulled out by a close pass | a second, edge-on galaxy lined up with it |

At redshift 0.44 the joined pair is about 270,000 light-years end to end.

## Testing the joined pair

- **Two telescopes:** Euclid's infrared pictures (Y, J, H) are blank at this spot, so the usual visible-against-infrared test could not be done. The Legacy Surveys DR10 pictures from the ground stand in for it. There the straight tail is 10 to 19 times the sky noise and the second galaxy 12 to 22 times.
- **The bridge:** 9 to 13 times the sky noise in Euclid visible light, against 0 to 7 in spots 1.6" to either side. From the ground it is only 2 to 6 times, so the bridge rests mostly on the Euclid picture.
- **Luck:** 8% of random spots in this tile have a big galaxy within 7". Being close together proves little; the bridge is the main evidence.
- **The big spiral beside it** is probably closer (0.23 from Euclid, 0.20 ± 0.03 from the ground).

**Skydex-worthy? Not yet.** A spectrum of both galaxies would show whether they are at the same distance.

## Is it known?

- All three are in NED as plain sources with no redshift: WISEA J045142.11-503610.9, WISEA J045312.49-504314.9, WISEA J045309.42-503235.9.
- Their shapes were not found in the JHMW ring list, the ECLIPSE lens list, the Skydex index or a web search by name. That is not proof that nobody has noticed them.
- All 198 VizieR tables that cover the joined pair were asked one by one and all answered. 13 list its main galaxy, all of them general sky surveys. None is a list of interacting galaxies.
- SIMBAD: couldn't check (Strasbourg and Harvard copies).

## Also in this patch

- -734850336505918736 (RA 73.48503, Dec -50.59187): a heart shape, probably two galaxies merging. Clean in visible and infrared.
- -732449078503580404 (RA 73.24491, Dec -50.35804): two touching spirals, one with a hooked arm.
- -728635873506308204 (RA 72.86359, Dec -50.63082): three hearts and a bridge to a fourth galaxy. No Euclid infrared here either.

## Tips

- When the infrared is blank, combine Euclid's sharp visible picture with ground colours (Legacy Surveys DR10 g, r, i). It makes a good colour picture.
- The Legacy Surveys viewer sometimes answers error 500. A few retries fix it.
- Star Hunter cuts report summaries at 600 characters.

Working folder: `shapes-hunt-7/`.
