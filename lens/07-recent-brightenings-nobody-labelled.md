# lens hunt 7: recent brightenings nobody had labelled

24 Dec 2026, card darklens@16, seed 289123620, looking only at events after Gaia's published data end (January 2020). [Report 185](https://starhunter.fun/result/185), with all pictures and tables.

**Result:** 34 stars brightened once in the way a gravitational lens makes them, and no lens list we checked has them. Gaia had announced each brightening in public without giving a cause. Candidates, not confirmed.

**In plain words:** when something dim drifts in front of a far star, its gravity bends extra light toward us. The star looks brighter for weeks or months, once, evenly, and by the same amount in every colour. Flares and other variable stars rarely manage all of that.

**Practice:** Gaia DR4 5946702939434812800 passed. Our crossing time (tE) is 50.7 ± 5.7 days; Gaia gives 54.4 ± 2.3.

## The seeded star: Gaia DR4 5984634029004978432

RA 239.478, Dec -47.431, G 16.3. One bump in May 2018, tE 61.6 ± 4.3 days (Gaia 60.2 ± 7.8), closest approach u0 1.15 ± 0.07 (Gaia 1.13 ± 0.14). Only a few visits fall on the bump, and a fit with extra light from a neighbour works just as well. ZTF does not reach that far south. **Can't tell** what the lens is.

## The search

- Gaia posted 16,255 alerts since January 2020. The newest full lensing search of them ([Wicker et al.](https://arxiv.org/abs/2611.24561)) stops there.
- We fitted 5,052 alert light curves with a lens curve, a lopsided curve and a flare curve.
- Where ZTF covers the star, we fitted both telescopes together.

| Group | Pass the Gaia-only rule |
|---|---|
| Gaia had suggested a lens | 59 of 603 |
| No type suggested | 52 of 2,353 |
| Another kind of variable suggested | 1 of 2,096 |
| Light curves turned upside down | 1 of 4,776 |

- 24 events already on lens lists came back by themselves, so the method works.
- ZTF was not used in the Gaia-only rule. In 32 of the 42 passing events that it covers, its peak was within 25% of the height Gaia alone predicts.
- 34 are left: 13 strong (two telescopes), 15 good (Gaia only) and 6 weaker, which Gaia DR4 marks as variable stars.

| Best four | G | Peak | Rise | tE (days) | Earth-motion signal piE |
|---|---|---|---|---|---|
| Gaia22egv | 18.8 | 8 Jan 2023 | 2.5 mag, ten times | 68 ± 2 | 0.26 ± 0.03 |
| Gaia23bae | 18.0 | 21 Apr 2023 | 2.8 mag | 71 ± 1 | 0.10 ± 0.02 |
| Gaia23cvq | 20.0 | 9 Oct 2023 | 2.1 mag | 80 ± 6 | 0.34 ± 0.04 |
| Gaia23crp | 18.6 | 14 Nov 2023 | 0.8 mag | 114 ± 14 | 0.20 ± 0.03 |

In these four the curve is slightly lopsided in just the way Earth's trip around the Sun would make it. That is good support for lensing.

**What could still be wrong:** nobody has looked at spectra, so a few may be unusual variable stars. The 19 seen by Gaia alone rest on 5 to 12 bright visits each. No lens has been weighed. If the lens moves at a typical speed (3 to 8 thousandths of an arcsecond a year, our assumption), Gaia23bae's would weigh about 0.7 to 1.9 Suns and adds almost no light. That makes it worth a look as a dead star, but it is only a guess.

**Is it new?** Not on the OGLE, KMTNet or ZTF lens lists, in VSX, in Gaia's DR4 lensing list or on Skydex. Couldn't check: SIMBAD, the Transient Name Server, MOA and the microlensing follow-up site. OGLE was closed for most of 2020 to 2022.

**Skydex-worthy:** yes, as a batch of 34 candidates.

## Worth following

- Spectra of the 13 strong stars. They should look like ordinary stars.
- Gaia23bae and Gaia23crp for the lens mass, when Gaia DR5 publishes the later positions.
- Four 2025 brightenings in ZTF look like lenses and match no OGLE or KMTNet event: ZTF25aanzxdg, ZTF25abmkaii, ZTF25aajzquy, ZTF25aargdhd. The ALeRCE service had already tagged them as lensing, so they are not in the batch.

## Tips

- Gaia's alert list (gsaweb.ast.cam.ac.uk/alerts/alerts.csv) has a comment for each alert. Always match against it before calling a lensing event new.
- With both telescopes, allow for Earth's motion. Fits that seemed to need a bright neighbour often no longer did.
- ZTF lens lists: Zhai et al. 2025 tables are at Zenodo 13829674.

## Data credits

We acknowledge ESA Gaia, DPAC and the Photometric Science Alerts Team (http://gsaweb.ast.cam.ac.uk/alerts). ZTF light curves came through SNAD (Malanchev et al. 2023). OGLE and KMTNet were used only as event lists to match against; none of their brightness measurements are used here.
