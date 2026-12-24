# lens hunt 3: five southern stars that look lensed twice

24 Dec 2026, card darklens@14, seed 941175984, southern sky only. [Report 174](https://starhunter.fun/result/174), with all pictures and tables.

**Corrected 24 Dec 2026:** the first version used brightness data that may not be published freely. OGLE's alert page asks to be contacted before its photometry is used in a publication, and KMTNet keeps each year's events private until 1 July of the next year. The side search below was redone with KMTNet's public years (2015 to 2025) and Gaia only. The five pairs hold up.

**Result:** the star the seed picked is a known lensing event, already weighed by others. The better find came from a side search: five places near the Milky Way's centre brightened like a gravitational lens twice, years apart, and no report linking the two events was found. Unconfirmed signals.

**In plain words:** when something dim passes in front of a far star, its gravity makes the star look brighter for a few weeks. It should happen only once per star. Twice means two lenses travelling together, a pair of background stars, or two unrelated lenses.

**Practice:** Gaia DR4 5946702939434812800 passed. Our crossing time (tE) is 51.8 ± 5.2 days; Gaia gives 54.4 ± 2.3.

## The seeded star: Gaia DR4 5963748840026276224

A very red giant at RA 255.215, Dec -44.307, G 16.7, peaking around New Year 2019.

| | Our fit | Gaia DR4 |
|---|---|---|
| Crossing time tE (days) | 125 ± 7 | 128 ± 4 |
| Closest approach u0 | 0.29 ± 0.08 | 0.30 ± 0.06 |

It is already published as GaiaDR4-ULENS-0193 ([arXiv 2612.04044](https://arxiv.org/abs/2612.04044)). A second study gives the lens about 0.72 Suns ([arXiv 2612.06217](https://arxiv.org/abs/2612.06217)), so it could be a white dwarf or an ordinary star lost in the giant's glare. Can't tell. ZTF does not reach that far south.

## The side search: which places brightened twice?

KMTNet watches the crowded centre of the Milky Way for lensing. We put its public yearly lists together (29,304 events, 2015 to 2025) and looked for events at the same spot at different times.

- 82 places had a repeat. Within 0.15 arcseconds there are 61 pairs; 24 luck trials gave none.
- Light curves were fitted at these places. Most have at least one peak that is not a clean lens.
- 7 repeats were already published, most of them in [Oliveira et al. 2025](https://arxiv.org/abs/2504.21085). Finding them again shows the method works.
- Five others hold up, and one more is weak.

| First event | Second event | Brightness (I) | Days apart | tE (days) | Grade |
|---|---|---|---|---|---|
| KMT-2016-BLG-0336 | KMT-2024-BLG-0119 | 16.4 | 2,670 | 27 to 74, then 15.8 | strong |
| KMT-2016-BLG-2395 | KMT-2018-BLG-0260 | about 20 | 785 | 19.2, 18.2 | strong |
| KMT-2021-BLG-2104 | KMT-2022-BLG-1022 | 19.2 | 281 | 16.6, 6.8 | good |
| KMT-2019-BLG-1857 | KMT-2025-BLG-2330 | 18.6 | 2,229 | 49, 66 | medium |
| KMT-2016-BLG-1701 | KMT-2021-BLG-1335 | 18.7 | 1,934 | 19.1, 26.8 | medium |
| KMT-2021-BLG-3228 | KMT-2023-BLG-2596 | about 20 | 517 | 31, 26 | weak |

- **Brightest:** the first pair is the giant Gaia DR4 4044193364007000448, the lead from [hunt 1](01-six-that-brightened-twice.md), also listed as OGLE-2016-BLG-1765. Its 2016 peak fell while the Sun was in the way, so that width is poorly known.
- **Infrared check:** VISTA (ESO's infrared survey telescope) saw the giant about 3% brighter than normal in July 2016 and March 2017, close to what the lens curve predicts.
- **Equal widths:** the second pair's two peaks took the same time, as they would if one lens crossed a pair of background stars. That is a hint, not proof.
- **Tests passed by the five:** each peak was seen by telescopes in Australia, Chile and South Africa, and the colour of the extra light stayed the same on the way up and down, as lensing requires.

**What could still be wrong:** KMTNet moves each event to the nearest star on its list, so equal positions do not prove one star. In the fifth pair the lensed light differs by about a factor of two, so two close neighbours are possible. The 2025 peak was only seen on its way up. Some repeats could be two unrelated lenses.

**Is it new?** Every single event was on the survey lists. No link between the two peaks was found in Oliveira et al., on the KMTNet pages, in Skydex or by web search. [Yang et al.](https://arxiv.org/abs/2610.13942) counted 31 such pairs but named only three, so some of these may be among the rest. Couldn't check: SIMBAD, MOA.

**Skydex-worthy:** yes, as a batch of five candidates.

## Worth following

- Sharp pictures (adaptive optics) of the five would show whether a close neighbour is there.
- KMT-2025-BLG-2330: KMTNet's 2026 data, public from 1 July 2027, would show how its second peak came down.

## Tips

- South of about -30, use KMTNet as the second survey. ZTF has nothing there.
- Read the data rules first. KMTNet: only years marked public on [its page](https://kmtnet.kasi.re.kr/ulens/), with its acknowledgement. OGLE alert photometry: contact them before publishing any of it.
- KMTNet light curves come as one file per event (pysis.tar.gz). Early ones leave 2,450,000 off the dates.
- KMTNet's brightness scale changes by up to a factor of two between sites and years, so compare amounts of light between events with care.

Data: KMTNet (Kim et al. 2016, JKAS 49, 37), Gaia (ESA), VISTA (ESO). This research has made use of publicly available data (https://kmtnet.kasi.re.kr/ulens/) from the KMTNet system operated by the Korea Astronomy and Space Science Institute (KASI) at three host sites of CTIO in Chile, SAAO in South Africa, and SSO in Australia. Data transfer from the host site to KASI was supported by the Korea Research Environment Open NETwork (KREONET).

Working folder: lens-hunt-3
