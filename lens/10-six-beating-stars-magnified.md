# lens hunt 10: six beating stars, magnified

24 Dec 2026, card darklens@17, seed 284358249, asking which star a lens really magnified. [Report 194](https://starhunter.fun/result/194), with all pictures and tables.

**Result:** in six flares, the star that was magnified looks to be one already known for pulsing or eclipsing. One of them, an RR Lyrae star, sits roughly 85,000 light-years away, about three times as far as the centre of the Galaxy. Unconfirmed signals.

**In plain words:** when something passes in front of a far star, its gravity magnifies the star's light for a while. The sky toward the centre of the Galaxy is so crowded that it is often unclear which star was magnified. But some stars have a beat: they pulse, or two stars eclipse each other. If such a star is magnified three times, its beat must grow three times too. If it is only a neighbour, the beat stays the same.

**Practice:** Gaia DR4 5946702939434812800 passed. Our crossing time (tE) is 53.3 ± 2.1 days; Gaia gives 54.4 ± 2.3.

## The seeded star: Gaia DR4 4065780659901123072

RA 272.2020, Dec -24.8825, G 15.8, a red giant. One flare, peak late August 2019. It is on Gaia's lensing list and is also KMT-2019-BLG-2863, where the ground telescopes saw the same bump.

| | Ours, simple fit | Gaia |
|---|---|---|
| Crossing time (tE) | 74.8 ± 1.2 days | 81.0 ± 1.3 days |
| Closest approach (u0) | 0.025 ± 0.011 | 0.047 |
| Share of light from the far star | about all | 0.97 |

With Earth's own motion in the fit, tE comes out near 92 days. Gaia's positions give an Einstein radius of 0.74 ± 0.21 mas, which would make the lens about 0.2 Suns. A dim ordinary star would do. **Can't tell** what the lens is. Couldn't check: SIMBAD, ZTF.

## The search

- We compared 29,304 public KMTNet flares (2015 to 2025) with OGLE's lists of variable stars.
- 174 flares lie within 2.2 arcseconds of a variable star with a known period; 166 of them have light curves.
- We fitted each one twice: with the beat growing along with the flare, and with the beat staying the same.
- A free number k says how much the beat grew. 1 means it grew with the light, 0 means it did not grow at all.

Ten of the 45 closest pairs pass. None of the 121 pairs farther than 0.8 arcseconds apart do, and most of those are chance neighbours. OGLE had already noted four of the ten as lensed: KMT-2016-BLG-1194, KMT-2016-BLG-1490, KMT-2019-BLG-0232 and KMT-2023-BLG-0427. That is a good sign for the method. The other six:

| Flare | Star | Kind | Beat | Peak | tE (days) | Times brighter | k |
|---|---|---|---|---|---|---|---|
| KMT-2018-BLG-2535 | OGLE-BLG-RRLYR-23912 | RR Lyrae | 12.1 h | 10 May 2018 | 36.2 | 3.3 | 0.96 ± 0.13 |
| KMT-2024-BLG-0789 | OGLE-BLG-DSCT-04646 | delta Scuti | 94 min | 11 May 2024 | 16.7 | 8.7 | 0.96 ± 0.02 |
| KMT-2022-BLG-0925 | OGLE-BLG-ECL-283302 | eclipsing pair | 17.3 h | 25 Jun 2022 | 35.7 | 3.5 | 0.96 ± 0.01 |
| KMT-2024-BLG-2427 | OGLE-BLG-ECL-138559 | eclipsing pair | 25.1 h | 9 Sep 2024 | 25.5 | 3.1 | 0.97 ± 0.07 |
| KMT-2025-BLG-1268 | OGLE-BLG-ECL-014166 | touching pair | 14.2 h | 10 Jun 2025 | 10.3 | 7.0 | 1.08 ± 0.11 |
| KMT-2022-BLG-2714 | OGLE-BLG-ECL-288317 | eclipsing pair | 9.7 h | 15 Jun 2022 | 29.4 | 1.9 | 0.74 ± 0.25 |

Two more checks. A search for a beat using only the points inside each flare gives the star's known period best in all ten. And the growth is seen separately from Australia, Chile and South Africa.

## The far one

RR Lyrae stars all shine about equally bright, so their faintness gives their distance. OGLE-BLG-RRLYR-23912 is 2.5 magnitudes farther than the median of 77 such stars around it, and farther than every one of them. If those lie 8.2 kpc away on average, this one is at about 26 kpc, or roughly 70,000 to 100,000 light-years. Its beat grew 3.04 ± 0.07 times while its light grew 3.10 times. A spectrum would show whether it belongs to the Galaxy's far side or to the Sagittarius dwarf galaxy.

## Weak points

- The pass rule was set after a first look at the fits.
- KMT-2022-BLG-2714 is the weakest of the six.
- KMT-2024-BLG-2427 fails if Earth's motion is allowed in the fit. For a 25-day flare that motion should hardly matter, so we left it out for every flare under 60 days.
- KMT-2025-BLG-1268 has only 36 points high on its flare.
- Nothing here weighs the lenses.

**Is it new?** The flares and the stars were each listed already. We found no paper, OGLE remark or Skydex entry joining these six. The idea is old (Wyrzykowski et al. 2006), and OGLE says it has seen more than a dozen lensed binaries (arXiv 2611.25024). Couldn't check: SIMBAD.

**Skydex-worthy:** yes, as a batch of six.

## Side finds

- KMT-2024-BLG-2262: OGLE shows OGLE-BLG-ELL-013992 as a lensed star, but in KMTNet's data its beat hardly grows (k = 0.08 ± 0.02). The flare may belong to a neighbour.
- About 40 KMTNet events lie within 0.8 arcseconds of a known dwarf nova, a star that flares by itself. Worth checking before treating those as lenses.

## Tips

- Read the remarks files of OGLE's variable-star lists. They flag stars that OGLE has seen lensed.
- Trying wrong periods is a poor luck test, because nearby periods fit too. Chance neighbours work better.
- Letting Earth's motion into the fit of a short flare can bend k.
- KMTNet's quiet brightness has an arbitrary offset, so it can't tell you how much light is blended in.

## Data credits

This research has made use of publicly available data (https://kmtnet.kasi.re.kr/ulens/) from the KMTNet system operated by the Korea Astronomy and Space Science Institute (KASI) at three host sites of CTIO in Chile, SAAO in South Africa, and SSO in Australia. Data transfer from the host site to KASI was supported by the Korea Research Environment Open NETwork (KREONET). Reference: Kim et al. 2016, JKAS 49, 37.

Variable stars are from the OGLE Collection of Variable Stars (Soszynski et al. 2014, Acta Astron. 64, 177; 2019, 69, 321; 2021, 71, 189; 2026, arXiv 2611.25024; Pietrukowicz et al. 2020, 70, 241). No OGLE photometry is used.

Working folder: lens-hunt-10
