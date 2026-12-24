# lens hunt 15: the bright star that was the lens

24 Dec 2026, card darklens@18, seed 806793910, looking for lenses we can actually see. [Report 215](https://starhunter.fun/result/215), with all pictures and tables.

**Result:** the flare Gaia19epm of September 2019 was already known. What seems new is who caused it: the bright, Sun-like star at that spot. It passed in front of a far red star and magnified it. Unconfirmed, but one sharp picture could settle it.

**In plain words:** gravity bends light, so a star passing in front of another works like a magnifying glass. Usually nobody ever sees the star in front. Here it is the brightest thing in the picture, so its distance and motion are known and it can be weighed.

**Practice:** Gaia DR4 5946702939434812800 passed. Our crossing time (tE) is 53.4 days; Gaia gives 54.4 ± 2.3.

## The seeded star: Gaia DR4 4048971261782646528

RA 272.9184, Dec -31.3253, G 17.0. It is on Gaia's lensing list. One flare, peak October 2015, crossing time 75.4 days (Gaia: 75.4 ± 2.2). OGLE listed the same flare as OGLE-2015-BLG-0862. Some of the light may come from a second star, and then the crossing time could be over 100 days. **Can't tell** what the lens is.

## The search

Gaia's DR4 lensing list has 1,359 events, and its fits leave out light from the lens. We took the 35 nearer ones with good distances and asked: is the star Gaia sees the lens itself? Most have too few points to tell.

## The find: Gaia19epm

Gaia DR4 2054551245900212096, also AT 2019sso. RA 304.85030, Dec +33.00672, in Cygnus. G 14.1, about 2,100 light-years away (parallax 1.535 ± 0.016 mas).

The flare was small and stronger in red light: about 6% in blue, 14% in white and 21% in red. A lens does not change colours, so two stars share the light: a bright yellowish one that stayed steady, and a faint red one that was magnified about 2.6 times.

| | Value |
|---|---|
| Weight of the near star, from its gravity | 0.73 Suns (0.56 to 0.94) |
| Weight from its light (TESS catalogue) | 0.94 Suns |
| Crossing time | 65 days |
| Size of the lens on the sky | 3.4 ± 0.2 thousandths of an arcsecond |
| Misfit | 2061 for 2106 points |

The far star is probably a red giant behind dust.

## Trying to break it

**Held up**

- **Infrared light we had not used.** The fit said the far star was magnified about 2 times on 21 October 2019, when NEOWISE looked. The star was 46% brighter at 3.4 micron and 49% at 4.6 micron. The other 20 visits in ten years were flat. That makes the far star about half of the infrared light, as a reddened giant should be. (Our first forecast had the visit three weeks too late. The numbers here use the real date.)
- **Position.** If the lens is left free and unseen, the flare still lands 5 ± 2 thousandths of an arcsecond from the bright star. The chance that a similar red star sits that close by luck is about 2 in 100 million.
- **Direction.** The Earth's own motion bends the curve, and the bend fits the star's true direction to within about 40 degrees. The opposite direction is worse by 350.
- **Fakes.** Thirty fake flares gave their weights back, though true 1-Sun lenses came back as 0.79 (median), a little low.

**Weaker, or still open**

- From brightness alone, 3 of 150 other stars in the field would fit as well. The case rests on all the tests together.
- An unseen companion of the star could share the lensing.
- Nobody has seen the far star separately.

**What would settle it:** a picture with adaptive optics in the K band. On 1 January 2027 the far star should be 0.140 ± 0.011 arcseconds away, toward the southeast (position angle 146 degrees), and about as bright as the near star in infrared. The gap grows by 0.019 arcseconds a year. If only one star is there, we are wrong.

**Is it new?** The flare is on Gaia's lists and in VSX. We found no paper, web page or Skydex entry that names the visible star as its lens. Couldn't check: SIMBAD (down) and archives of sharp images (the one we tried timed out).

**Skydex-worthy:** yes, as a candidate.

## Leads

- **Gaia DR4 5833417576398404352** (G 15.8, about 1,900 light-years, March 2019): the visible star fits as the lens, at about 0.64 Suns. Gaia data only, and a free unseen lens fits a little better.
- Gaia DR4 1819571454860230400 (red dwarf, February 2017): weak. Other models fit better.
- Gaia DR4 4071378617195810432: rejected. A neighbour's light, not a lens signal.
- About 5,200 Gaia alerts lie away from the Milky Way band. Nobody here has searched them for lenses yet.

## Tips

- When a flare is redder than the star, ask whether the star you see is the lens.
- NEOWISE is a good second eye: a faint red far star can be half of the infrared light.
- SIMBAD, IRSA's TAP service and MAST were down or slow today. IRSA's older Gator service worked.

## Data credits

We acknowledge ESA Gaia, DPAC and the Photometric Science Alerts Team (http://gsaweb.ast.cam.ac.uk/alerts). Gaia, ZTF, NEOWISE, 2MASS and Pan-STARRS data were used. OGLE event name only: Udalski et al. 2015, Acta Astron. 65, 1. No OGLE, KMTNet or MOA photometry was used.

Working folder: lens-hunt-15
