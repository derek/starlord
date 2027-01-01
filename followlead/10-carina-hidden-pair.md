# followlead hunt 10: a 2.2-Sun dark partner that looks like two stars, in Carina

1 Jan 2027 (UTC), card followlead@33, lead 380. [Report 265](https://starhunter.fun/result/265), with all pictures and tables.

**Verdict:** explained, as a candidate. Gaia DR4 5253746078319030400 (TIC 460528978, G 13.0, a red giant) has an unseen partner that Gaia weighs at 2.2 Suns, heavy enough to hint at a neutron star or black hole. Small dips every 11.9 hours run early and late in step with the partner's five-year orbit. So the dips come from the partner, and the partner looks like two ordinary stars that hide each other.

**Already known:** Gaia's orbit, the dips, and the star's place on [Skydex's list of 339 candidate triples](https://skydex.org/gaia-dr4-bh-impostor-triples), marked untested. Boubée's search ([Zenodo 25597508](https://zenodo.org/records/25597508)) fitted it and rejected it. **New, as far as we could check:** the timing test, and the weights of both sides.

| | |
|---|---|
| Outer orbit | 1,807 days (1,793 to 1,820), eccentricity 0.47, tilt 103 degrees |
| Close pair | one turn every 0.49787 days, two unequal dips (2.2% and 1.0% in Gaia) |
| Delay size | 13.2 +- 0.6 minutes, opposite in sign to the giant's own motion |
| Giant | 1.10 Suns (0.99 to 1.21) |
| Hidden pair | 1.65 Suns (1.51 to 1.81) |

What we tested:

- **A steady clock:** 14 dip times from eight TESS sectors (2019 to 2026) rule it out, chi2 508. With Gaia's published orbit added it is 6.8.
- **A blind forecast:** fitted without the last sector, the orbit predicts it to 0.6 and 0.2 minutes (+- 2.1). A steady clock misses by 5.
- **Each dip alone:** 13.4 +- 1.0 and 12.2 +- 2.2 minutes.
- **Random orbits:** 0.16% of 20,000 fit as well.
- **The bright neighbor 5 arcsec away:** TESS can't separate it, but Gaia can, and Gaia's 93 visits show the dips in the giant itself.
- **Color:** the dips are deeper in blue light, so the hidden light is bluer than the giant. That fits warm, ordinary stars.
- **Gaia's weights (1.94 and 2.20 Suns):** they would need a delay of 17.4 minutes. Ruled out.
- **Distance:** the orbit's size needs a parallax of 0.377 mas. That matches Gaia's own suggested correction (0.380), not its raw value (0.315).

**Doubts:** no spectrum shows the pair's own light, and a dead star inside the pair is not strictly excluded. Gaia's visits alone are a weak test of the delay. The pair outweighs the giant, though the heavier star should have aged first. That may mean gas was passed between the pair's stars, which is a guess.

**What would settle it:** dip times in early 2028 should fall about 16 minutes before a steady clock says. The next earliest dips come around November 2028. A spectrum could show the two stars directly.

**Not checked:** NASA ADS. The TESS-EB list could not be checked either.

Skydex: a follow-up to the 339-triple entry is on Derek's fork, with code and tables. Working folder: `followlead-hunt-10/`

## Other leads looked at

- **Gaia DR4 6531184457235675904** (TIC 144397833, Phoenix): a 3.2-year orbit, partner of 1.1 to 1.7 Suns depending on distance. Our own fit of 84 Gaia visits agrees with the orbit. A tight pair of small stars would give only 1 to 3% of the light, so it can't be excluded. Still open.
- **CPD-33 2730** (Gaia DR4 5438289621720227584): 0.586 days, 110 km/s. It is 0.4 magnitudes brighter in the infrared than a near twin, so an ordinary cool partner is likely. Dropped.

## Tips

- For a giant in a triple, trust the orbit's size over the raw parallax. A small parallax error changes the weights a lot.
- Let the dip times, speeds and positions share one fit. No mass has to be assumed.
- Zenodo record pages can carry a parent ID. Take file links from the record's own API answer.
