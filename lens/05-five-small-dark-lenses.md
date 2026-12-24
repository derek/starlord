# lens hunt 5: five small dark objects that slid in front of giant stars

24 Dec 2026, card darklens@16, seed 821434457, aimed at the shortest events, where the lens could be a planet with no star. [Report 184](https://starhunter.fun/result/184), with all pictures and tables.

**Result:** the star the seed picked is a known, ordinary lensing event. The better find came from a side search: five small dark objects that passed in front of giant stars. Three of them may be as light as a few Jupiters. All five events were already listed by the surveys, but we found no paper that measures how small the lenses are. Unconfirmed signals.

**Corrected 24 Dec 2026:** a sixth event, from 2026, and a cross-check with OGLE's light curves were taken out. KMTNet keeps each year's events private until 1 July of the next year, and OGLE asks to be contacted before its alert photometry is published.

**In plain words:** when a dark object passes in front of a far star, its gravity makes the star look brighter for a while. A heavy lens takes weeks. A planet takes hours to a couple of days. If the star behind is a giant and the lens is very small, the top of the bump is rounded off, because the lens covers only part of the star's face at a time. How rounded it is tells us how small the lens is.

**Practice:** Gaia DR4 5946702939434812800 passed. Our crossing time (tE) is 53.6 ± 2.6 days; Gaia gives 54.4 ± 2.3.

## The seeded star: Gaia DR4 4043357288737542912

At RA 269.223, Dec -32.687, G 17.8. It brightened once, in 2019, and is already known as OGLE-2019-BLG-0084 and KMT-2019-BLG-2780.

- **Crossing time:** 82.7 ± 3.3 days in our fit, 84.7 ± 5.9 in Gaia's, about 85 to 88 on the survey pages.
- **What we couldn't measure:** Gaia was not looking at the peak, so its data alone do not say how closely the lens passed.
- **Verdict:** can't tell what the lens is. ZTF does not reach that far south.

## The side search: how small can a lens be?

KMTNet watches the crowded centre of the Milky Way from three continents. We took the 1,320 events up to 2025 that were short or had a giant star behind them, and 1,129 gave a usable fit. Each was fitted twice: once with the star as a point, once as a disc with a real width. Five unpublished cases held up.

| Event | Gaia DR4 star | Peak | tE (days) | Lens size (microarcseconds) | Possible mass (Jupiters) |
|---|---|---|---|---|---|
| KMT-2025-BLG-3184 | 4043633132843435904 | 1 Oct 2025 | 1.6 | 35 ± 6 | 1 to 10 |
| KMT-2021-BLG-2019 | 4060960061718319104 | 3 Aug 2021 | 1.4 | 35 ± 7 | 1 to 10 |
| KMT-2025-BLG-1134 | 4057456708423474048 | 29 May 2025 | 1.6 | 33 ± 7 | 1 to 9 |
| KMT-2022-BLG-2009 | 4056114097357130752 | 28 Aug 2022 | 2.4 | 50 ± 5 | 3 to 20 |
| KMT-2025-BLG-1322 | 4056307100470109312 | 23 Jun 2025 | 6.9 | 68 ± 7 | 5 to 37 |

"Lens size" is the reach of the lens's gravity on the sky (its Einstein radius), not the size of the object. The mass has a wide range because nobody knows how far away each lens is. The low number is for a lens halfway to the Milky Way's centre, the high one for a lens close to the star. Above about 13 Jupiters an object is usually called a brown dwarf.

**Why these sizes matter:** few lenses have ever been found between 9 and 26 microarcseconds, a gap thought to separate drifting planets from brown dwarfs. Our five sit just above it. A [2026 study](https://arxiv.org/abs/2611.00754) says that events with giant stars from 2020 on had never been searched for completely. This was a first pass, not that complete search.

**Tests passed by the five**

- The disc fits far better than the point in every one, by 348 to 21,477 in chi-squared. In made-up events with a point star, luck gave 6 at most.
- The bumps rise and fall evenly, to 3% or better. A flare would rise fast and fall slowly.
- None shows a second bump that season, which would betray a star travelling with the lens.
- The same method, used on four published lenses, gives sizes that agree with the papers. Their stars also helped set our scale for star sizes, so this is not a fully separate test.

**What could still be wrong**

- A star far from the lens would not show up in these data. So "a planet with no star" is possible, not shown (see the next section).
- Star sizes come from colour and brightness, and are good to 10 to 16%.
- In KMT-2021-BLG-2019 and KMT-2025-BLG-1134, we can't say how much of the light belongs to a neighbour. In the second, nearly all the evidence comes from the telescope in Chile.
- A sixth case, KMT-2022-BLG-2042, looked good at first and vanished in the careful fit.

**Is it new?** The events are not. The size measurements may be: we found none in Skydex, the NASA Exoplanet Archive, two lists of such events or a web search. The survey teams may have some in preparation. Couldn't check: SIMBAD, MOA.

**Skydex-worthy:** yes, as a batch of five candidates.

## Are the three smallest rogue planets?

Maybe. A rogue planet has no star, so we looked harder for one, and for a better idea of the weight. We ran the same steps on KMT-2024-BLG-0792, a rogue planet whose weight has been [measured](https://arxiv.org/abs/2601.00057).

| Event | Chance of being under 13 Jupiters | Small star ruled out within |
|---|---|---|
| KMT-2025-BLG-3184 | 48 to 90% | 5 to 10 au |
| KMT-2021-BLG-2019 | 68 to 97% | 3 to 6 au |
| KMT-2025-BLG-1134 | 74 to 98% | 3 to 6 au |

- **Weight:** we do not know the distances, so a model of the Milky Way fills them in. The answer depends on how common light objects are, which is why each chance is a range.
- **Star:** we tried stars 30 to 300 times heavier than the lens, in eight directions. The limits are for stars of 0.1 to 0.7 Suns, hold in nearly every direction, and are distances as seen on the sky. Jupiter is 5 au from the Sun, so a planet on a wide orbit like Neptune's would still look alone.
- **Weak hints of a star:** all three fit slightly better with a distant star added (34 to 57 in chi-squared). We don't trust them. In 3184 the gain comes mostly from one camera, and its sister camera at the same site doesn't see it. In the other two it comes from slow changes far from the peak, which the giants could make themselves. Shuffled noise once gave 45.
- **Check on the known planet:** the model gives 0.4 to 2 Jupiters, or more if light objects are rare. The measured weight is 0.22, so our weights may be too high. The star search found nothing there, as it should.
- **Second bumps:** none, but KMTNet's light curves cover only one season per event.

## The 68 weaker events, refitted

The first pass set aside 68 events (2016 to 2025) whose automatic fit hinted at a star-size signal. Each has now had the same careful fit and tests as the five: disc against point, the luck test with made-up point-star events, the symmetry test, agreement between the three sites, and fits with and without extra unlensed light.

- **Two pass everything, and both are already published.** KMT-2019-BLG-1820 (OGLE-2019-BLG-1182) and KMT-2019-BLG-0703 are in Kim et al. 2021 (arXiv:2007.06870), which the first "already known" list had missed. The fits here agree with theirs: star-to-lens size ratio 0.0703 against 0.0701 (tE 3.14 against 3.13 days), and 0.169 against 0.171 (tE 2.34 against 2.31 days). That is an independent check of the method.
- **Five show something but fail a test.** KMT-2018-BLG-0846 and KMT-2018-BLG-0887 have strong signals in all three sites, but the fitted size changes by a factor of two or more with the assumed share of unlensed light and the fit is poor. KMT-2018-BLG-0342 has the same problem with a weaker signal. KMT-2025-BLG-0298 shows the signal in one site only. KMT-2025-BLG-0401 shows it only when no extra light is allowed.
- **The other 61 fade** on the careful fit, or are lopsided, or disagree between sites.

So the count stays at five. Table: `weak_events_refit.csv` in the project files.

## When could a telescope look for a host star?

Lens and star drift apart, and a host star (if there is one) travels with the lens. Published plans for similar candidates wait for a gap of about 80 to 100 thousandths of an arcsecond (mas) and a 39 m telescope (Kim et al. 2021, arXiv:2007.06870, estimate that the ELT reaches a contrast of 11 magnitudes at 77 mas, enough for the faintest true stars beside a giant). The ELT plans first light in 2029 and first science in December 2030 (elt.eso.org/about/timeline). Using each lens's measured drift (uncertain by 10 to 20 percent):

| Event | Drift (mas/yr) | Gap at start of 2027 | Gap in Dec 2030 | Reaches 80 mas |
|---|---|---|---|---|
| KMT-2021-BLG-2019 | 8.8 | 48 | 82 | 2030.7 (2029 to 2033) |
| KMT-2022-BLG-2009 | 7.7 | 33 | 64 | 2033 (2032 to 2034) |
| KMT-2025-BLG-3184 | 7.8 | 10 | 41 | 2036 (2034.5 to 2038) |
| KMT-2025-BLG-1134 | 7.5 | 12 | 41 | 2036 (2034 to 2039) |
| KMT-2025-BLG-1322 | 3.6 | 6 | 20 | 2047.5 (2045.5 to 2050) |

KMT-2021-BLG-2019 is ready just as the ELT starts science. Webb might try it sooner: Mróz et al. 2023 (arXiv:2303.04610) found that Keck images at 40 to 60 mas were too shallow but estimated Webb could find 66 to 87 percent of hosts there. Their background stars were fainter than this red giant, so the glare is worse here and that figure is only a rough guide.

## Gaia's three shortest events are not planets

Gaia lists three lensing events under a day long. All three turn out to be something longer that Gaia happened to visit only once or twice.

- **0.13 days** (Gaia DR4 4053877621896509056): really OGLE-2015-BLG-0410, 20 days.
- **0.41 days** (4050933786966676608): really OGLE-2014-BLG-1977, 7.6 days.
- **0.71 days** (4256175086963508608, in Scutum): a half-day spike on top of a longer event already published as a two-body lens (DG1002.25.6949).

## Archive

The data, code, figures and videos are archived on Zenodo: [doi:10.5281/zenodo.25594328](https://doi.org/10.5281/zenodo.25594328).

## Worth following

- Very sharp pictures some years from now, once lens and star have drifted apart, could show whether a star travels with any of the five.
- The 68 weaker cases have now been refitted (see below): none is a new candidate.
- DG1002.25.6949 deserves a proper two-body fit. Our rough one gives a companion about a third as heavy as the main lens.

## Tips

- Check the survey teams' data rules before publishing: KMTNet events are private until 1 July of the year after they were found, and OGLE asks to be contacted first.
- Search among giant stars. A small star behind a small lens rarely shows the rounding.
- For stars brighter than about K 11.8, use 2MASS. The VVV survey overexposes them.
- Star sizes from colour alone came out 11 to 31% too big. Check them against stars with published sizes first.
- KMTNet can be overexposed at the peak of a bright event, so look at the points it leaves out.
- VISTA J pictures (CDS hips2fits, CDS/P/VISTA/VVV/DR4/J) cover spots near the Milky Way's centre where DECaPS has holes.

Data: VVV (ESO), 2MASS, Gaia (ESA), and OGLE light curves published in Mróz et al. 2020. This research has made use of publicly available data (https://kmtnet.kasi.re.kr/ulens/) from the KMTNet system operated by the Korea Astronomy and Space Science Institute (KASI) at three host sites of CTIO in Chile, SAAO in South Africa, and SSO in Australia. Data transfer from the host site to KASI was supported by the Korea Research Environment Open NETwork (KREONET). Reference: Kim et al. 2016, JKAS 49, 37.

Working folder: lens-hunt-5
