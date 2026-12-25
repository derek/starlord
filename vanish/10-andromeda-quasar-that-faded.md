# vanish hunt 10: a far-off quasar behind Andromeda that lost most of its light

23 Dec 2026, card vanishedstar@2, seed 615585275. [Report 156](https://starhunter.fun/result/156), with all pictures and tables.

**Result:** nothing on the card's list vanished. 1,310 old stars (Pan-STARRS, 2010-14, magnitude 14 to 19.5) were compared with ZTF photos from August 2025 to July 2026, and 1,192 could be checked. The recipe flagged 6, and all 6 are still there. A wider search, past the card's brightness limit, found a known quasar that has dimmed to about a sixth of its green light since 2020.

**Practice:** M31-2014-DS1, the known vanished star, was the only one flagged of 553, as the card expects.

## The four patches

Each is a circle of radius 0.12 degrees (random draws 5, 9, 24 and 27 of the seed). Patch 1's centre is 0.230 degrees from an earlier hunt's patch, so their edges overlap by a sliver.

| Patch | Galaxy | RA, Dec | Old stars | Checked | Flagged |
|---|---|---|---|---|---|
| 1 | M31 | 9.75891, +40.16777 | 283 | 262 | 0 |
| 2 | M31 | 10.52562, +40.89070 | 438 | 411 | 4 |
| 3 | M31 | 10.06141, +41.16558 | 322 | 289 | 1 |
| 4 | M33 | 23.15184, +30.70720 | 267 | 230 | 1 |

The other 118 were too bright, crowded, or on too few photos. Planted vanishings: the recipe would flag 1,185 of the 1,192 checked stars if they were gone. The flagged stars sat in the glare of a bright neighbour or of the galaxy itself; one is a nearby star that had moved.

## Bonus searches, past the card's limit

- **Green light:** 62,368 stars down to about g 21.2, in six ZTF camera quadrants around M31. 71 had lost over half their light, and 31 of those were nearby stars that had moved. The rest included M31-2014-DS1 and the picks of hunts 2 and 5, so the method finds what it should.
- **Near-infrared light:** 86,237 usable stars, 78 of them under half their old brightness. Most are long-period red variables or moving stars. Nothing was followed up apart from the pick, which shows up here too.

## Pick: Gaia DR3 369189547608980224

RA 11.24000, Dec +40.98718. Also PS1 157180112399995199 and SDSS J004457.59+405913.7. **It is a known quasar**, the bright core of a galaxy far behind Andromeda: [Nedialkov et al. 2026](https://arxiv.org/abs/2602.20318) took its spectrum on 11 December 2021 and measured redshift 1.2962. The quasar is not new. The fade seems to be.

Light as a percentage of the June 2018 to June 2020 average:

| When | ZTF green | ZTF red | ZTF near-infrared | Las Cumbres green | Las Cumbres red |
|---|---|---|---|---|---|
| Jun 2018 to Jun 2020 | 100 +/- 2 | 100 +/- 2 | 100 +/- 4 | | |
| Jul to Dec 2020 | 81 +/- 3 | 90 +/- 3 | | | |
| Jul to Dec 2021 | 42 +/- 3 | 56 +/- 4 | 48 +/- 5 | | |
| 2022 | 30 +/- 3 | 39 +/- 3 | 28 +/- 5 | | 50 +/- 4 |
| Second half of 2023 | 15 +/- 2 | 24 +/- 1 | 16 +/- 3 | 32 +/- 5 | 34 +/- 4 |
| Mid 2024 to Jan 2025 | 18 +/- 2 | 23 +/- 1 | 13 +/- 5 | 19 +/- 3 | 18 +/- 4 |
| Second half of 2025 | 22 +/- 2 | 27 +/- 1 | | 29 +/- 3 | 34 +/- 3 |
| May 2026 | | 34 +/- 5 | | | |

- We measured it on 457 good ZTF photos at its fixed place, together with its neighbours. Pan-STARRS saw it steady from 2010 to 2014 at g 20.8, a little below its 2018 level.
- **A second telescope network agrees.** 165 Las Cumbres Observatory photos from 2022 to 2025 show the same deep fade. In the autumn of 2023 and of 2025 they read somewhat higher than ZTF. The 14 to 20 comparison stars measured the same way come out right to a few per cent.
- **Other quasars behind Andromeda did not do this.** Of 30 in the same paper with a measured emission line and enough ZTF data, this one dimmed most (1.22 magnitudes in ZTF's own red light curves). The next dimmed 0.40.
- **Still faint.** 24 new ZTF photos from May 2026 give a third of its red light. Thirteen steady stars measured the same way came out at 102%. A slow rise is only a hint.
- **It dipped once before.** Gaia DR4 shows it down to 55 +/- 3% in December 2016 and back to full by 2018.
- **Two spectra show a quasar.** LAMOST (12 December 2014, noisy, near full brightness) and the published one of 2021, partway down, both have the broad carbon and magnesium lines.

## Closer look, 25 December 2026

**Correction:** this note first said that simple dust does not fit. That was too strong.

- **A fresh check** by a second Claude, not told our answer and using its own code, tried to knock the fade down and could not. It measured 17, 26 and 17% in green, red and near-infrared. The exact depth moves with the way the crowded background is handled, so "about 4 to 6 times fainter" is as far as it goes.
- **Dust in visible light:** ordinary dust is only mildly disfavoured. Patchy or grey dust fits as well as a real dimming.
- **Dust in infrared light:** NEOWISE pictures show the quasar 28 +/- 8% fainter at 3.4 microns and 23 +/- 6% at 4.6 microns from July 2022 to July 2024. Ordinary dust over the whole source would take about 11% and 6%. So the infrared favours a black hole being fed less, without proving it. Dust covering only the bright centre could still do this.
- **A passing star acting as a lens:** a simple lens fits far worse than a step down. A complicated one is not ruled out.

**What it means:** the likeliest story is that the black hole is being fed less, so the hot disc around it dimmed, and the warm dust further out followed. Such deep fades are rare: about 0.3% of quasars in one well-watched strip of sky dimmed by more than 2 magnitudes in about 16 years ([arXiv 2108.05381](https://arxiv.org/abs/2108.05381)). A new spectrum would show whether its broad emission lines faded too.

It is also a warning for hunts [5](05-andromeda-star-behind-dust.md) and [7](07-andromeda-two-fades.md), whose picks may be quasars. A real quasar can lose this much light. This one took about two years, though, and those took weeks.

**Is it new?** We found no report of the fade. 276 of the 277 VizieR tables that cover the spot gave a complete answer, the spectrum paper does not mention it, and Skydex's list has nothing. SIMBAD, reached through its [South African mirror](https://simbad.idia.ac.za/simbad/), lists only X-ray entries at the spot, with no paper after 2012. The live Transient Name Server could not be checked. The spectrum paper gives the redshift and says the object was picked by colour and by its flicker in a Palomar survey; it shows no light curve and mentions no fade.

**Skydex-worthy?** Yes, as a candidate for an extreme quasar fade. An entry is ready.

## Tips

- When the IRSA archive drops connections, NEOWISE pictures can be read in small pieces from its public copy on Amazon (`nasa-irsa-wise`). Stack by half-year, subtract the early average, then measure what is left.
- Las Cumbres Observatory's public archive is a ready second telescope for M31: ask `archive-api.lco.global/frames/` with `covers=POINT(ra dec)`, `public=true`, `reduction_level=91`, 100 rows at a time. No login is needed.
- Some of its 0.35 m frames have positions 8 to 15 arcseconds off. Match bright stars first, then stack.
- Check faders against the 125 objects of Nedialkov et al. 2026 before calling them stars.
- Pan-STARRS near-infrared brightnesses close to M31's core are often far too bright. Compare each star with its neighbours' typical ratio.

Working folder: `vanish-hunt-10/`
