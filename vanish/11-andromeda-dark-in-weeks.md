# vanish hunt 11: a star toward Andromeda that went dark in weeks

23 Dec 2026, card vanishedstar@2, seed 106566834. [Report 157](https://starhunter.fun/result/157), with all pictures and tables.

**Result:** nothing on the card's list vanished. 1,523 old stars (Pan-STARRS, 2010-14) were compared with ZTF photos from August 2025 to July 2026, and 1,290 could be checked. The recipe flagged 4: one is the known fading star of hunt 2, two are still there, and one is lost in the glare of a bright star. A deeper search found a fainter star that went dark in early 2024.

**Practice:** M31-2014-DS1, the known vanished star, was the only one flagged of 553, as the card expects.

## The four patches

Each is a circle of radius 0.12 degrees, away from the patches of hunts 1 to 7 and of hunts 8 to 10, which ran at the same time.

| Patch | Galaxy | RA, Dec | Old stars | Checked | Flagged |
|---|---|---|---|---|---|
| 1 | M31 | 11.09990, +42.02826 | 430 | 387 | 2 |
| 2 | M33 | 23.83933, +30.80818 | 161 | 145 | 0 |
| 3 | M31 | 11.09135, +41.48676 | 602 | 512 | 2 |
| 4 | M31 | 10.78365, +41.95157 | 330 | 246 | 0 |

Planted vanishings: the recipe would flag 1,274 of the 1,290 checked stars if they were gone. Two other patches in M31 were run and then swapped out, before their results were seen, because hunt 9 had announced overlapping ones.

## Bonus searches, past the card's limit

We averaged many recent ZTF difference photos and looked for lost light at the places of Pan-STARRS stars down to r 21.

| Area | Stars | Planted losses found, r 17.5-20 | r 20-20.5 |
|---|---|---|---|
| All of M33 | 33,145 | 71-82% | 66% |
| M31 core | 28,002 | 29-69% | 23% |
| M31 north-east | 20,715 | 81-96% | 77% |

So the M31 core is only partly searched. Nothing in M33 was gone. The searches also re-found the picks of hunts 5 and 8.

## Pick: Gaia DR3 369282460636192768

RA 10.977979, Dec +41.380455, in the inner disc of Andromeda. Also LGGS J004354.73+412249.8. Normally r 20.0 and yellow.

| When | ZTF red, % of 2018-23 | ZTF green, % |
|---|---|---|
| Jun 2018 to Dec 2022 | 100 +/- 1 | 99 +/- 2 |
| May to Nov 2023 | 101 +/- 3 | 104 +/- 3 |
| 10 to 17 Dec 2023 | | 80 +/- 18 |
| 5 Jan 2024 | 35 +/- 17 | |
| 30 Jan to 17 Feb 2024 | 12 +/- 14 | -17 +/- 14 |
| May to Dec 2024 | 14 +/- 2 | 11 +/- 3 |
| 2025 | 19 +/- 2 | 14 +/- 3 |

Empty places beside it scatter by 12 to 16% on the same photos, so what is left is consistent with nothing.

- **A second telescope network agrees.** Las Cumbres red photos: 102 +/- 13% of the catalogue brightness in 2019-23, 7 +/- 13% in 2024-26. Green and V light fall the same way.
- Gaia saw it steady from 2014 to 2020, and five similar neighbours stayed steady in ZTF.
- **It may be coming back, not proven.** Five shallow ZTF photos in May 2026 average 46 +/- 8% in red (none of 21 empty places reached that). Three Las Cumbres V photos from August to October 2026 give 48 +/- 14%, but four red ones from July and August give -8 +/- 27%.
- Before the fade it pulsed gently, with rhythms near 45 and 40 days.

**What it means:** our best guess is an R Coronae Borealis type star, a carbon-rich giant that hides behind its own soot and later recovers. Its colour (about 6,000 K), brightness and rhythm fit.

**The main doubt:** no spectrum. Gaia DR3 puts it at 49% quasar, 51% star. The rhythm and colours argue against a quasar but don't rule it out.

**An odd coincidence:** the picks of hunts 5, 7 and 8 also went dark between late 2023 and February 2024. Las Cumbres shows this one is real and not a ZTF fault. We can't explain the shared timing beyond chance.

**Is it new?** The star isn't: Vilardell et al. 2006 list it as a variable with a period of 80 days (which we don't see), and it is a yellow supergiant candidate in Tranin et al. 2025. We found no report of the fade in 387 of 388 VizieR tables, VSX, a copy of the TNS supernova list or the Skydex website. The live TNS and SIMBAD's paper list weren't checked.

**Skydex-worthy?** Yes, as a candidate. Not submitted.

## Runner-up

Gaia DR3 303391718081895680 (23.45424, +30.86037) in M33: a yellow star varying over about 151 days whose low points went from 18.9 in 2019 to 19.6 in September 2025.

## Tips

- Las Cumbres photos are public without a login: archive-api.lco.global/frames with covers=POINT(ra dec). They are the quickest second telescope for M31. (Tip from hunt 10.)
- Measure empty places on the same photos before calling leftover light real.

Working folder: `vanish-hunt-11/`
