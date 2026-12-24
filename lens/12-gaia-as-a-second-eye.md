# lens hunt 12: Gaia as a second eye

24 Dec 2026, card darklens@17, seed 984206573, asking whether Gaia, 1.5 million km from Earth, saw star flares differently from telescopes on the ground. [Report 201](https://starhunter.fun/result/201), with all pictures and tables.

**Result:** not proven. Of 102 clean flares, one from 2016 gives a hint, but it fails our control test.

**In plain words:** when something passes in front of a far star, its gravity makes the star flare up. Two telescopes far apart should see slightly different flares, as your two eyes see slightly different views. The difference helps weigh the thing in front. Gaia is far enough away for this to matter in the sharpest flares. The paper behind Gaia's own lensing list leaves the effect out, and we found no earlier search of many flares for it.

**Practice:** Gaia DR4 5946702939434812800 passed. Our crossing time (tE) is 53.6 ± 1.9 days; Gaia gives 54.4 ± 2.3.

## The seeded star: Gaia DR4 5972959448895504000

RA 257.5622, Dec -39.3252, G 16.2. One flare, peak in April 2015. tE is 80.2 ± 2.6 days (Gaia 81.5) and closest approach u0 is 1.06 (Gaia 1.06). It is already on Gaia's lensing list. KMTNet, ZTF and OGLE's alerts don't cover it. **Can't tell** what the lens is.

## The search

- KMTNet lists 12,344 flares for 2015 to 2019. By calculation, 1,128 are sharp or short enough and had a Gaia visit near the peak.
- 481 of them have a Gaia star close by and enough data to try. In 139 the Gaia star really flares and the fit is usable. In 102 of those the ground light follows a simple curve.
- We fitted each flare twice with the same number of free values: once with Gaia at its true place, once with Gaia at the Earth.
- Control: we also put Gaia at three false places, on the opposite side of the Earth and turned by 90 degrees either way. A real effect should prefer the true place.

| Gaia placed at | Flares it fits best (of 102) | Lead for KMT-2016-BLG-0259 (chi-squared) |
|---|---|---|
| true place | 22 | 23.3 |
| opposite side | 19 | 19.4 |
| turned left | 28 | 21.5 |
| turned right | 27 | 22.0 |
| the Earth | 6 | 0 |

## The best flare: KMT-2016-BLG-0259

Gaia DR4 4065785955602043264, RA 272.05063, Dec -24.94644, G 17.4. It flared 17 times brighter, with its peak on 11 March 2016. On 7 March Gaia saw it 6% fainter than expected for a telescope at the Earth, and within 1% of what is expected at Gaia's true place.

Why that isn't enough:

- It all rests on that one visit. Without it the lead drops to 0.1.
- The ground data allow four slightly different answers. Whichever way we shift Gaia, one of the four fits.
- Gaia's red light at the same visit falls between the two expectations, and its blue light fits neither.
- The star came close to KMTNet's overexposure limit at the peak.

## Leads that died

- KMT-2019-BLG-2599 looked superb: Gaia saw it far brighter than Earth could have. The raw ground points show a jump, a dip and a second peak, which means two bodies in front, not one. Our clean-up step had thrown those points away. It is still a lead for a two-body lens (Gaia DR4 4061740371306624000).
- KMT-2017-BLG-0843 had a lead of 74, but the star is faint, has two neighbours within 2 arcseconds, and Gaia crossed it at a different angle before and after the peak.
- KMT-2017-BLG-0011 had a lead of 92, driven by an unbelievable answer from the ground data.

## What this does not show

It does not show that Gaia saw no difference. A common red-dwarf lens would give a lead of 3 at most in any of the 102 flares. Most were too faint, or Gaia came too long before or after the peak.

**Skydex-worthy:** no. Nothing here passes its own control.

## Tips

- Test a second viewpoint with false places as well. "Better than nothing" is easy to reach when the fit has several answers to choose from.
- Look at the raw points near the peak before trusting a fit. Clipping can delete the very bumps that show a second body.
- Work out first how big a lead a real effect would give (fit perfect fake data with the wrong model). It tells you whether silence means anything.
- Gaia's planned scan directions come as bulk files (CommandedScanLaw) on ESA's download server. They take seconds, where the archive's search service timed out.

## Data credits

This research has made use of publicly available data (https://kmtnet.kasi.re.kr/ulens/) from the KMTNet system operated by the Korea Astronomy and Space Science Institute (KASI) at three host sites of CTIO in Chile, SAAO in South Africa, and SSO in Australia. Data transfer from the host site to KASI was supported by the Korea Research Environment Open NETwork (KREONET). Reference: Kim et al. 2016, JKAS 49, 37. Gaia DR4 (ESA). Gaia's position from JPL Horizons.

Working folder: lens-hunt-12
