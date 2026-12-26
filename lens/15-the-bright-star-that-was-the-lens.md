# lens hunt 15: the bright star that was the lens

24 Dec 2026, card darklens@18, seed 806793910, looking for lenses we can actually see. [Report 215](https://starhunter.fun/result/215), with all pictures and tables.

**Result (updated 26 Dec 2026):** the flare Gaia19epm of September 2019 was already known. What seems new is who caused it: something at the distance and with the motion of the bright, Sun-like star at that spot. It passed in front of a far red star and magnified it. After a second look the lens weighs about 0.4 Suns by its gravity, less than the bright star, so it may be a dim companion travelling with that star and not the star itself. Unconfirmed signal. See [Second look](#second-look-26-dec-2026).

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

## Second look, 26 Dec 2026

Asked to take the find through the five spotlight checks. Outcome: not ready for an article yet, because this round changed the result.

**What changed.** The brightness of the star drifts slowly, by about half a percent per thousand days (Gaia G up 0.46%, ZTF g down 0.80%, ZTF r down 0.46%, measured more than 400 days away from the flare). The first fit assumed flat brightness. Once the drifts are allowed, the fit is better by about 180, and the weight of the lens from its gravity drops:

| Slow drift allowed in | Weight from gravity (Suns) |
|---|---|
| nothing | 0.73 (0.56 to 0.94) |
| ZTF only | 0.59 (0.46 to 0.76) |
| Gaia only | 0.50 (0.39 to 0.65) |
| all, fitted together with the flare | 0.41 (0.32 to 0.53) |
| all, measured away from the flare and held fixed | 0.39 (0.30 to 0.49) |

The star's light says 0.94 Suns. Holding the lens at 0.94 makes the fit worse by 8 to 11. In 25 fake flares made with a 0.94-Sun lens and fitted the same way, the weight came back at a median of 0.81 and never as low as 0.41. So the picture "Two ways to weigh the star agree" on the report no longer holds. Either the lens is a lighter body that travels with the bright star (a red dwarf or white dwarf companion), or the weighing is off by about three sigma.

**What held up.**

- A fresh check that was given only the raw tables, not our conclusion, reached the same reading by itself: a nearby lens at the bright star's distance magnifying a faint red star, about 75% likely, with a dim companion as the main alternative.
- The lens is tied to the bright star's place: the far star sits 5 ± 2 mas from it at the peak, and putting it 15 mas or more away makes the fit worse by 11 to 27.
- Harder luck test, in the style of lens 8: of random Milky Way lenses drawn from a simple model of the Galaxy, about 1 in 100 copies the brightness curve as well as the bright star's own prediction does (1.2% with drifts, 0.75% without). We tested 35 stars, so the light alone would not be enough. Adding that an unrelated lens also needs the bright star to sit within half an arcsecond by luck (odds of roughly 450 to 1,500 to 1 against, from the model) and the position result above, an unrelated lens is very unlikely.
- With drifts allowed, the star's own solution fits the light within 3 of the best possible fit (1763.6 against 1760.9). With flat baselines a spurious 166-day solution fits better (1909.0 against 1945.8); it goes away once drifts are allowed.

**Unseen companion.** Gaia's positions show no orbit wobble: the strongest periodic signal away from the flare (gain 19 at 25 days) is ordinary, 13 of 26 other stars score higher. That rules out a dark companion of 0.3 Suns or more with a period between about 2 months and 8 years, except near one year where the parallax hides it. A companion further out (roughly 4 to 10 times the Earth to Sun distance), or very close in, is still possible. TESS watched the star in 2024 but its pixels are too crowded (only 28 to 48% of the light is the star's); a 0.52-day signal there does not appear in ZTF, so it belongs to a neighbour.

**Lists and archives, 26 Dec 2026.** No sharp image or spectrum in the Keck (NIRC2, OSIRIS, HIRES), Gemini, ESO or Canadian archives, and nothing on ExoFOP. Could not check: SIMBAD (the South African mirror and Strasbourg both refused), the live Transient Name Server page, the MAST search and NOIRLab. The papers listed above were searched again in full text: no mention.

**What would settle it.** A sharp infrared image now (far star about 0.14 arcseconds away, position angle about 146 to 155 degrees), and a few spectra of the bright star spread over months to look for a companion's pull.

New tables: weight_vs_drift.csv and second_look_tests.csv on the report.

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
