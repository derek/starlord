# erupt hunt 14: a star hidden by dust that flared up in early 2026

24 Dec 2026, card eruptingstar@1, seed 708735904. [Report 205](https://starhunter.fun/result/205), with all pictures and tables.

**Result:** one unconfirmed signal, from a bonus search. SPHEREx J180312.96-232805.4 in Sagittarius became about 300 times brighter at 4 to 5 µm between 10 September 2025 and 20 March 2026. It is probably a nova hidden by dust. It was still bright when last seen, on 22 September 2026. We found no report of it.

**What was different:** the card's data end in 2024, when the NEOWISE telescope was switched off. This hunt looked for stars that lit up after that. It compared the newest public SPHEREx pictures with what the last WISE survey predicts.

**Practice:** the search found three known outbursts by itself: Nova Sct 2026 No. 2, the symbiotic star DDE 175 and TCP J19145161+0800063.

## The count

| Bonus search | |
|---|---|
| SPHEREx pictures (3.8 to 4.4 µm, May to November 2026) | 538 |
| Spots over 2.3 times brighter than predicted | 35,883 |
| Left after removing flaws and ordinary stars, and seen again in a second look | 920 |
| Bright in one picture only (flaws or moving objects) | 49 |
| Steady through 2025 and 2026 (probably ordinary stars the older lists miss) | 829 |
| Changed by more than 1.8 times, not examined further | 25 |
| Known outbursts found again | 3 |
| Picked | 1 |

The rest are old variable stars and the leads below. By the card's own rule (2014 against 2024) the 12 patches hold 493,671 stars, and 24 of them brightened.

| Patch centre (RA, Dec) | Stars | Brightened |
|---|---|---|
| 297.3673, +28.3712 | 53575 | 1 |
| 283.6076, +4.5324 | 57219 | 1 |
| 287.1467, +9.3439 | 76381 | 4 |
| 299.1475, +29.5396 | 54340 | 2 |
| 314.4059, +42.0891 | 21395 | 0 |
| 86.2912, +24.6360 | 6682 | 1 |
| 314.2814, +47.7542 | 25911 | 0 |
| 201.3799, -61.8336 | 85868 | 9 |
| 271.7280, -23.1383 | 76800 | 2 |
| 86.2525, +26.2161 | 7567 | 0 |
| 8.0663, +61.8195 | 13128 | 3 |
| 2.5420, +62.1230 | 14805 | 1 |

## Pick: SPHEREx J180312.96-232805.4

RA 270.80401, Dec -23.46816 (named here by its position).

| When | Pictures | 4 to 5 µm, median (mJy) |
|---|---|---|
| 24 August to 10 September 2025 | 108 | 7, a blend of faint neighbours |
| 20 March to 1 April 2026 | 106 | 2123 |
| 25 August to 5 September 2026 | 105 | 748 |
| 22 September 2026 | 4 | 527 |

- **The light is real.** SPHEREx saw it at one spot in all of its visits since March 2026, with all six of its detectors. Six neighbour stars changed by 9% or less.
- **Nothing was there before.** The nearest WISE source is 8.5 arcseconds away. The nearest VISTA star is 1.2 arcseconds away at magnitude 17.0 (2.15 µm), too far to be the same star. At its brightest, the light was near magnitude 8.2.
- **Dust was forming.** At 3.75 µm the light doubled in under a week in March, while 1.63 µm changed little.
- **Hot hydrogen.** The reading at the Paschen alpha line stands 3.2 times above its surroundings in spring and 1.7 times in late summer. Brackett alpha is high too. The light was changing in spring, so that first factor may be nearer 2.

**What the closer look changed**

- A nova got **stronger**: growing warm dust, hydrogen light in two visits, a fade of almost three times in five months.
- A gravitational lens is **ruled out**, because the colour changed.
- An old pulsating star is **ruled out**, because nothing was there from 2010 to 2025.
- A baby star's outburst got **weaker**: the rise is at least 8.5 magnitudes at 2.15 µm, and it fades fast.
- A merger of two stars is **not excluded**. Such stars also make dust.

**What could be wrong:** all the light curve comes from one telescope, with low colour detail. There is no sharp spectrum, and the distance is unknown.

**Is it new?** It is not in VSX, the supernova lists (Rochester, TNS copy), Gaia Alerts, Koji Mukai's nova list (updated 14 December 2026), the CBAT transient page, ZTF and Rubin alerts at Fink, or Skydex. Couldn't check: SIMBAD, the live TNS site, ZTF light curves, VLASS pictures, ATLAS, ASAS-SN and the microlensing surveys.

**Skydex-worthy:** yes, as a candidate.

**What would settle it:** a near-infrared spectrum once the spot leaves the Sun's glare in early 2027.

## Worth following

None of these is in VSX. Papers were not checked.

- **WISE J174209.96-310957.6**: steady at 4.6 µm from 2017 to 2024, then about ten times brighter near 4 µm between September 2025 and March 2026. The best next one.
- **SPICY 21017** (212.46847 -61.48319): climbed 2 magnitudes from 2018 to 2024, seen brightest in August 2025, fading since.
- **SPICY 95072 = WISE J185632.02+021006.9**: brightest on record in September 2026.
- **SPICY 103300 = WISE J192853.19+171456.5**: bright since 2022, brighter still in 2026.
- **WISE J195153.83+261225.9**: very red variable, brightest on record in October 2026.

## Tips

- SPHEREx detector 5 (3.8 to 4.4 µm) is the closest match to WISE's 4.6 µm band. The public AWS copy (bucket nasa-irsa-spherex) is far faster than cut-outs from IRSA, and lets you read single rows of a picture.
- Compare only spots that lie well inside your star lists. Near a patch edge ordinary stars look new.
- The last NEOWISE survey misses very bright stars. Add AllWISE.
- Some SPHEREx pictures have coordinates that are off by about 3 pixels. Never trust one picture alone.
- A light that changes during a two-week visit bends its own spectrum, because every picture sees another colour.

We acknowledge ESA Gaia, DPAC and the Photometric Science Alerts Team (http://gsaweb.ast.cam.ac.uk/alerts). The VISTA catalogue is based on observations made with ESO Telescopes at the La Silla Paranal Observatory.

Working folder: erupt-hunt-14
