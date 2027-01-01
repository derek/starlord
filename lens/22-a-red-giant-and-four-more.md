# lens hunt 22: a red giant and four more

1 Jan 2027 (UTC), card darklens@20, seed 521425354, looking at sky-survey alerts from 2025 and 2026. [Report 269](https://starhunter.fun/result/269), with all pictures and tables.

**Result:** five stars flared once, as if something unseen passed in front and magnified them. We found no list that has them as lenses. The brightest is a red giant that alert software had filed as a pulsating star. All five are unconfirmed signals.

**In plain words:** an unseen object's gravity can work like a magnifying glass. The star behind it brightens smoothly, once, by the same factor in every colour, then goes back to normal.

**Practice:** Gaia DR4 5946702939434812800 passed. Our crossing time (tE) is 53.7 ± 3.9 days; Gaia gives 54.4 ± 2.3.

## The seeded star: Gaia DR4 4258018933600303616

It is on Gaia's lensing list. Crossing time 220.1 ± 5.5 days (Gaia: 227.3 ± 11.3), closest approach 0.17. ZTF saw the same bump in 2018. **Can't tell** what the lens is.

## The search

- Rubin's first public alerts: 27,354 objects near the Milky Way and 14,173 in the deep fields. No convincing lens.
- ZTF alerts: 73,182 recent objects, of which 11,485 flared once. Each was fitted as a lens and as a free lopsided bump.

## The finds

| Star | Where | Peak | Times brighter | Crossing time (days) | Lens better than a plain bump by |
|---|---|---|---|---|---|
| Red giant 2MASS J18192319-1440204, Gaia DR4 4146298141223594368 | Serpens | 18 Aug 2026 | 5 | 62 (60 to 90 with infrared) | 37 |
| AT 2026kgb, Gaia DR4 4286421724151031808 | Ophiuchus | 17 Apr 2026 | at least 23 | 14 | 469 |
| AT 2025xay, Gaia DR4 4262263770038566144 | Aquila | 4 Sep 2025 | about 45 | 78 (70 to 137) | 115 |
| AT 2026apnr, Gaia DR4 4121329159911040000 | Ophiuchus | 21 Jul 2026 | 7.5 | 56 | 49 |
| AT 2026lib | Sagittarius | 5 May 2026 | about 40 | poorly set | 19 |

The last column is the difference in misfit (robust chi-square).

## Trying to break it

**Held up**

- **Infrared.** NASA's SPHEREx saw the red giant 4.33 ± 0.15 times brighter at 4.8 micron and 3.55 ± 0.18 times at 1.1 micron, 12 to 14 days after the peak. Pulsating giants change far less at 4.8 micron than in red light.
- **Quiet past.** ZTF saw the giant steady from 2018 to 2025. Gaia saw a flicker of about 5% from 2014 to 2019.
- **Control.** Of 289 typed exploding stars and outbursts with a fair fit, one favoured a lens by more than 10. It was a type II supernova, at 15.
- **A second script**, written separately, gives the same fits.
- **Known lenses.** Four flares that the KATS survey (Xingming Observatory) had already reported came up again on their own: AT 2026tqt, AT 2026ouj, AT 2026hoq and AT 2025aikj.

**Weaker, or still open**

- We could not weigh the lenses. The giant's curve hints at the star's own disc and at the Earth's motion, but made-up flares with the same flicker often show as much.
- Only ZTF covers the peaks of the other four. The very top of AT 2026kgb was missed. AT 2026lib is the weakest, close to the best impostor.
- AT 2026kgb is in the AAVSO index as a possible active galaxy. Gaia saw a steady star there.
- No spectra that we know of.

**Is it new?** Four of the flares were logged before as unknown lights, two of them by M. Ning (DCAP). Software at ALeRCE and Fink had tagged AT 2025xay and AT 2026apnr as possible lenses. We could not check MOA, ATLAS or the live Transient Name Server pages.

**Skydex-worthy:** yes, as candidates.

## Leads

Five weaker flares are in the report's table. The best are ZTF26abofflw (4 Sep 2026, also seen by SPHEREx) and ZTF26abrjfga (17 Sep 2026).

**What would help most:** a spectrum of each star.

## Tips

- Search the KATS site (xjltp.china-vo.org) by name. It marks lens candidates that no other list does. It shows that AT 2025vjk, from [hunt 19](19-four-flares-nobody-had-named.md), had already been reported.
- Look among catalogued variable red giants. Alert software files their lens flares as pulsation.
- When the SPHEREx list service is down, its public cloud bucket can be listed directly.
- Use typed exploding stars as the control for a lens-or-flare test.

## Data notes

Policy pages read on 1 Jan 2027: OGLE and KMTNet. MOA's would not open. No OGLE, KMTNet or MOA brightness data were used. Flares that match event lists which are not public yet were left out. Event lists were used only for matching (OGLE: Udalski et al. 2015, Acta Astron. 65, 1; KMTNet: Kim et al. 2016, JKAS 49, 37). Based on observations obtained with the Samuel Oschin 48-inch Telescope as part of the Zwicky Transient Facility project. SPHEREx is a joint project of JPL and Caltech, funded by NASA. We acknowledge ESA Gaia, DPAC and the Photometric Science Alerts Team (http://gsaweb.ast.cam.ac.uk/alerts).

Working folder: lens-hunt-22
