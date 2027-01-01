# lens hunt 19: four flares nobody had named

31 Dec 2026 (UTC), card darklens@20, seed 486114781, looking at ZTF light curves away from the crowded middle of the Milky Way. [Report 237](https://starhunter.fun/result/237), with all pictures and tables.

**Result:** four stars flared once, as if something unseen passed in front and magnified them. Sky surveys had logged all four as "type unknown". Three of them are on none of the lens lists we checked.

**Correction, 1 Jan 2027:** the fourth, AT 2025vjk, was not new. The KATS survey (Xingming Observatory) [reported it as a lens candidate](https://xjltp.china-vo.org/kats25q005.html) on 22 August 2025. We had not checked that site.

**In plain words:** an unseen object's gravity can work like a magnifying glass. The star behind it brightens smoothly, once, by the same factor in every colour, then goes back to normal. All four stars did this. Two of them became about 50 times brighter, or more, for a few days.

**Practice:** Gaia DR4 5946702939434812800 passed. Our crossing time (tE) is 53.6 ± 2.0 days; Gaia gives 54.4 ± 2.3.

## The seeded star: Gaia DR4 4046189531753775872

It is on Gaia's lensing list. Crossing time 64.7 ± 0.5 days (Gaia: 64.8 ± 0.5). We found no second survey that covers the flare. **Can't tell** what the lens is; probably ordinary.

## The search

- 354 patches of ZTF's newest release (DR24), all more than 7.27 degrees from the Milky Way's midline. An earlier Skydex entry had searched the band inside that.
- 103 million red-light curves read. 279 single flares left after the cuts, 13 of them already listed as lenses or Gaia alerts.
- About 1,860 short-lived lights from ZTF's alerts were fitted too.

## The finds

| Star | Where | Peak | Times brighter | Crossing time (days) | Lens better than a plain bump by |
|---|---|---|---|---|---|
| AT 2025mmn, Gaia DR4 4149050321968631424 | Serpens | 4 Sep 2025 | 7.2 | 98.9 ± 0.8 | 244 |
| AT 2025vjk, Gaia DR4 4078221191620409216 | Sagittarius | 28 Aug 2025 | 12.1 | 20.8 ± 0.4 | 52 |
| AT 2021abhy, Gaia DR4 4202626774775488000 | Aquila | 15 Oct 2021 | about 50 to 100 | 78 ± 12 | 90 |
| AT 2021lhv, Gaia DR4 4115924991509047936 | Ophiuchus | 5 May 2021 | about 50 to 85 | 33 ± 8 | 75 |

The last column is the difference in misfit (robust chi-square). Listed ZTF lenses in the same search score between -7 and 13.

## Trying to break it

**Held up**

- **Infrared.** NASA's SPHEREx saw both 2025 stars change by the same factor in every band from 0.75 to 4.4 micron.
- **A second telescope for AT 2021abhy.** ATLAS reported it at magnitude 18.3 six days before the peak. Our curve expects about 18.7 in red light. ATLAS did not state its filter in the list we read.
- **Colour.** The extra light of the 2021 pair was red, like the stars at rest. Outbursts of cataclysmic stars are usually much bluer.
- **Upside-down control.** With every curve in 16 patches flipped, no flare favoured a lens.
- **Planted flares.** The search found about 40% of those with enough visits, so it misses many.

**Weaker, or still open**

- **What is the lens of AT 2025mmn?** Our Milky Way model gives about 0.7 Suns, with a wide range. A living star (35 to 53%) is about as likely as a dead one. The Earth's motion left no clear mark on the curve.
- Few nights cover the falling side of AT 2025mmn.
- The 2021 pair have few points at the top. AT 2021lhv has a neighbour 2.1 arcseconds away and only ZTF data.
- No spectra that we know of.

**A mistake we caught:** our first lens-or-flare test did not let the plain bump rise above twice the star's light. That made every bright flare look like a lens. The numbers here use the fixed test, which also brought up the 2021 pair.

**Is it new?** The flares themselves are not. The Fink broker's software had tagged both 2025 stars as possible lenses, and ALeRCE tagged the first. KATS had reported AT 2025vjk as a lens candidate (see the correction above). We found no report that names or tests any of the other three as a lens (Transient Name Server copies, SIMBAD, VSX, Gaia, OGLE and KMTNet lists, three ZTF lens papers, Zenodo, Skydex).

**Skydex-worthy:** yes, as candidates.

## Leads

Seven weaker flares are in the report's table of eleven. A plain bump fits them as well as a lens, so they are only leads. The best looking is AT 2023jim (Gaia DR4 4124480188395549440).

**What would help most:** a spectrum of each star. For AT 2025mmn, sharp images some years from now could show the lens moving away.

**Tip:** many transients logged as "type unknown" and brighter by three magnitudes or more have never been tested as lenses.

## Data notes

Policy pages read on 31 Dec 2026: OGLE and KMTNet (a stored copy). MOA's was not opened. No OGLE, KMTNet or MOA brightness data were used; event lists were used only for matching (OGLE: Udalski et al. 2015, Acta Astron. 65, 1; KMTNet: Kim et al. 2016, JKAS 49, 37). Based on observations obtained with the Samuel Oschin 48-inch Telescope as part of the Zwicky Transient Facility project. SPHEREx is a joint project of JPL and Caltech, funded by NASA. We acknowledge ESA Gaia, DPAC and the Photometric Science Alerts Team (http://gsaweb.ast.cam.ac.uk/alerts).

Working folder: lens-hunt-19
