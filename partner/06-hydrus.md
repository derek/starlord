# partner hunt 6: an unseen partner that looks like two small stars, in Hydrus

1 Jan 2027 (UTC), card invisiblepartner@4, seed 287383769. [Report 256](https://starhunter.fun/result/256), with all pictures and tables.

**Result:** TYC 8489-512-1 (TIC 201753295, Gaia DR4 4714104568778128256, G 11.6, 1,700 light-years) is swung around every 478 days by something too faint to see that weighs about 1.37 Suns. Small dips in its light come up to 8 minutes early and 3 minutes late, in step with that orbit. So the dips come from the partner, and the partner looks like two small stars that hide each other, not a dead star. It is a candidate.

**Already known:** the orbit, Gaia's own partner weight (1.36 Suns) and the dips themselves. Boubée's search ([Zenodo 25597508](https://zenodo.org/records/25597508)) fitted this star too, but rejected it and left it out of its 426 triples. **New, as far as we could check:** the partner shown to be a pair, and both sides weighed without assuming any mass.

## The search

- 376 stars on the card's list: 44 strong, 71 fair, 261 weak. Practice on Gaia BH1 gave 8.7 Suns (speed) and 9.9 (wobble).
- Our 20: 2 strong, 1 fair, 17 weak. Only one of them comes near a line-up, and hunt 2 already used it.
- So we tried a new angle: 332 Gaia DR4 stars that have both an orbit and eclipses, timed in TESS. If the eclipses run early and late with the orbit, the eclipsing pair is in the orbit too.
- The pick came out of that. It is on the card's list (weak grade), but not one of our 20.
- Two earlier picks were dropped because others had published them: HD 165353 and TYC 2443-895-1.

## The pick

| | |
|---|---|
| Outer orbit | 477.56 days, eccentricity 0.54, tilt 74 degrees |
| Close pair | one turn every 10.7 hours, two dips of about 1.8% per turn |
| Delay | -5.95 +- 0.73 minutes (TESS and Gaia together) |
| Visible star | 1.15 Suns (0.90 to 1.45) |
| Hidden pair | 1.37 Suns (1.20 to 1.55) |
| Pair's share of the light | 4.7% (3.2 to 6.3) |

What we tested:

- **Second telescope:** Gaia's own 95 visits, without TESS, give about -7 minutes (-10.5 to -4.0). That alone is only a weak test.
- **One ordinary star of 1.37 Suns:** it would give about 47% of the light. Ruled out.
- **Two stars of 0.68 Suns:** they would give about 5%. Fits.
- **One dead star:** it can't make two dips per turn.
- **Color:** the dips are deeper in red light (1.30 +- 0.09 of the G dip) than in blue (0.75 +- 0.08), so the light that gets hidden is redder than the visible star.
- **The visible star as the eclipsing one:** the delay would have the opposite sign.
- **Neighbors:** nothing bright enough within 1 arcmin.
- **Luck:** 3 of 300 orbits borrowed from other stars fit as well, so about 1%.
- **Fakes:** the same delay planted 200 times came back 195 times.

**What it means:** some of Gaia's "dark companions" are just close pairs of small stars. This one is also listed near an eROSITA X-ray source, 10 arcsec away. Two fast-spinning small stars would explain that, but the match is not secure.

**What would settle it:** eclipse times near the next extremes. They should run earliest (7.6 minutes) around 22 February 2027 and latest (3 minutes) around 12 December 2027.

## Flash test

Not done. None of our 20 had a new, testable line-up, and a pair of ordinary stars would not make a flash. The eclipse clock replaced it.

## Leads

Eleven more stars pass the same test and are on neither big list (Boubée's 426, Roberts' 520). None was looked at one by one.

- **Gaia DR4 5253746078319030400** (TIC 460528978): 1,807 days, pair about 1.7 Suns, no borrowed orbit out of 120 fits as well. The strongest. Followed up in [followlead hunt 10](../followlead/10-carina-hidden-pair.md). Correction: it is on the Skydex list of 339 triples, as untested.
- **Gaia DR4 5873064591297236480** (TIC 294813982): 1,614 days, pair about 2.8 Suns.
- The rest: 346338126868321408, 420082371753210368, 1985802460304202240 (weak), 5405079972530144000, 5618389896929286912, 5651259492098778752, 5695928801251671680, 5709810955885090432, 5925933538427619584.

## Not checked

NASA ADS, and Gaia's visit spectra for the pair's faint lines.

## Tips

- Check three lists before anything else: Boubée's 426 (Zenodo 25597508), Roberts' 520 (Zenodo 25149326), and the Skydex list of 339 triples.
- For the star's own swing use its speed, not Gaia's wobble. The pair's light makes the wobble too small.
- Gaia's table can list half of the true period when both dips look alike.
- Gaia's own visits can test a delay seen in TESS.
