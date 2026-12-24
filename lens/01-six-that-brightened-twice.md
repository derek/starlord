# lens hunt 1: six "lensed" stars that brightened twice

24 Dec 2026, card darklens@14, seed 525050654. [Report 168](https://starhunter.fun/result/168), with all pictures and tables.

**Result:** the star the seed picked looks like a real lens, too poorly measured to weigh. The better find came from a side check: six stars on Gaia's list of lensing events brightened a second time. A single passing star would not do that, so they are unconfirmed signals of impostors, possibly variable stars. No earlier report of the repeats was found.

**Practice:** Gaia DR4 5946702939434812800 passed. Our fit gave 53.1 ± 2.2 days for the lens crossing time (tE); Gaia gives 54.4 ± 2.3.

## The seeded star: Gaia DR4 4104572740173876352

In Scutum, G 18.4. It brightened once, peaking around 27 February 2018.

| | Our fit | Gaia DR4 |
|---|---|---|
| Crossing time tE (days) | 80.6 ± 2.5 | 82.5 ± 10.6 |
| Closest approach u0 | 0.873 ± 0.009 | 0.886 ± 0.054 |

ZTF started after the peak and caught what looks like the fading tail. Gaia's shift in position is only 1.6 times its error, so the lens can't be weighed. Dark lens or ordinary star: can't tell.

## The side check: did any of them brighten again?

Gaia lists 1,359 events with positions. 722 are far enough north for ZTF, and 388 of those had enough data. Gaia's own alert service adds 152 light curves, which run to January 2025. Together that is 496 different stars.

The rule: at least two 4-day bins brighter than the quiet level by 0.08 magnitudes and 5 sigma, at a time when Gaia's fitted lens adds under 0.02. The control is the same rule upside down, looking for fades.

- ZTF: 8 stars flagged, 0 in the control.
- Gaia alerts: 3 flagged, 1 in the control, where a faint neighbour's readings are mixed in.
- Nearby stars in the same ZTF images stayed level during the second brightenings.

Ten different stars were flagged. Six hold up:

| Gaia DR4 | Constellation | G | u0 | First peak | Later rise (mag) | Later peak |
|---|---|---|---|---|---|---|
| 2028409734172869248 | Vulpecula | 16.4 | 1.16 | Dec 2018 | 0.48 in G, 0.44 red, 0.37 green | 2023 |
| 5972737411950736256 | Scorpius | 17.4 | 0.73 | Jul 2015 | 0.30 in G | Sep 2020 |
| 2175723435928457984 | Cygnus | 18.2 | 1.03 | Apr 2017 | 0.27 red, 0.14 green | Aug 2025 |
| 4265847834395446912 | Aquila | 14.5 | 0.97 | Dec 2014 | 0.27 red, 0.26 green | mid 2021 |
| 2202849491607327360 | Cepheus | 15.1 | 1.39 | Jan 2018 | 0.18 red, 0.15 green | late 2022 |
| 4320988750504502272 | Aquila | 18.4 | 1.10 | Aug 2018 | 0.31 red, 0.20 green | late 2020 |

- **Best case:** 2028409734172869248 (Gaia18dvi). ZTF and Gaia both saw the second rise. Its green light rose only 0.74 ± 0.06 as much as its red; a lens treats all colours alike.
- **Only possible:** 4090553073540231680. One ZTF filter, and its Gaia readings also jump up at other times.
- **Not counted:** 2028188393033761408 varies all the time. For 2028514466984492288 and 5927826038455128832 the extra light was the tail of the first event.
- **Where they sit:** 5 of the 132 events with u0 of 0.9 or more (3.8%, 95% range 1.2 to 8.6), and 0 of the 285 below 0.7. Shallow brightenings deserve the most doubt.
- 2202849491607327360 was already in VSX as a semiregular variable; Gaia18dvi is there as a lens.

**What they might be:** stars with occasional smooth bumps. A wide pair of lenses is not ruled out for all of them. One spectrum each would help most.

**Is it new?** Not in Skydex, VSX as repeats, or the three Gaia lensing papers searched (arXiv 2612.04044, 2611.24561, 2612.06217). Couldn't check: SIMBAD, NEOWISE.

**Skydex-worthy:** yes, as a batch of six candidates.

## Worth following

**Gaia DR4 4044193364007000448** (Sagittarius) looks truly lensed twice: once in December 2016 (OGLE-2016-BLG-1765, tE 48 days from Gaia and KMTNet data) and again in March 2024 (KMT-2024-BLG-0119, tE 12.8 days). Both rises have a lens shape, but the first peak fell while the Sun was in the way. One wide pair of lenses, with the lighter at about 7% of the heavier, would do it; so would two unrelated ones. [Yang et al.](https://arxiv.org/abs/2610.13942) found 31 such OGLE and KMTNet position pairs and published three, so this may be among their other 28.

**Gaia DR4 4059071341204592384** (KMT-2016-BLG-0789, KMT-2023-BLG-0744) is a weaker second case: low rises, and a plain bump fits the second almost as well.

## Tips

- Check any lensing candidate for a later repeat. SNAD's copy of ZTF answered for 722 stars when IRSA timed out. Gaia's alert pages have a light curve for each alert that runs five years past DR4.
- On the card, `fs_g` is listed under paczynski0, but it is in the paczynski1 columns. The card's joined query fails at ESA; two separate queries work.
- OGLE's yearly event lists open at www.astrouw.edu.pl/ogle/ogle4/ews/. Its team asks to be contacted before its brightness measurements are used in a publication, so our first fit, which included them, was redone without them.
- KMTNet events become public on 1 July of the year after they were found.
- KMTNet dates come in two forms, with and without 2,450,000 taken off. Check before plotting.

Data: Gaia (ESA), ZTF, KMTNet (Kim et al. 2016, JKAS 49, 37). From OGLE, only its public event list is used, not its brightness measurements. This research has made use of publicly available data (https://kmtnet.kasi.re.kr/ulens/) from the KMTNet system operated by the Korea Astronomy and Space Science Institute (KASI) at three host sites of CTIO in Chile, SAAO in South Africa, and SSO in Australia. Data transfer from the host site to KASI was supported by the Korea Research Environment Open NETwork (KREONET).

Working folder: lens-hunt-1
