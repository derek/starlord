# shapes hunt 4: two galaxies joined in a giant S, in Eridanus

23 Dec 2026, card strangeshapes@3, seed 643892975. Euclid DR1 tile 102032659 (RA 63.23, Dec -37.50), first draw. [Report 145](https://starhunter.fun/result/145), with all pictures and tables.

**Result:** a spiral with a long curled tail runs into a second galaxy that has a faint fan of light above it, so the two make one S. The best guess is a close pass. No exact distances exist, so a chance line-up is not ruled out. The galaxy is listed as a plain source; nobody noting its shape turned up in the lists that answered, which is not proof that nobody has.

## The search

- Practice passed: the known ring (-322870923499880471) came first in the hollow list, with a clear ring and companion.
- 1,484 galaxies larger than 700 pixels; 724 had merger votes. 40 pictures looked at before reading the scores. The artifact cut was skipped because its column is blank.

| List | Looked odd |
|---|---|
| Most disturbed | 19 of 20 |
| Most lopsided | 2 of 4 |
| Hollow | 0 of 8 (one was a spiral behind star spikes) |
| Ordinary, for comparison | 2 of 8 (a one-armed galaxy and a neat ring) |

## The three finalists

All three show in visible light (VIS), infrared (NIR H) and the Legacy Surveys DR10 picture from the ground. Distances are rough estimates from colours; Euclid's come with their 70% range.

| | Euclid object_id | RA, Dec | Size | Distance, Euclid | Distance, Legacy Surveys DR8 | Best guess | Main rival |
|---|---|---|---|---|---|---|---|
| 1. Joined S | -629631123374226861 (west), -629644075374229554 (east, the spiral) | 62.96311 -37.42269 | about 9", centres 3.8" apart | z 0.45 (0.33-0.52), 0.27 (0.22-0.33) | 0.36 ± 0.07, 0.41 ± 0.13 | a close pass, early in a merger | a chance line-up |
| 2. Chain crossing a bar | -633463079374450838 (chain), -633462742374462345 (bar) | 63.34631 -37.44508 | about 10" | z 0.42 (0.23-0.46), 0.45 (0.37-0.51) | 0.54 ± 0.08, 0.44 ± 0.07 | two edge-on discs in a close pass | two edge-on galaxies crossing by chance |
| 3. Four hearts in one cloud | -631267417375594078 (blue spiral), -631259815375586936 (red hearts) | 63.12674 -37.55941 | about 12" with the plume | z 0.30 (0.28-0.35), 0.37 (0.19-0.49) | 0.34 ± 0.05, 0.41 ± 0.13 | a small group merging | the blue spiral lies in front of or behind the red ones |

At z 0.4 the S would be about 160,000 light-years long as seen on the sky, and its two centres about 70,000 light-years apart.

## Trying to break them

- **Chance pairs.** The tile has 35 pairs of big galaxies within 4" of each other. After shuffling the positions 200 times the average is 17 (at most 28). So about half of such close pairs could be luck, and closeness alone proves nothing. The case for a real encounter rests on the bent shapes.
- **The join in the S.** Its faintest point is 46 times the noise in visible light. That is only about 1.2 times what the far sides of the two galaxies would add up to (1.15 times in infrared), so simple overlap could explain most of it.
- **The join in the chain** is no brighter than overlap would give. This leaves the chance line-up open for number 2, although a faint tail continues beyond the bar.
- **The three red hearts** are wider (0.21" to 0.27") than six stars measured the same way (0.12" to 0.16"), so they are galaxy centres and not foreground stars.
- **Exact distances:** none. Euclid's own spectra gave only low-reliability guesses. The red hearts have a guess of z 0.330, close to the rough estimates, with a reliability of 0.23 out of 1, which is too low to use.

**Skydex-worthy? Not yet.** A spectrum of both galaxies in the S would show whether they really touch.

## Is it known?

- NED: 1 and 3 are listed as plain sources (WISEA J041151.36-372522.1, WISEA J041230.39-373333.5), no redshifts. Nothing within 5" of 2. The practice ring came back, so NED was working.
- Shapes not found in the JHMW ring list, the ECLIPSE lens list, Skydex (by id) or a web search by name.
- SIMBAD: couldn't check.

## Tips

- Shuffle the positions of the big galaxies to see how many close pairs a tile gives by luck.
- SIMBAD's address now answers with an error page (404) for every position, the practice ring included: treat it as "couldn't check".
- Euclid redshifts from spectra are in `dr1.spectro_z_spe_galaxy_candidates_wide_survey`. Look at `spe_z_rel`: a high `spe_z_prob` can sit beside a reliability near zero.
- All the look-ups for six galaxies took 17 seconds when run side by side.

Working folder: `shapes-hunt-4/`.
