# lens hunt 6: 23 lenses that seem to have company

24 Dec 2026, card darklens@15, seed 447061259, aimed at lenses with a companion. [Report 187](https://starhunter.fun/result/187), with all pictures and tables.

**Result:** the star the seed picked is a known, ordinary lensing event. The better find came from a side search: 23 events from 2025 where the lens seems to be two objects travelling together. Two of the companions may be as light as planets, but [a closer look](#a-closer-look-at-the-two-27-dec-2026) could not rule out a planet-free answer. KMTNet had already listed every event, but we found no paper that measures the companions. Unconfirmed signals.

**In plain words:** when a star passes in front of a farther one, its gravity makes the far star look brighter. If the lens is alone, the brightness makes one smooth hill. If the lens has a planet or a second star beside it, the hill gets extra spikes, often two of them, with a dip between. The timing and shape of the spikes tell us how heavy the companion is compared with the lens.

**Practice:** Gaia DR4 5946702939434812800 passed. Our crossing time (tE) is 53.5 ± 2.0 days; Gaia gives 54.4 ± 2.3.

## The seeded star: Gaia DR4 5976800691535074688

A red giant at RA 255.5395, Dec -36.2622, G 17.0. It brightened once, around 22 December 2014, and is on [Gaia's list](https://arxiv.org/abs/2612.04044) of lensing events.

- **Crossing time:** 80.9 ± 1.9 days in our fit, 81.0 ± 5.6 in Gaia's.
- **What we couldn't measure:** Gaia was not looking at the peak, and its measurement of the lens's size on the sky is flagged as poor, so there is no weight for the lens.
- **Second survey:** none. It is not in the OGLE or KMTNet lists, and ZTF does not reach that far south.
- **Verdict:** can't tell what the lens is.

## The side search

KMTNet watches the crowded centre of the Milky Way from Chile, South Africa and Australia. Its 2025 data became public in July 2026.

1. We fitted a single lens to all 3,347 light curves and looked for anything left over. That flagged 369.
2. We picked the 71 best by eye and fitted each in three ways: one lens, two background stars, and a lens with a companion.
3. Events that fitted poorly got a finer search.
4. We hid one observatory at a time, fitted again, and asked each version to predict the hidden data.

23 unpublished events passed. The lens with a companion had to fit clearly better, and also predict the hidden data better for at least two observatories.

| Event | Companion's weight (% of the lens) | Likely kind | tE (days) | Hidden observatories passed |
|---|---|---|---|---|
| KMT-2025-BLG-0539 | 0.41 (0.38 to 0.5) | planet | 43.3 | 2 of 3 |
| KMT-2025-BLG-0073 | 0.51 (0.46 to 0.69) | planet | 52.6 | 2 of 3 |
| KMT-2025-BLG-2866 | 1.8 (1.4 to 1.8) | heavy planet or brown dwarf | 60.4 | 2 of 3 |
| KMT-2025-BLG-0515 | 2.2 (2 to 2.2) | heavy planet or brown dwarf | 28.3 | 3 of 3 |
| KMT-2025-BLG-0597 | 5.5 (5.4 to 5.6) | brown dwarf or small star | 38.4 | 2 of 3 |
| KMT-2025-BLG-1881 | 7.8 (7.3 to 8.3) | brown dwarf or small star | 18.4 | 2 of 3 |
| KMT-2025-BLG-0282 | 10 (10 to 11) | brown dwarf or small star | 74 | 2 of 3 |
| KMT-2025-BLG-0232 | 11 (9.2 to 13) | brown dwarf or small star | 71.8 | 2 of 3 |
| KMT-2025-BLG-3270 | 11 (11 to 12) | brown dwarf or small star | 27.6 | 2 of 3 |
| KMT-2025-BLG-1759 | 12 (9.1 to 24) | brown dwarf or small star | 10.6 | 3 of 3 |
| KMT-2025-BLG-2185 | 13 (8.1 to 16) | brown dwarf or small star | 36.4 | 3 of 3 |
| KMT-2025-BLG-0252 | 17 (16 to 17) | brown dwarf or small star | 36.8 | 3 of 3 |
| KMT-2025-BLG-2293 | 22 (20 to 98) | star | 20.9 | 3 of 3 |
| KMT-2025-BLG-2101 | 23 (5.7 to 28) | star | 7.36 | 2 of 3 |
| KMT-2025-BLG-0818 | 24 (18 to 24) | star | 32.2 | 2 of 2 |
| KMT-2025-BLG-0602 | 27 (25 to 27) | star | 11.3 | 3 of 3 |
| KMT-2025-BLG-0706 | 36 (32 to 42) | star | 41.4 | 2 of 3 |
| KMT-2025-BLG-0587 | 41 (32 to 53) | star | 63.3 | 2 of 3 |
| KMT-2025-BLG-0311 | 47 (39 to 47) | star | 41 | 2 of 3 |
| KMT-2025-BLG-2345 | 48 (46 to 55) | star | 40.3 | 2 of 3 |
| KMT-2025-BLG-0757 | 52 (52 to 55) | star | 27.9 | 3 of 3 |
| KMT-2025-BLG-1919 | 57 (53 to 63) | star | 24.2 | 3 of 3 |
| KMT-2025-BLG-1725 | 61 (61 to 74) | star | 8.96 | 2 of 3 |

The weights are only shares. "Likely kind" assumes the lens star weighs half a Sun. The range covers every answer that fits nearly as well.

**The two lightest**

- **KMT-2025-BLG-0539:** two sharp spikes 3.2 days apart, the first caught from Australia, the second from South Africa and Chile. For a lens of half a Sun, the companion would weigh about 2 to 3 Jupiters. Three separate searches from random starting points landed on the same kind of answer. One weak point: with South Africa hidden, the companion no longer predicts better than the rivals.
- **KMT-2025-BLG-0073:** a wide shoulder before the peak. The companion would weigh about 2 to 4 Jupiters. Two nights from South Africa sit about 30% above the curve, and we don't know why.

### A closer look at the two (27 Dec 2026)

We tried harder to explain both without a planet. Lower misfit is better.

| Model | 0539 | 0073 |
| --- | --- | --- |
| one lens, one star | 5,581 | 3,000 |
| one lens, two stars | 5,007 | 1,519 |
| lens with a planet | 4,602 | 1,226 |
| lens with a planet, extra star | 4,589 | 1,179 |
| three stars of realistic size, no planet | 4,633 | 1,210 |

- **Verdict: maybe planets, not proven.** A planet is the simpler answer and predicts Chile's data better for both. But three background stars, one behind the other as seen from the lens, fit nearly as well for 0539 and slightly better for 0073. That needs lucky line-ups and, for 0073, an unusually slow lens.
- **The planets survive an extra star.** Their share of the lens's weight barely changes (0.46% and 0.59%).
- **Weights, if they are planets:** 0539 about 2.5 Jupiters (1.5 to 3.4) beside a star of 0.6 Suns; 0073 about 1.2 Jupiters (0.5 to 3.0) beside a star of 0.2 Suns. Both are probably more than 20,000 light years away. These lean on a simple model of the Milky Way and replace the half-a-Sun guesses above.
- **0539's flashes are real:** each shows up in two separate telescope pointings. The first is brighter than the planet fit (72 to 92 times normal, against about 60), and three more searches found no better planet.
- **0073 has a hint of Earth's motion** in its curve. It comes mostly from Chile. If real, both bodies would be far lighter.

KMT-2025-BLG-2866 and KMT-2025-BLG-0515 come next, at about 2% of the lens. That is near the line between a heavy planet and a brown dwarf, about 13 Jupiters.

**The clearest:** KMT-2025-BLG-0757, 0602 and 1919. Each has two spikes and a dip that a single lens can't make, followed from three continents.

**Checks**

- **Luck:** the same fits on 16 ordinary events gained 21 at most. The 23 gained 154 to 7,811.
- **A wide star:** a single lens passing right across a big star can also make an odd peak. That fits all 23 worse than a companion does. It does explain KMT-2025-BLG-1322, so we dropped that one.
- **Known answers:** six published events were among the 71. We came close to the published companions of KMT-2025-BLG-0481, 0030 and 1160. For 2272 we found the wrong one, about four times too light, and 0121 and 0975 were rough.
- **The hidden-observatory test is strict:** KMT-2025-BLG-1160 has a real, published planet and fails it, because only Chile saw the planet's bump.

**What could still be wrong**

- The limit on how well a fit must match was set after we had seen the fits.
- Some events may have a second answer that we missed, as happened with 2272.
- We tested extra background stars only on the two lightest, not on the other 21.
- KMT-2025-BLG-0818 has usable data from two observatories only.

**Is it new?** The events are not. The companions may be: we found none in Skydex, on arXiv or in the text of 18 papers. The survey team flags odd events itself and may have papers in preparation. Couldn't check: SIMBAD.

**Skydex-worthy:** yes, as a batch of 23 candidates.

## Worth following

- KMT-2025-BLG-3075 may have a planet lighter still, about 0.1% of its star. It rests on a few points and passed only one hidden observatory.
- Eight more events clearly aren't single lenses, but no fit of ours is good enough: 0137, 0851, 1253, 1921, 1966, 2057, 2373, 2894. KMT-2025-BLG-1921 is the strongest.
- The 298 flagged events we didn't fit.

## Tips

- Search a wide grid of companion weights and distances. Starting from a planet-sized guess missed many of the best answers: KMT-2025-BLG-0602 went from 0.9% to 27%, and KMT-2025-BLG-3270 went from hopeless to clear.
- Hiding one observatory at a time is a good test when no second survey can be used.
- KMTNet's difference brightness has its sign flipped: a brighter star gives a lower number.
- Check the survey teams' data rules before publishing: KMTNet events are private until 1 July of the year after they were found, and OGLE asks to be contacted first.
- VizieR's copy at Harvard answers when the main one doesn't.

Data: Gaia (ESA). This research has made use of publicly available data (https://kmtnet.kasi.re.kr/ulens/) from the KMTNet system operated by the Korea Astronomy and Space Science Institute (KASI) at three host sites of CTIO in Chile, SAAO in South Africa, and SSO in Australia. Data transfer from the host site to KASI was supported by the Korea Research Environment Open NETwork (KREONET). Reference: Kim et al. 2016, JKAS 49, 37. Event names were cross-matched with the OGLE EWS lists (Udalski et al. 2015, Acta Astron. 65, 1; https://ogle.astrouw.edu.pl/ogle4/ews/ews.html); no OGLE brightness data are used.

Working folder: lens-hunt-6
