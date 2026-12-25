# lens hunt 8: the red dwarf that bent the light

24 Dec 2026, card darklens@17, seed 938256681, looking for lenses that can be seen and named. [Report 190](https://starhunter.fun/result/190), with all pictures and tables.

**Result:** a red dwarf about 690 light-years away seems to be the star whose gravity made a far star flare up in March 2018. The star is Gaia DR4 4050790021483486592 and the flare is KMT-2018-BLG-1807 (also OGLE-2018-BLG-0413). An unconfirmed signal.

**In plain words:** when a star drifts in front of a far star, its gravity bends extra light toward us and the far star looks brighter for a while. Usually we never learn which star did the bending. Here there is a small red star right on the spot. Gaia has measured how far away it is and how fast it moves, and from that we can work out how lopsided the flare should look as Earth circles the Sun. The real flare is lopsided by that amount and in that direction.

**Practice:** Gaia DR4 5946702939434812800 passed. Our crossing time (tE) is 53.7 ± 2.7 days; Gaia gives 54.4 ± 2.3.

## The seeded star: Gaia DR4 5963718156750518144

RA 255.752, Dec -44.865, G 18.4. One bump in March 2015, tE 64.6 ± 8.2 days (Gaia 62.7 ± 10.9), closest approach u0 0.60 ± 0.04 (Gaia 0.64 ± 0.05). Gaia puts 74 ± 10% of the light in the magnified star. No second survey we checked covers it. It is on Gaia's lensing list already. **Can't tell** what the lens is.

## The search

- We matched 28,447 public KMTNet events (2016 to 2025) with Gaia DR4.
- We picked 42 events with a nearby star on the spot. In 23 of them the star gives most of the light.
- For each one we asked whether that star, with its own distance and motion, could make the light curve.
- One case stands out. In 13 others the star does not fit. The rest are unclear, and two fits failed.

## The red dwarf

| | |
|---|---|
| Position | RA 271.83756, Dec -28.69478 |
| Brightness | G 17.5, very red |
| Distance (Gaia) | 212.6 ± 3.9 parsecs, about 690 light-years |
| Weight, from its brightness | about 0.31 Suns |
| Motion on the sky | 18.3 thousandths of an arcsecond (mas) a year |
| Flare peak | 12 March 2018 |
| How much brighter | the far star rose about 35 times |
| Crossing time (tE) | about 47 days |

The far star is faint, about 1 to 2% of the light at that spot in KMTNet's pictures.

## Why we think it is the lens

The lopsidedness is a number in days: Earth-motion signal (piE) times tE.

| | East part | North part |
|---|---|---|
| Predicted from the red dwarf | 61.2 ± 6.5 | 9.6 ± 5.9 |
| Measured in the flare | 57.3 ± 2.1 | 8.7 ± 2.0 |
| Chile only | 57.2 ± 2.1 | 5.4 ± 2.7 |
| Australia and South Africa only | 59.0 ± 4.6 | 16.8 ± 3.4 |

- Allowing for Earth's motion improves the fit by 98 in chi-squared. The red dwarf's own curve is 8 worse than the best free curve and 90 better than one with no Earth motion.
- Turned round, the test also works: the flare alone gives a parallax of 4.1 ± 0.6 mas. Gaia measured 4.70 ± 0.09. This uses the star's motion and weight.
- If we reverse the star's motion or turn it by 90 degrees, the fit gets worse by 147 and 102.
- We put 130 ordinary events through the same fit. Ten showed an Earth-motion signal as strong, two landed near the red dwarf's prediction, and none did both. With 42 stars tested, we first put a lucky match at roughly 1 in 20. The harder test below gives a less comfortable number.

**What could still be wrong:**

- Slow drifts in the cameras can look like Earth's motion. If we allow each telescope a curved drift, the lead over a curve with no Earth motion drops from 90 to 26. The answer stays the same (61.0 ± 2.1 and 5.4 ± 1.7 days). See the harder tests below.
- Most of the signal comes from Chile.
- The light curve alone does not pick out this star. Other stars' distances and motions can fit too, because the far star's own motion is free. The case rests on this star being on the spot.
- The lists give the position of the nearest known star, so the match in position is weaker proof than it looks.
- The lens could be an unseen companion travelling with the red dwarf.
- The flare does not weigh the star by itself: anything from 0.2 to 1 Sun fits.

**Is it new?** We found no paper or list that names this star as the lens. It is not on Gaia's lensing list, in VSX, in Gaia's alerts or on Skydex. Couldn't check: SIMBAD. VISTA took no pictures during the flare.

**Skydex-worthy:** yes.

## Harder tests, later the same day

**Telescope conditions.** We took out each telescope's blur (seeing), sky glow and view through the air (airmass), then slow drifts. This uses the KMTNet data alone.

| Taken out | Red dwarf's lead (chi-squared) | East part | North part |
|---|---|---|---|
| nothing | 100 | 58.2 ± 1.9 | 8.6 ± 1.7 |
| seeing, sky, airmass | 106 | 58.6 ± 1.8 | 8.1 ± 1.6 |
| also a straight drift | 67 | 58.9 ± 1.6 | 4.4 ± 2.4 |
| also a curved drift | 31 | 61.3 ± 1.9 | 5.2 ± 1.5 |
| also a yearly wave | 36 | 62.4 ± 1.6 | 3.6 ± 1.4 |

Conditions do not explain the match. Slow drift can explain part of the lead, but the direction and size of the signal stay put.

**Fakes in real noise.** We added copies of this flare to the KMTNet light curves of 358 other stars.

- With no Earth motion in the fake, 4 of 358 (1.1%) still gave the red dwarf as big a lead as the real flare.
- With the red dwarf as the lens, 226 of 358 (63%) did.
- So the real flare looks far more like the second kind. But we tested 42 stars. If all were as easy to fool as this one, a lucky match would turn up about 1 time in 3. We have not measured that for the other 41.
- With conditions and curved drift taken out, the test is weak: 55 of 358 fakes with no Earth motion reach the real lead of 31.

**Sharp pictures.** None exist in the Hubble, Webb, Keck (NIRC2), Gemini or ESO archives. NOIRLab's archive was down.

**Where to look.** The far star should now be 197 ± 9 mas from the red dwarf, to the west-southwest (position angle 256 ± 2 degrees). The gap grows by about 22 mas a year. The far star is 4 to 5 magnitudes fainter in I. The field is best placed from April to September.

**The 2019 case**, KMT-2019-BLG-3285, went through the same drift test. Its star leads by 56, 43 and 25, but a free curve prefers a different, much longer event. Still can't tell.

## Second closer look, 25 December

Short version: the case got a little weaker. Nothing ruled the red dwarf out, but the test that made it look good turned out to be easier to pass than we thought. One sharp picture is still the only thing that can settle it.

**A stricter luck test.**

- The lead is not special to this star. On a strongly lopsided flare, any of the 29 stars we refitted gets a similar lead, because the far star's own motion is free in the fit.
- Fitted to 129 ordinary flares, the red dwarf reaches its real lead on 4 of them, but on none does it also fit as well as a free curve. The real flare does both.
- We made 787 more fakes (1,145 in all). Fakes built on stars whose own flare was short or far from the fake's peak copy the lead 9 times in 704 (1.3%, range 0.6 to 2.4%). With 42 stars tested, the chance of one lucky match somewhere in the hunt is about 1 in 3, and could be anywhere from 1 in 4 to 1 in 2. The earlier "1 in 3" stands.
- Fakes built on stars whose own flare lay 40 to 150 days from the fake's peak copy the lead far more often (69 of 563). The leftover wings of their own flare are probably to blame, so we set them aside. If that reading is wrong, a lucky match is much more likely.

**Can the shape be explained without this star?**

- A fast orbit of the far star: no. Swapping Earth's year for a period of 40 to 180 days fits clearly worse (chi-squared 580 to 587, against 494.8 with Earth's year).
- Earth's real position in its orbit fits best among shifted ones.
- A slow steady drift: yes. Any period longer than a year fits as well as Earth's.
- A second, much fainter far star peaking 121 days later: yes, nearly as well (504.2).
- An unseen lens instead of the red dwarf: possible. It would be a brown dwarf or a very small star.

**Is a nearby star on the spot a clue by itself?** No. In Gaia, well-measured nearby stars sit within 1.2 arcseconds of a flare 11 times, and within 1.2 arcseconds of deliberately shifted positions 8 times.

**The other nearby stars.** We ran the same test on the other nearby stars that sit on a flare (8 could be fitted). Six show nothing. KMT-2024-BLG-1556, a 198 day flare with a star 430 parsecs away on the spot, also gives its star a lead of 100 in a rough fit. That may be a second case, or a sign that long flares pass the test too easily. Not followed up.

**Pictures.** Still none that separates the two stars. Also checked this time: CFHT, DECam up to April 2017, Rubin's first deep pictures (too blurred for a 0.2 arcsecond gap), Las Cumbres and UKIRT. Gaia itself saw the star only three times within 90 days of the peak, too far from it to test anything. The star is not among the 1,360 candidates in Gaia's lensing paper (arXiv 2612.04044). Couldn't check: SIMBAD (its mirror did not answer) and NOIRLab's 2018 DECam frames.

Tables: luck_test_per_star.csv, luck_test_fakes_red_dwarf.csv and nearby_stars_on_flares.csv, with the Skydex entry's code.

## Worth following

- One sharp picture. Hubble, Webb or a big telescope with adaptive optics should be able to split the pair. If the far star sits where the fit says, that settles it, and the gap would let someone weigh the red dwarf directly.
- OGLE watched this flare too. Its brightness data need its team's permission to publish, so we leave them out. They are the obvious independent check.
- KMT-2019-BLG-3285 (Gaia DR4 ID in the report's table) is a weaker case of a visible star that may be the lens.
- KMT-2024-BLG-1556 passed the same rough test in the second look. It needs a careful fit before it means anything.

## Tips

- Compare piE times tE, not piE alone. The curve fixes the product even when tE is loose.
- Fit ordinary events the same way before believing an Earth-motion signal. About 1 in 13 shows a strong one, and we did not check which of those are real.
- Test with a drift allowed for each telescope.
- ESO's VIRAC2 tables (archive.eso.org/tap_cat) give infrared parallaxes too: 5.3 ± 0.9 mas for this star.

## Data credits

This research has made use of publicly available data (https://kmtnet.kasi.re.kr/ulens/) from the KMTNet system operated by the Korea Astronomy and Space Science Institute (KASI) at three host sites of CTIO in Chile, SAAO in South Africa, and SSO in Australia. Data transfer from the host site to KASI was supported by the Korea Research Environment Open NETwork (KREONET). Reference: Kim et al. 2016, JKAS 49, 37.

We acknowledge ESA Gaia, DPAC and the Photometric Science Alerts Team (http://gsaweb.ast.cam.ac.uk/alerts). Pictures come from the VISTA VVV survey (ESO). OGLE was used only for its event list (Udalski et al. 2015, Acta Astron. 65, 1; https://ogle.astrouw.edu.pl/ogle4/ews/ews.html); none of its brightness measurements are used here.
