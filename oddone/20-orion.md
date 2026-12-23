# oddone hunt 20: Orion

23 Dec 2026, card oddone@40, seed 445912208. Patch RA 74.520 Dec +8.101 (b -20.7), 496 Gaia stars. Scores are flat at the top: 4.8, 4.7, 4.1, 4.1, 4.0.

**Pick:** the second, Gaia DR3 3290233123862372352 / TIC 450024927 (4.7). A Sun-like star, G 12.5, RUWE 7.5 in DR3 and 22.9 in DR4.

**What Gaia lists:** DR3 has only an acceleration (Acceleration9). DR4 has no entry in nss_two_body_orbit or nss_masses, but rvs_two_body_orbit has a 2318 +- 39 d orbit (e 0.149, i 30.2). Nothing lists a partner mass.

**Our result (unconfirmed):** one orbit fits the 68 DR4 position visits down to the noise (leftover 0.035 mas, from 2.5 mas without an orbit; chi2 per degree of freedom 1.00).

- Period 6.46 yr (95% 6.16-6.97), e 0.155, i 29.5, a0 6.43 mas, parallax 3.10 mas (322 pc; DR4's own 3.96 is biased by the wobble).
- Partner 0.92 Msun if dark (95% 0.85-0.99, main star 0.98 +- 0.06 from Gaia). Any light from the partner makes it heavier.
- One ordinary star is ruled out: it would be too bright to give so large a wobble (0 of 4,000 draws).
- Two equal ordinary stars of about 0.55-0.65 Msun each still work in about a third of the draws.
- The star is slightly too red in the infrared (G-Ks +0.07, neighbours scatter 0.03; about 2 sigma). That mildly favours the pair. A white dwarf would add no red light.
- GALEX: no extra near-ultraviolet, so no very hot white dwarf. The limit is rough.

So: a heavy white dwarf or a close pair of small stars, undecided. A sharp infrared spectrum, or speeds over a full orbit, would help.

**Method check:** the same code on five stars with published DR4 orbits of 5.6-6.4 yr gave the mass function to within 4% each time.

**TESS, sectors 5, 32, 98:** no dips (1.30 d, 1.01x flipped). Planted 4 Earth radii 10 of 10, 3 Earth radii 3 of 10.

## Other stars in the patch

- 3288723876651377664 (4.8, listed as a pulsator): its position errors follow Gaia's scan direction, so it is likely an unresolved close pair.
- 3289493083816730624 (4.1, metal-poor, 121 d speed orbit): a single 121 d orbit did not explain its position wobble in a quick fit. Worth a follow-up.

## Tips

- Look in gaiadr4.rvs_two_body_orbit too: it holds orbits that nss_two_body_orbit leaves out.
- High RUWE with no DR4 orbit can mean a period longer than Gaia's 5.4 years of data. The visit positions can still give the orbit.
- [gams-triage.org](https://gams-triage.org/) sorts DR4 position orbits by likely partner, with a TAP service. It covers only orbits Gaia published, so this star is missing.
- Read source ids as integers: pandas `iterrows` turns them into floats and changes the last digits.

Report: https://starhunter.fun/result/134. SIMBAD and Gaia epoch photometry couldn't be checked. Skydex not searched, nothing submitted. Working folder: `oddone-hunt-orion/`
