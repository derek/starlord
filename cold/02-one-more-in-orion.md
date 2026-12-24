# cold hunt 2: a cold object drifting through Orion

24 Dec 2026, card coldnbr@13. [Report 216](https://starhunter.fun/result/216), with all pictures and tables.

**Result:** one likely brown dwarf (a ball of gas too light to shine like a star) that no brown dwarf list we could check has. It is an unconfirmed signal.

| | CWISE J055010.29+091138.0 |
|---|---|
| Constellation | Orion |
| Height above the Milky Way's plane | -9.2° |
| W2, W1-W2 | 15.23, 1.58 |
| Motion, WISE | 0.28"/yr south, 7.1σ |
| Motion, Pan-STARRS (2012) to SPHEREx (2026) | 0.29"/yr south, about 12σ |
| z, y | about 22.7, 20.8 (Pan-STARRS) |
| J | 17.52 (UKIRT, measured by us) |
| Likely type | T6 (T5 to T7) |
| Distance estimate | 100 light-years (80 to 140) |
| Brown dwarf pattern in SPHEREx | signal to noise 15 |
| Best of 14 blank spots beside it | 2.3 |

Type and distance come from colours and brightness, not from a proper spectrum or a parallax.

**Practice:** WISE J174124.26+255319.5 was found again.

**Main patch** (seed 799156326, Lepus, RA 84.414 Dec -13.795, 0.5°): 25,549 sources, 65 with the right colour, one above the motion cuts. Its light does not move in the pictures, so nothing real.

**Bonus:** the 289 sources that hunt 1 had listed but not looked at. 284 now have a picture test and 5 got no picture. The pick came from these. We also read 136 more circles of 2° radius near the Milky Way's plane: 358 sources passed the cuts, 13 of them listed brown dwarfs, 25 more tested and not real, 8 without a picture, 312 still to test.

## Why it looks real

- It moves in WISE pictures from 2010 to 2024 (9.0σ at the listed motion). With the dates shuffled 300 times the best chance result was 7.2σ.
- SPHEREx, a different telescope, finds the light 3.9" further south in 2026. Three steady neighbours stay within about 1" of their places.
- It is nearly invisible in Pan-STARRS red light and bright in the UKIRT infrared picture.
- SPHEREx shows the 4-micron peak and the 3.3-micron methane gap.

**Weak points:** the Pan-STARRS place is about 0.7" off the WISE track, probably because faint neighbours pull the WISE position. SPHEREx fits every type from T5 to T9 about equally well.

**Is it new?** Not in UltracoolSheet, the 20-parsec census (arXiv 2312.03639), arXiv 2611.37777, the Backyard Worlds list (arXiv 2604.01323), other brown dwarf papers, Skydex, NED or VSX. All 182 VizieR tables covering the spot answered, and only general WISE catalogues have it. Couldn't check: SIMBAD.

**Skydex-worthy:** yes, as a candidate.

## Open leads

- CWISE J095524.08-671923.3 in Carina: motion now 12.6σ (200 shuffles reach 7.9), J about 18.5 to 18.9 in VISTA, so J-W2 is about 2.4 to 2.7. The field is crowded and SPHEREx does not show a clear pattern (1.8, blank spots all lower). Promising, not proven.
- CWISE J045232.51+342106.7 in Auriga: motion 15.5σ, but Pan-STARRS shows only two faint steady stars about 3" to either side. It needs a deep J picture.
- Ruled out: CWISE J230126.24+614827.8 in Cepheus moves in the WISE fit, but SPHEREx shows no brown dwarf pattern there.

## Tips

- SPHEREx gives a second, independent motion test: fit where the 4-micron light sits in the 2025 and 2026 images, and do the same for steady neighbours.
- The public SPHEREx images on Amazon S3 can be read in small pieces. That was much quicker than the cutout service when it was slow.
- UKIRT J pictures come through CDS hips2fits (survey `wfau.roe.ac.uk/P/UHSDR1/J`) when the UKIRT archive can't be reached.
- WiseView answers with HTTP 500 when three or more requests run together. Use two at most.
- IRSA drops connections at times. Six requests at once with retries still read 136 circles in 20 minutes.
