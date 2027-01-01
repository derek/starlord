# wobble hunt 10

1 Jan 2027, card wobbledip@6, seed 452942013. Angle: the whole sky instead of one patch. Take every Gaia DR4 orbit that is seen nearly edge-on and has a light partner, work out when the two line up, and look at the TESS light at those times.

**Best:** CD-50 2887 / TIC 267608606 / Gaia DR4 5493861172770022272 (RA 114.4671 Dec -50.6303, G 10.1, 224 light-years). An orange star with a tiny red star around it every 51.754 days. In 2020 one small dip of this star was listed as a planet candidate (CTOI 267608606.01). That dip looks like the tiny star slipping behind the orange one. Unconfirmed.

- **Eclipses in TESS:** four of 4% (small star in front; sectors 8, 34, 61, 88) and five of 0.22% (small star hidden; sectors 7, 9, 62, 87, 89). All nine fit one orbit, P 51.75386 +- 0.00003 d, e 0.137 +- 0.009. Sector 35 also covers one, but in flagged data, so it was left out.
- **Small star:** 0.112 +- 0.005 Suns in mass, 0.138 +- 0.004 Suns across (1.34 Jupiters), roughly 2,800 K. This uses Gaia's 0.745 +- 0.03 Suns for the orange star. Its surface gravity, log g 5.21 +- 0.02, needs no assumed mass. The size is 1.00 +- 0.04 times the BHAC15 model.
- **Left-out test:** fitted without sector 34, the model forecast that eclipse to 1.7 +- 1.1 minutes.
- **Which star dims?** The lost light is centred on the orange star in three sectors, not on its red companion 8 arcseconds away.
- **How often by luck?** 2 of 500 random windows show a dip over 0.15%.
- **Next (UTC):** 4% eclipses on 16 Jan 2027 18:02, 9 Mar 12:08, 30 Apr 06:13. 0.2% eclipses on 8 Feb 12:33, 1 Apr 06:39.
- **Open:** the mass rests on Gaia's mass for the orange star. The models have solar metals, while the star seems metal-poor ([Fe/H] about -0.3 to -0.7).

**Second:** HD 137586 / HIP 75897 / TIC 461089862 (Circinus, V 9.5, about 4,100 light-years). Two hot stars that hide each other every 60.189 days. IJspeert+2024 list it as eclipsing at 21.41 d, which is the gap between its two different eclipses.

- A 39.5-hour eclipse of 9.7%, then 21.32 days later a flat one of 10.5% during which the smaller star is fully hidden for 7.4 hours. e 0.513 +- 0.002.
- Masses 3.56 +- 0.15 (Gaia) and 2.31 +- 0.08 Suns; radii 5.54 +- 0.07 and 2.02 +- 0.03 Suns.
- ASAS-3 light from 2000 to 2009 shows both eclipses at the same phases, and two Gaia visits inside eclipses lost what the model says.
- Next (UTC): flat eclipse 22 Jan 2027 07:26, long one 2 Mar 04:16.

**Are they known?** CD-50 2887: the single event (CTOI, 2020), the Gaia DR4 orbit, the unvetted Kostov+2025 table 2 and a blank unconfirmed row in the live TESS eclipse database. No report of the eclipsing pair found in VSX, TOI, OpenAlex, Skydex or the Zenodo lists that could be opened. HD 137586: IJspeert+2024 (wrong period), the Gaia DR4 orbit, and a row in a Skydex survey table. Not checked: NASA ADS, and four Zenodo records (25180810, 25314673, 25316327, 23453967) only through OpenAlex.

**The search:** 5,901,111 orbits, 27,660 nearly edge-on with a light partner, 12,630 searched, 11,077 with TESS light. 167 have a dip near a forecast. Kepler-16 and TOI-694 came back by themselves.

- Already known among the best: TIC 233211759, 298009554, 22388285, 342194997, 265527315.
- Leads, not looked at closely: TIC 125489144 (30.08 d, another planet candidate that may be a small star hiding), 136990029 (59.45 d), 307056441, 229788204, 102070545, 305762557, 351957368, 168511758.

**The card's own sample:** 84,876 orbits, 1,171 with a line-up chance of 1% or more, top 40 checked, 31 with a forecast inside TESS data. HD 77281 came back, already on Zenodo. **Calibration star:** TIC 144818726 shows no dip, as expected.

Report: https://starhunter.fun/result/264. Working folder: `wobble-hunt-10/`

## Tips

- Single-dip planet candidates are worth matching with Gaia DR4 orbits: a shallow flat dip can be a small star going behind the big one.
- When an eclipse list and Gaia disagree on a period, test whether the listed period is the gap between the two kinds of eclipse.
- A dip finder can miss a real eclipse because of one bad point. Look at the light at the forecast time before writing "nothing there".
- Start a fit of a stretched orbit from the observed phase of the second eclipse, or it can settle on the wrong shape.
- The live VSX service answers by position and is fast enough for a shortlist: 167 stars in 8 seconds.
