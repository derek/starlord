# lens hunt 14: an unseen lens in a slow flare

24 Dec 2026, card darklens@18, seed 221891822, looking for heavy, dark lenses among the longest flares KMTNet saw from 2021 to 2025. [Report 207](https://starhunter.fun/result/207), with all pictures and tables.

**Result:** no clear black hole. The best lead is KMT-2022-BLG-0337, a flare in 2022 that lasted most of a year. The thing that caused it may be a dead star, but a dim ordinary star is not ruled out. Unconfirmed.

**In plain words:** when something passes in front of a distant star, its gravity works like a magnifying glass and the star flares. Heavy things make slow flares. During a slow flare the Earth also moves around the Sun, which bends the curve a little, and that bend helps to weigh the thing in front.

**Practice:** Gaia DR4 5946702939434812800 passed. Our crossing time (tE) is 53.7 ± 3.9 days; Gaia gives 54.4 ± 2.3.

## The seeded star: Gaia DR4 4045941965468795904

RA 275.5786, Dec -32.4420, G 18.9. It is on Gaia's lensing list. One flare, peak February 2019.

| | Ours | Gaia |
|---|---|---|
| Crossing time (tE) | 105 ± 4 days | 90 ± 19 days |
| Closest approach (u0) | 0.65 | 0.66 |
| Share of light from the far star | 1.0 (upper limit of the fit) | 0.97 |

No second telescope covers it: it is too far south for ZTF, and we did not find it in the KMTNet or OGLE lists of 2018 and 2019. Gaia's weight-related size carries its own warning flag, so we did not use it. **Can't tell** what the lens is.

## The search

KMTNet lists more than 14,000 events for 2021 to 2025. We fitted the 1,382 long, bright ones that had data, with and without the Earth's motion. A heavy lens needs a long crossing time and a small Earth-motion effect. KMT-2022-BLG-0337 stood out, because its effect was the best limited of the slow ones.

## The lead: KMT-2022-BLG-0337

RA 265.89996, Dec -22.04884. The star is Gaia DR4 4117086728670303744, G 19.1. It became about six times brighter and peaked on 18 July 2022.

| | Value |
|---|---|
| Crossing time (tE) | about 160 days (135 to 209) |
| Earth-motion effect | about 0.17 (0.05 to 0.25), or 0.37 (0.08 to 0.54) if the cameras drift slowly |
| Misfit with the Earth's motion | 529 for 542 points |
| Misfit without it | 749 |

**How heavy?** A model of the Milky Way gives about 0.7 Suns, but anything from 0.15 to 11 Suns fits. We then asked whether an ordinary star of the right weight could hide in the light we see at rest.

| What the lens could be | Chance |
|---|---|
| White dwarf | 37 to 48% |
| Ordinary star | 21 to 38% |
| Neutron star | 15 to 26% |
| Black hole | 2 to 23% |

The ranges come from four versions of the fit. Other fair assumptions about dust, hidden light and the number of dead stars move the ordinary star's chance between 17 and 55%.

## Trying to break it

**Held up**

- **A second telescope:** ZTF in California saw the same single rise in red light, and a flat star from 2018 to 2021 and from 2023 to 2025.
- **Colour:** the flare did not change colour, as a lens should do.
- **The right star:** the extra light came from the Gaia star, not from a neighbour.
- **The Earth's motion:** it improves the fit by about 220. The best of 160 fakes without it gained 20.
- **The crossing time:** in 160 fakes with known answers it mostly came back between 4% too short and 17% too long. It stays long in every other model we tried.

**Did not hold up, or still open**

- **The weight:** in the same fakes the Earth-motion effect came back poorly. Ours could truly be anywhere from 0.04 to 0.33.
- **Slow drift of the cameras** explains the bend less well (misfit 553), but not hopelessly.
- **Two source stars** passing one lens fit with 544, or 530 with drift. If that is the answer, the weight does not hold.
- **The strict black-hole rule** (Gould's cut) is not met.
- A lens with a companion was not tested. Nothing is left over that calls for one.

**What would settle it:** a very sharp image some years from now. An ordinary star would show up beside the far star, and a dead one would not.

**Is it new?** The flare itself is on KMTNet's public list. We found no paper or list that weighs its lens: not in VSX, the published ZTF lens tables, Gaia's alerts and lensing list, or Skydex. Couldn't check: SIMBAD (down) and MOA.

**Skydex-worthy:** not yet, because the ordinary explanation is not ruled out.

## Leads

- **KMT-2021-BLG-0058** (also Gaia21awi): a bright red giant, crossing time about 110 days. Its glare hides any lens, so only a better Earth-motion measurement can help. Gaia's alert light curve covers 2014 to 2023.
- KMT-2021-BLG-0043, KMT-2022-BLG-0421, KMT-2025-BLG-0833, KMT-2024-BLG-0243 and KMT-2021-BLG-0164: crossing times of about 130 to 190 days, but each lens is an ordinary star with a chance of about 2 in 3 or more. No light test was done for them.

## Tips

- A long flare weighed from KMTNet alone says little about hidden light, because KMTNet measures changes and not the total. ZTF gives the total.
- Rescale the error bars before you compare models. Without that, the misfits here were twice as large and the answer looked far surer than it is.
- KMTNet gives peak dates from 2023 on with a different starting day. Subtract 50,000.

## Data credits

This research has made use of publicly available data (https://kmtnet.kasi.re.kr/ulens/) from the KMTNet system operated by the Korea Astronomy and Space Science Institute (KASI) at three host sites of CTIO in Chile, SAAO in South Africa, and SSO in Australia. Data transfer from the host site to KASI was supported by the Korea Research Environment Open NETwork (KREONET). KMTNet: Kim et al. 2016, JKAS 49, 37. OGLE event names only: Udalski et al. 2015, Acta Astron. 65, 1. No OGLE or MOA photometry was used. ZTF data came from IRSA. We acknowledge ESA Gaia, DPAC and the Photometric Science Alerts Team (http://gsaweb.ast.cam.ac.uk/alerts). Gaia, Pan-STARRS and VISTA (VIRAC2) data were also used.

Working folder: lens-hunt-14
