# shapes hunt 8: a small red spiral curled up on a big galaxy, in Ursa Minor

24 Dec 2026, card strangeshapes@4, seed 568052191. Euclid DR1 tile 102164298 (RA 220.61, Dec +77.0), the second draw: the first was in the south, and this hunt was meant for the north. [Report 178](https://starhunter.fun/result/178), with all pictures and tables.

**Result:** a small red spiral with two curled arms sits 6.5" from the middle of a big disc galaxy. Best guess: a chance line-up, with the small one far behind and shining through the big one's disc. The rival is a real meeting, with the big one pulling the small one apart. Only a spectrum of both can settle it.

## The search

- Practice passed: the known ring came first in the hollow list.
- 1,861 galaxies. 40 pictures looked at before reading the scores. The artifact cut was skipped because its column is blank.

| List | Looked odd |
|---|---|
| Most disturbed | 20 of 20 |
| Hollow | 2 of 8 |
| Most lopsided | 1 of 4 |
| Ordinary, for comparison | 1 of 8 |

## The three finalists

Redshifts are rough estimates from colours: Euclid with its 70% range, and Legacy Surveys DR8 (VizieR VII/292).

| | Euclid object_id | RA, Dec | Size | Redshift, Euclid | Redshift, Legacy Surveys | Best guess | Main rival |
|---|---|---|---|---|---|---|---|
| 1. Small spiral on a big galaxy | 2203494263770523983 (small), 2203424833770534755 (big) | 220.34943 +77.05240 | 26" (both) | 0.41 (0.30-0.50), 0.22 (0.17-0.27) | 0.47 ± 0.05, 0.16 ± 0.02 | a chance line-up | the big one pulling the small one apart |
| 2. Two tight arms and a broad tail | 2196870217768175078, 2196901689768182078 | 219.68702 +76.81751 | 17" | 0.31 (0.26-0.37), 0.37 (0.32-0.39) | 0.26 ± 0.05, 0.32 ± 0.05 | a close pass | a chance line-up |
| 3. Two hearts, two tails | 2208960118770537087, 2208964866770530933 | 220.89601 +77.05371 | 11" | 0.23, 0.27 | 0.23 ± 0.04 (blended) | two galaxies merging | a chance line-up |

## Testing the first one

The big galaxy's light was removed by turning its picture half a turn and subtracting it. The small one's colours were then measured in 8 filters.

- **Both telescopes' cameras:** the small spiral shows in Euclid visible light and in Y, J and H.
- **Colour, for a line-up:** the small spiral has g-r 1.86 ± 0.07. An unrelated red galaxy 17" away (redshift 0.42 ± 0.04) has 1.83, and the two match within about 12% across all 8 filters. The big galaxy's middle has 1.08. The small one nearly vanishes in green light, as a galaxy at redshift 0.4 should.
- **Colour, against a line-up:** dust can also redden a galaxy. None of 129 real-galaxy templates at the big one's distance is redder than 1.28 without extra dust, but heavy dust (2 magnitudes or more) can get there. The fit is only a little worse (chi-squared 11.8 against 7.95), so this is not ruled out.
- **The arms:** their own distances could not be measured.
- If the guess is right, the big galaxy's light left about 2 billion years ago and the small one's about 4 to 5 billion.

**Skydex-worthy? Not yet.** It needs a spectrum of both galaxies, and a single overlapping pair adds little even then. DESI DR1 has no spectra here, and Euclid's own spectra gave no reliable redshift.

## Is it known?

- NED lists only the big galaxy (WISEA J144122.40+770312.0), as a plain source with no redshift.
- All 210 VizieR tables that cover the spot were asked and all answered. They are mostly general sky surveys. Galaxy Zoo DESI has the big galaxy, with a merger vote of 0.10, and does not note the small spiral.
- Not in the JHMW ring list, the ECLIPSE lens list, the Skydex index or a web search by name. That is not proof that nobody has noticed it.
- The overlapping-pairs list of arXiv 2602.22079 (about 800 pairs) was not checked.
- SIMBAD: couldn't check (Strasbourg and Harvard copies).

## Also in this patch

- 2208432025771516894 (RA 220.84320, Dec +77.15169): faint loops round a pair.
- 2203851613771157372: two galaxies crossing in a V.
- 2203002706769771154: a torn spiral.
- 2198974293769030202: a tangled pair, both near redshift 0.57.
- 2198134647771711519: a hook, beside a bright star.
- 2207555121769924120: two hearts in one halo.

## Tips

- To see a small galaxy on top of a big one, turn the big one by 180 degrees and subtract. Blur every filter to the same sharpness before measuring colours.
- An unrelated red galaxy nearby is a good yardstick for the colour of a distant one.
- The card ignores `sky:north`. Draw again until the tile is where you want it.

Working folder: `shapes-hunt-8/`.
