# wide hunt 2: Camelopardalis

1 Jan 2027, card widetwins@31. The first wide hunt used up the nearby sky, so this one asked a different question of known and unknown pairs: two stars born together should spin alike, so when one spins far too fast, what is spinning it? Report: [starhunter.fun/result/251](https://starhunter.fun/result/251).

**Search.** 7,456 fast-spinning stars in the Gaia DR4 rotation table, whole sky, within 250 parsecs. 329 pairs (322 different fast stars) have a near twin at the same distance with the same motion. Gaia's visit-by-visit speeds were read for 16 stars. Nine fast stars have an orbit in their speeds.

**Pick:** PM J04427+6437 (Gaia DR4 482014593263080320), a red dwarf of 0.515 Suns, 150 light-years away, G 12.4. RA 70.6853 Dec 64.6275. Its twin is PM J04429+6438, 95 arcsec or at least 4,410 AU away. The wide pair is already in WDS.

- It circles something unseen every 0.95087 days, at 109.5 +- 2.0 km/s. 60 visits. The best of 40 shuffled copies reached 43% of the real signal.
- Gaia's positions, which are separate data, show the same orbit: chi-square 601 without it, 102 with it, 111 visits. The wobble is 1.01 +- 0.06 times the size predicted.
- The twin, tested the same way, shows neither.
- Tilt 67 +- 3 degrees, so the unseen object weighs 0.58 +- 0.03 Suns.
- It gives under 6% of the light (95%). A normal star of that weight would give about 63%, two small stars about 28%. Gaia's spectra show no second set of red-dwarf lines down to 1.2%.
- Most likely a cool white dwarf. Ultraviolet light allows one up to about 7,000 K, so dead for about 1.4 billion years or more.
- No eclipse in three TESS sectors, and none expected at this tilt. Spots turn in step with the orbit.

**Does not fit neatly:** Gaia gives the twin an 8.8-day spin, which looks young for a pair that old.

**Is it new?** The orbit is not in VSX (listed only as a spotted, turning star), SIMBAD, TOI, CTOI, the TESS eclipsing binaries, Gaia DR3 or DR4 orbit tables, Skydex, or 15 recent arXiv papers on hidden partners. Could not check: ADS full text, El-Badry 2021, and three Zenodo records from December 2026 that hide their star names.

**Verdict:** unconfirmed signal, Skydex-worthy. One blue or ultraviolet spectrum could show the white dwarf itself.

**Left for later.** Other fast stars with an orbit and a wide twin (Gaia DR4 number, period in days, speed in km/s): 5438289621720227584 (0.586, 109.5), 1288562245469083264 (0.507, 86.4), 6496060244752901504 (0.503, 53), 1005145767444219264 (0.717, 50.6), 1300333342078030464 (0.905, 42.8), 248810174176448000 (0.842, 23.9), 3109978504712437376 (about 2.19, 67.8, period unsure). None has had a literature check.

## Tips

- Spin is a fast way to find hidden partners: a close partner keeps its star turning, and a wide twin shows how fast it should turn.
- Gaia positions test a speed orbit even at one day. Fix the period and start from the speeds, then fit only the wobble. Its size says how dark the partner is.
- Use the twin as the control: same colour, same passes, same errors.
- Gaia DR4 visit spectra: ask the ESA data server for `EPOCH_SPECTRUM_RVS` (a zip of CSV files). The low-resolution XP spectra gave error 500 all day.

Working folder: `wide-hunt-2/` (pictures, tables, code).
