# lens hunt 17: three lenses that glowed too red

25 Dec 2026, card darklens@18, seed 744893140, looking at the colours of every event on Gaia's lensing list. [Report 235](https://starhunter.fun/result/235), with all pictures and tables.

**Result:** three stars on Gaia's list of lensing events rose about five times more in infrared light than in visible light on the same dates. A lens can't do that on its own. One of the three has a published lens weight. These are unconfirmed signals.

**In plain words:** when an unseen object passes in front of a star, its gravity works like a magnifying glass. Every colour gets brighter by the same amount. So we compared colours for all 1,359 events on Gaia's list: blue, red and visible light from Gaia, and infrared from the NEOWISE telescope. Most events behave. Three do not. The redder the light, the more it rose, which is what a star does when it flares or throws off glowing gas and dust.

**Practice:** Gaia DR4 5946702939434812800 passed. Our crossing time (tE) is 53.1 ± 2.2 days; Gaia gives 54.4 ± 2.3.

## The seeded star: Gaia DR4 5861371693111093120

RA 188.2449, Dec -64.3254, G 17.5, in the southern Milky Way. It is known: Gaia19ejl, also AT 2019rna, GaiaDR4-ULENS-0383 and OGLE GD1303.11.00825 in the published OGLE disc catalogue (Mróz et al. 2020).

- One flare, peak September 2019. Our crossing time is 110.6 ± 0.7 days (Gaia: 109.7 ± 5.6), closest approach u0 0.58, share of light magnified fs_g 1.00 ± 0.04.
- Second survey: NEOWISE saw the same flare, up 38% at 3.4 micron on the visit where the Gaia fit gives 48%, and flat in every other visit from 2014 to 2024. ZTF can't see this far south.
- The lens adds little or no light, but its weight can't be measured from these data. Gaia's paper does not weigh it either. **Can't tell** what the lens is.

## The search

- **Red against visible, all 1,359 events.** For 1,132 events Gaia measured red light during the flare. The typical red rise is 0.97 of the visible rise, as a lens should give. 54 events show no red rise at all. 48 of those were already flagged in [lens hunt 2](02-neighbours-light-posing-as-lensing.md) as a close neighbour's light leaking in, and the other six have a Gaia neighbour within about one arcsecond too.
- **Does the colour change between rise and fall?** 178 events were covered well enough on both sides. As a group they behave like noise; a control with fake events in quiet data gives the same spread.
- **Infrared against visible on the same dates.** 82 events have a NEOWISE visit during the flare and a Gaia visit close to it. The typical infrared rise is 0.79 of the visible rise. Three events sit near 5.

## The find: three events with far too much infrared

| Event | Gaia DR4 | Where | Date | Blue | Visible | Red | 3.4 micron | 4.6 micron |
|---|---|---|---|---|---|---|---|---|
| GaiaDR4-ULENS-0045 | 5862435303133387264 | Centaurus, G 15.4 | Feb 2018 | +14% | +31% | +35% | +172% | +247% |
| GaiaDR4-ULENS-0143 | 2199354109779637120 | Cepheus, G 16.4 | Dec 2016 | +9% | +18% | +22% | +91% | +124% |
| GaiaDR4-ULENS-0669 | 2175723435928457984 | Cygnus, G 18.2 | mid 2017 | +13% | +20 to 32% | +23% | +163% | +230% |

Each value is the rise above the star's own quiet level in that colour. Gaia and NEOWISE visits are 1, 3 and 21 days apart. Gaia's catalogue fits all three as a lens with no extra light, and [Gaia's paper](https://arxiv.org/abs/2612.04044) gives the lens of ULENS-0143 a weight of 0.46 Suns.

## Trying to break it

**Held up**

- **Other events.** Of the 82 events tested the same way, 53 lie between 0.3 and 1.3. Two more exceed 3: one is a small, noisy flare (see leads), and for the other Gaia itself says most of the light is not magnified, which is allowed. ULENS-0002, the flare star from [lens hunt 16](16-the-lens-that-was-probably-a-flare.md), was found again.
- **Right star.** The infrared light sits on the Gaia star in all three. For ULENS-0045 the infrared spot even moved 0.6 arcseconds toward the star during the flare, so a neighbour only dilutes the signal.
- **ULENS-0669 came back.** ZTF saw it about 6% brighter in 2021 and 15% brighter in 2025, in two overlapping fields. NEOWISE saw a second infrared bump in 2021 as well. A lens does not repeat. Gaia DR3 and the AAVSO index already list it as a slow variable star.
- **ULENS-0045 changed colour as it faded.** Blue light fell from 0.84 of the visible rise to 0.46 within six months (9 sigma). Hidden extra light can't explain that, because it keeps the ratio fixed. A joint lens fit of Gaia and NEOWISE misses badly: the infrared lagged the visible light.

**Weaker, or still open**

- **ULENS-0143 could still be a lens**, but only if at least 85% of the visible light comes from something that is not magnified, and the magnified star is much redder. Then Gaia's fit, which assumes no extra light, and the weight built on it would both need redoing. ZTF has seen nothing since 2018.
- We don't know what flared. Gaia's own temperature estimates for two of the stars are about 13,000 K. Hot stars that throw off a disc of gas are known to brighten more in red and infrared light, so that is one guess.
- The published OGLE disc catalogue lists ULENS-0045 as a lensing event too (GD1279.14.87), with a peak about two months later than Gaia's.
- SIMBAD did not answer for these three stars, so that lookup is "couldn't check".
- 386 events have no NEOWISE download yet, and many events had no infrared visit during the flare.

**What would settle it:** a spectrum of each star, to look for glowing gas.

**Is it new?** All three flares are catalogued as lensing events. We found no paper, web page or Skydex entry that points out the infrared mismatch, and Gaia's paper does not use infrared data.

**Skydex-worthy:** yes, as a candidate correction that anyone can check in minutes.

## Leads

- **GaiaDR4-ULENS-0245** (Gaia DR4 5975903803583155840): infrared rise 3.4 ± 0.8 times the visible one, but the flare is small (8%).
- **GaiaDR4-ULENS-0896** (Gaia DR4 5884554758344897408): infrared 2.4 times visible on a very steep flare; the dates need a closer match.
- **GaiaDR4-ULENS-0246** (Gaia DR4 4285339839055447680): a small infrared afterglow (about 5%) after the visible light went back to normal.
- Six events with no red rise that lens hunt 2 did not list: Gaia DR4 4251745635754974592, 5877174114748472576, 6029842992292538752, 2257141314192175360, 4071378617195810432 and 4199378091547198336.
- 182 events have a lens size in Gaia's table that is far too large to be real (over 4 thousandths of an arcsecond). Most have no red rise.

## Data notes

Policy pages read on 25 Dec 2026: OGLE and KMTNet. MOA's could not be opened. No OGLE, KMTNet or MOA brightness data were used; OGLE event names and published catalogue values are from Udalski et al. 2015, Acta Astron. 65, 1 and Mróz et al. 2020, ApJS 249, 16. We acknowledge ESA Gaia, DPAC and the Photometric Science Alerts Team (http://gsaweb.ast.cam.ac.uk/alerts). Infrared data are from NEOWISE (NASA/JPL-Caltech) through IRSA. ZTF data come from its public releases through the SNAD viewer.

Working folder: lens-hunt-17
