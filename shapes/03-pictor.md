# shapes hunt 3: a galaxy bent into a bow tie, in Pictor

23 Dec 2026, card strangeshapes@3, seed 530917446. Euclid DR1 tile 102025553 (RA 79.96, Dec -44.00), first draw. [Report 146](https://starhunter.fun/result/146), with all pictures and tables.

**Result:** a red galaxy with a pinched, bow-tie middle and four faint wings. The best guess is two galaxies merging. The galaxy is listed as a plain source; no mention of its shape turned up in the lists that answered, which is not proof that nobody has noticed it. Its distance is disputed (see below).

## The search

- Practice passed: the known ring (-322870923499880471) came first in the hollow list.
- 1,549 galaxies larger than 700 pixels; 787 had merger votes. 40 pictures looked at before reading the scores. The artifact cut was skipped because its column is blank.

| List | Looked odd |
|---|---|
| Most disturbed | 20 of 20 |
| Hollow | 1 of 8 (a Z-shaped middle) |
| Most lopsided | 0 of 4 (three were bright-star flaws) |
| Ordinary, for comparison | 1 of 8 |

## The three finalists

All three show in visible light (VIS), infrared (NIR H) and the Legacy Surveys DR10 picture from the ground. Redshifts are rough estimates from colours.

| | Euclid object_id | RA, Dec | Size | Redshift, Euclid | Redshift, Legacy Surveys DR8 | Best guess | Main rival |
|---|---|---|---|---|---|---|---|
| 1. Bow tie | -797092633438926957 | 79.70926 -43.89270 | 14" | 0.23 (0.18-0.32) | 0.23 ± 0.05 | two galaxies merging | one edge-on galaxy with an X-shaped middle and a warped disc |
| 2. Bridge and tail | -796252791442197791 (red), -796266157442195440 (blue) | 79.62528 -44.21978 | 12" | 0.40, 0.37 | 0.48 ± 0.10, 0.42 ± 0.10 | a close pass or merger | a chance line-up |
| 3. Bent arm | -800326092438104870 | 80.03261 -43.81049 | 18" with part of the neighbour | 0.24, neighbour 0.33 | 0.20 ± 0.02, neighbour 0.36 ± 0.06 | a one-armed galaxy in front of an unrelated, farther one | a real bridge |

At redshift 0.23 the bow tie is about 170,000 light-years end to end.

## Trying to break the bow tie

- **Wings:** all four show in six pictures from three cameras (Euclid VIS, Y, H; ground g, r, z), at 5 to 36 times the scatter of random blank-sky spots. They are bluer than the middle.
- **Distance:** Euclid's spectrum software prefers redshift 0.92 (reliability 0.58 out of 1) from a single bump near 12,637 Å. The bump is strong in one of four exposures, weak in a second and absent in the other two, and no second line supports it. It may be stray light. Both colour estimates say 0.23. The exact distance is open.
- **Blue neighbour 7" north:** similar rough redshift (0.20), so it may or may not be involved.

**Skydex-worthy? Not yet.** A sharp spectrum would settle the distance and show whether this is two galaxies or one.

## Is it known?

- NED: 1 and 2 are listed as plain sources (WISEA J051850.21-435333.5, WISEA J051830.07-441311.3), no redshifts. Nothing within 5" of 3. The practice ring came back, so NED was working.
- Shapes not found in the JHMW ring list, Skydex (full copy) or a web search by name. The ECLIPSE lens list was not searched.
- SIMBAD: couldn't check.

## Also in this patch

- -802038187438660922 (RA 80.20382, Dec -43.86609): two hearts and two long tails. Its infrared picture is blank here, so it could not pass the two-colour check.
- -800930264440604793 (RA 80.09303, Dec -44.06048): a galaxy with a Z-shaped middle.

## Tips

- The Legacy Surveys photo-z (VizieR VII/292) is a quick second distance. It backed the bow tie's and exposed a chance line-up.
- Check a line in Euclid's spectra exposure by exposure (`DITH1D` tables). A real line should be in all of them.

Working folder: `shapes-hunt-3/`.
