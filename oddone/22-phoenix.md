# oddone hunt 22: Phoenix

1 Jan 2027, card oddone@44, seed 989577613. Patch RA 357.729 Dec -44.645 (b -68.7), 183 Gaia stars. Scores run up to 6.0, median 0.5.

**Pick:** HD 223356, Gaia DR3/DR4 6531155251458042752 / TIC 144386733 (4.0, rank 6). A red giant, G 8.9, about 670 pc (2,180 light-years) away, with an unseen partner. Ranks 1 to 5 were passed over because they were close pairs or already listed.

**Known before:** Gaia DR4 lists the 803.6 d orbit (e 0.03) and weights of 0.87 and 0.52 Suns. ESO's public archive shows that a professional programme observed the star in 2026 as a weight calibrator. Those data are private until 2027 and were not used.

**What we added (unconfirmed):**

- Ringing in nine TESS sectors peaks at 9.83 microhertz. The same code on ten giants with published values (Hatt et al. 2023) has a median ratio of 0.98 and a scatter of 12%, so we use 12% as the error.
- With the star's size (19.2 Suns, from colour, brightness and distance), that gives a giant of 1.04 Suns (0.90-1.18) and a partner of 0.57 (0.53-0.62). This agrees with Gaia's own estimate; it is not sharper.
- Near a cerium line at 851.4 nm the giant looks like ten similar giants (11 mA against a median of 12). Four known barium giants show 68 to 144 mA. So there is no sign that the partner polluted it. That line is blended, so this is a test of pollution, not a cerium measurement.
- Comparing the orbit's size in km and on the sky gives a parallax of 1.505 +- 0.022 mas. That fits Gaia's value after its suggested correction (1.495) better than the listed 1.438.

**What the partner is:** most likely a white dwarf. The nearly round orbit at 804 days hints that the two stars once exchanged gas. A red dwarf of the same weight would be just as invisible, so this is open. An ultraviolet or sharp spectrum would settle it.

**Could not do:** measure the spacing of the ringing cleanly, which would give a second weight. Four Zenodo lists of Gaia DR4 binaries (25344573, 24886962, 24955466, 25120375) were not checked. No dips: the best period, 1.57 d, only ties the flipped light (1.02).

## Other stars in the patch

- **6531184457235675904** (1.7, rank 37): the best lead. A metal-poor giant on an 1,182 d DR4 orbit whose unseen partner comes out near 1.25 Suns. It could be a neutron star, a heavy white dwarf or a tight pair of small stars. Too faint (G 15) for Gaia's own speeds to help.
- 6531148276431490816 (6.0): DR4 splits it in two and cuts its parallax from 6.3 to 1.1 mas.
- 6531159305907179776 (5.2), 6531221458377710848 (4.9), 6531216927187723264 and 6531275716700100736 (4.0): listed DR4 orbits with light partners.
- 6531166006056159360, 6531162535722574976 (4.7) and 6531131715037217792 (4.0): the wobble follows Gaia's scan direction, fully or in part, so probably close pairs.

## Tips

- Test a big wobble against the scan direction (terms in 3 and 5 times the angle) before trusting it. It explained three of the top ten in minutes.
- Before quoting a ringing rate, run the same code on giants with published rates. Made-up data gave a 3% error; real giants gave 12%.
- Gaia's visit spectra, lined up and stacked, show barium-star pollution clearly at G 6 to 9.

Report: https://starhunter.fun/result/260. Skydex-worthy? Not yet: the partner's nature is open. Working folder: `oddone-hunt-phoenix/`
