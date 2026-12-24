# shapes hunt 10: two galaxies that look like a sad face, in Caelum

24 Dec 2026, card strangeshapes@5, seed 297603432. Euclid DR1 tile 102032671 (RA 70.75, Dec -37.5), the second draw: the first, tile 102158276, had no galaxies in the catalogue. [Report 212](https://starhunter.fun/result/212), with all pictures and tables.

**Result:** two bright hearts 2.2" apart, a bridge of light between them, a loop that curls down from the western heart and back under the eastern one, and a broad tail to the north. Best guess: two galaxies meeting. Rough distance only: redshift 0.33 to 0.40, or about 4 billion years of travel for the light.

## The search

- Practice passed: the known ring came first in the hollow list.
- 1,876 galaxies larger than 700 pixels. 40 pictures looked at before reading the scores. The artifact cut was skipped because its column is blank.

| List | Looked odd |
|---|---|
| Most disturbed | 20 of 20 |
| Hollow | 2 of 8 |
| Most lopsided | 2 of 4 (one other was a picture flaw) |
| Ordinary, for comparison | 1 of 8 |

## The three finalists

| | Euclid object_id | RA, Dec | Redshift | Best guess | Main rival |
|---|---|---|---|---|---|
| 1. Sad face: two hearts and a loop | -709637820373855931, -709645632373855642 | 70.96378 -37.38559 | 0.37 (0.33-0.40) and 0.40 (0.37-0.49) Euclid colours; 0.37 ± 0.07 and 0.37 ± 0.05 ground | two galaxies meeting | a chance line-up, one of them with a curled arm |
| 2. Fan with a long straight tail | -705821459374551428 | 70.58215 -37.45514 | 0.504, possible, from one clear line; 0.49 ± 0.07 ground | a galaxy after a close pass or merger | a thin edge-on galaxy behind it |
| 3. Ragged galaxy, long blue tail with knots | -709710477376788516, -709720062376774249 | 70.972 -37.677 | roughly 0.05 to 0.08, from colours | a small galaxy pulled out of shape | two small galaxies merging |

## Testing the first one

- **Two telescopes:** the loop's west and south-west sides and the northern tail stand at least 3.7 times above the sky noise in all four Euclid filters and in Legacy Surveys g, r, i and z. The faint south of the loop is weakest: 2.5 times in ground g, 3.4 in z, 5 to 17 in Euclid.
- **Size:** if both hearts are at redshift 0.38, they are about 12 kpc (38,000 light-years) apart as seen on the sky.
- **Colours:** the hearts have nearly the same colour. The loop is bluer than both.
- **Chance line-up:** any one big galaxy here has a 0.3% chance of another within 2.3". Over the whole tile, about 0.8 such pairs are expected by luck. So the pair alone proves nothing, and the continuous bridge and loop are the main evidence.
- **Spectra:** both hearts have public Euclid spectra, but neither shows clear lines. Made-up line lists fit as well 23% and 59% of the time.

**Skydex-worthy? Not yet.** Missing: one distance shared by both hearts. One slit or field spectrum of the pair would settle it.

## Is it known?

- Listed as WISEA J044351.41-372308.0. NED has it as a plain galaxy with no redshift.
- All 189 VizieR tables that cover the spot answered. 24 list it, with no measured redshift.
- Not in the JWST/Hubble ring list, the ECLIPSE lens list, or on Skydex. A web search by name found nothing.
- SIMBAD: couldn't check.

## Also in this patch

- Euclid -708171318372611760 (RA 70.81713, Dec -37.26118): a hooked spiral with a second galaxy and tail 4" away. Its Euclid spectrum gives a likely redshift of 0.416 ± 0.001: [S III] 0.953, He I 1.083 and Pa beta each show in several exposures, and none of 1,000 made-up line lists fits as well. The tallest peak in that spectrum, at 1.591 µm, matches no line. It is a flaw in one exposure. The second galaxy's distance is not measured.
- Euclid -709978273374491288: three hearts in an arch with two faint tails.
- Euclid -705704756374801552: an S-shaped galaxy strung to a bright one with several hearts.
- Euclid -704989903377203808: a bent galaxy with a tail reaching towards another.

## Can redshifts be read in bulk from these spectra?

No. A six-line search over 1,546 usable spectra of big galaxies found no more good matches than made-up line lists did (39 against 35 at score 7 or more). A single spectrum can still work, if it passes its own made-up-list test. Hunt 9's redshift was tested the same way and holds: none of 2,000 made-up lists scored as well.

## Tips

- Before trusting a redshift from weak lines, repeat the search with about 1,000 made-up line lists, spaced at least 100 Å apart. Lines closer than that count one bump twice.
- Then look at each exposure on its own. A flaw in one exposure can be the tallest peak in the combined spectrum.
