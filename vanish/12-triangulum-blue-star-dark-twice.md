# vanish hunt 12: a hot blue star that went dark twice

23 to 24 Dec 2026, card vanishedstar@2, seed 577215664. [Report 164](https://starhunter.fun/result/164), with all pictures and tables.

**Result:** nothing on the card's list vanished. 1,503 old stars (Pan-STARRS, 2010-14) in four patches of Andromeda were compared with ZTF photos from August 2025 to June 2026, and 859 could be checked. The recipe flagged 2, and both are still there. A deeper search found a hot blue star in Triangulum that went almost fully dark in 2024 and again in 2025, and is bright now.

**Practice:** M31-2014-DS1, the known vanished star, was the only one flagged of 553, as the card expects.

## The four patches

Each is a circle of radius 0.12 degrees in M31.

| Patch | RA, Dec | Old stars | Checked | Flagged |
|---|---|---|---|---|
| 1 | 11.75347, +42.34117 | 334 | 34 | 0 |
| 2 | 10.45808, +41.42405 | 396 | 330 | 0 |
| 3 | 9.82437, +40.36407 | 357 | 114 | 0 |
| 4 | 10.99585, +41.68176 | 416 | 381 | 2 |

Patches 1 and 3 fall partly in gaps between ZTF's camera chips, so most of their stars had too few photos. Planted vanishings: the recipe would flag 851 of the 859 checked stars if they were gone.

## Bonus search, past the card's limit

We ran through 107,139 red light curves from ZTF's bulk files, on fields 1735 and 1693 (Andromeda, including parts of the chip gaps) and 1648 (Triangulum), looking for stars that lost light after 2023. It re-found the picks of hunts 5 and 7, and gave this hunt's pick. A look at near-infrared photos found nothing convincing.

## Pick: Gaia DR3 303366704192868352

RA 23.565429, Dec +30.575842, in Triangulum (M33). Also LGGS J013415.72+303433.2. V 20.06, B-V -0.18: a hot, blue, massive star, judging by its colours.

From the ground it blends with a small gas cloud 0.6 arcseconds away and a red star 1.3 arcseconds away. Together they give 34% of the green light and 40% of the red, measured on sharp CFHT photos with places from Hubble. The table has their share taken out.

| When | ZTF green, star alone | ZTF red | Las Cumbres green | Las Cumbres red |
|---|---|---|---|---|
| 2018 to 2023 | 99 +/- 1% | 97 +/- 1% | 99 +/- 2% | 95 +/- 5% |
| late Jun to late Oct 2024 | 12 +/- 2% | 5 +/- 7% | 9 +/- 8% | -8 +/- 10% |
| Dec 2024 | 79 +/- 4% | 86 +/- 6% | 71 +/- 5% | 78 +/- 9% |
| mid Aug to mid Oct 2025 | 7 +/- 8% | 9 +/- 8% | 17 +/- 6% | 5 +/- 9% |
| Dec 2025 | | | 58 +/- 5% | 25 +/- 16% |
| Sep to Nov 2026 | | | 103 +/- 4% | 113 +/- 9% |

The errors leave out the uncertainty of the neighbours' share, which could move every dark value by several percent.

- **It is this star, not a neighbour.** The green light lost in 2025 sat within 0.1 +/- 0.1 arcseconds of the star. What was left sat on the gas cloud.
- **No earlier dips found.** CFHT (2003-05 and 2020), Pan-STARRS (2010-14), 64 Gaia visits (2015-19) and Hubble (1998, 2007, 2017) all show it at normal brightness.
- The first fade began gently in the winter of 2023-24. The bulk light curves have a gap from late February to late June 2024; the closer look below fills it.

**What it means:** we don't know. Ultraviolet, green and red all nearly vanished, so the star did not simply cool, but the colours can't tell dust from a solid screen. Our best guess is something passing in front, such as a dusty disc round a companion or thick clumps from the star itself. ASASSN-24fw, a star in our own galaxy, had a similar dip: eight months long and the same in every colour ([arXiv 2507.03080](https://arxiv.org/abs/2507.03080)).

## A closer look, 24 Dec 2026

We asked whether the star itself changed or something passed in front of it, and looked for older dark spells.

**Stronger now**

- **A third telescope saw it.** NASA's Swift shows the ultraviolet went dark too: 5 +/- 5% left on 9 to 17 June 2024, and 19 +/- 6% from 15 October to 6 November 2025 (mean of three filters, star alone). It was normal in every Swift year from 2007 to 2019.
- **The star did not just cool.** A cooling star would keep or gain visible light. Here everything fell.
- **No older dark spell.** 37 scanned Tautenburg plates from 1963 to 1996, in seven seasons, match the star at normal light. The full stack is at least 3.8 sigma away from a star at a tenth of its light. Three CFHT photos from 2001-02 are normal too, within a scale error of 7 to 23%.
- **Any strict repeat shorter than 6.4 years is ruled out.**

**A blind repeat** (same day)

A fresh check re-measured the raw photos with its own code, without being told what we had found.

- It found the same two fades: 9 +/- 6% (green) left in May to October 2024, 10 +/- 9% in June to November 2025, and 101 +/- 7% in August to November 2026. None of 40 comparison stars faded as much.
- **It took back one claim.** We first wrote that the light was lost evenly in all colours, which would point to something opaque. The repeat finds no preference between even dimming and ordinary dust, so we no longer claim it. Dust in Triangulum also doesn't follow the Milky Way's pattern.
- Safe to say: at least three quarters of the star's light was lost each time. The exact depth depends on how much light the neighbours give.
- Las Cumbres V photos show the star still bright on 2 and 3 December 2026.

**New about the shape** (103 more ZTF photos)

- First spell: 64 +/- 5% in early February 2024, dark by late May or June, then back from about 15% to 82% between late October and early December 2024.
- Second spell: 57 +/- 9% (green) and 40 +/- 12% (red) in December 2025, 67 +/- 12% (red) in May and June 2026, full light by September 2026. So it ended much more slowly.

**Still open**

- No spectrum, so a shell thrown off by the star is not excluded.
- On the plates, a spell at half light could hide. Short spells between photos could have been missed.
- Old infrared surveys are too blurred for this crowded spot. JWST programme 9622 has planned infrared pictures that cover it, not yet taken on 24 December 2026.
- The live TNS refused us, so only a copy of its list was checked. SIMBAD's main site was offline, but its copy in South Africa answered on 24 December 2026: the star isn't listed there by name, and nothing is listed within 9 arcseconds. We also searched NED, Gaia's alert list, Astronomer's Telegrams, arXiv, OpenAlex and four recent papers on Triangulum's hot stars. None reports these fades.

**The main doubt:** no spectrum. A change in the star itself is not excluded.

**No proven rhythm.** The two dark spells are about 1.2 years apart, but the older data rule out a strict repeat (see the closer look).

**Is it new?** The star isn't: it is in several catalogues, and Gaia DR4 flags it as variable. Hartman et al. 2006 list a variable 0.86 arcseconds away; our CFHT measurements from the same years show no dark spell. Hunt 6's own bonus table had this star at 49% of its light, but nobody followed it up. We found no report of the dark spells in 429 of 430 VizieR tables, VSX, ALeRCE or Skydex. SIMBAD has no entry for the star. The live TNS was not checked.

**Runner-up:** Gaia DR3 382249757177400064 (RA 8.28658, Dec +42.04831), a listed quasar candidate that faded from r 20.0 to 21.7 between 2021 and 2025.

## Tips for the next hunt

- When IRSA's photo search is down, ZTF's bulk light-curve files still work: `irsa.ipac.caltech.edu/data/ZTF/lc/lc_dr24/`. They list only photos where the star was seen, so also count how often its neighbours were seen.
- Fields 1735, 1693 and 1648 fill the chip gaps of the main fields.
- Hubble cut-outs for crowded spots: the Hubble Legacy Archive's `fitscut.cgi` gives JPEG pictures.
- Swift's telescope covers most of M33 and is a fast ultraviolet check. Subtract a dark picture from a normal one and fit the star's shape; simple circles go wrong where the background is uneven.
- Old plates: APPLAUSE serves Tautenburg scans of M33. Blur a modern photo to the plate's sharpness to learn what the star should look like before calling it bright or faint.
