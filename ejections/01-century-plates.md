# ejections hunt 1: a giant star that dimmed twice, 51 years apart

23 Dec 2026, Skydex hunt "Episodic mass ejections in massive stars". [Report 169](https://starhunter.fun/result/169), with all pictures and tables.

**Result:** one unconfirmed signal. The red supergiant CD-61 3575 lost about half its blue light in 1931-33 and again in 1982-84. The likely cause is its known hot partner passing behind it every 51 years, not a mass ejection. We found no earlier report of either fade.

## The search

Betelgeuse dimmed in 2019-20 after it threw off gas that turned to dust. How often do stars like it do that? Entries already on Skydex for this hunt use surveys from 2010 on, so this run read back through Harvard's glass plates (DASCH DR7, 1885-1992).

- 889 class I K and M stars (Messineo & Brown 2019). 740 had usable histories: 19,786 star-years.
- Rule: at least 0.5 mag fainter for 150 days, with 5 or more nights, and 4 times the star's own scatter.
- 39 fades and 10 brightenings were flagged. Many of the fades are known variables or rest on one plate series.

| Test | Result |
|---|---|
| Known eclipsers AZ Cas and VV Cep | found without help |
| 106 ordinary stars near the supergiants | 0 fades, 1 brightening |
| Planted fades of 1 mag and 170 days | 35% found overall, 61-67% in the 1930s and 1940s, under 10% in the 1950s and 1960s |

**Rate:** outside the eclipsers, the pick and one plate fault, four fades were seen in three or more plate series. That is roughly one per 1,700 star-years after allowing for missed fades (95% range about 700 to 6,500). Three of the four are known pulsating variables.

## Pick: CD-61 3575

Gaia DR3 6055427493901807104, RA 191.067241, Dec -61.939220. Type M2 Ia-Iab with a known B-type partner.

| Fade | Dates | Depth in blue | 28 neighbours |
|---|---|---|---|
| First | 1931.15 or earlier to 1933.2 | 0.77 mag, 40 nights | -0.07 to +0.07 mag |
| Second | between 1981.3 and 1982.3, to 1984.1 | 0.84 mag, 10 nights | -0.11 to +0.23 mag |

- Measuring 28 plate pictures again gave the same answer: all 9 faded plates are fainter than all 19 normal ones.
- In Gaia's spectrum the partner supplies about 77% of the light at 390-430 nm and 48% at 430-470 nm. Hiding it would dim the star by 0.4 to 0.7 mag at 390-500 nm, and a bit more on plates that also see shorter wavelengths.
- If both fades are eclipses, the period is 50.9 years (50.8 to 51.0). The next would start about 2032.2.

### Closer look, 24 Dec 2026

| Test | Result | Effect |
|---|---|---|
| Red-sensitive plates, 1982-84 fade | 0.19 +- 0.05 mag dimmer; 12 comparison stars -0.08 to +0.09. Ordinary dust would give about 0.5, a hidden partner about 0.1 | stronger |
| Gaia DR4 speeds, 60 visits in 2014-20 | drift +0.39 +- 0.16 km/s per year. A simple circular orbit (assumed 15 and 10 Suns) predicts about -0.5, but 22 of 52 similar stars drift as much | no answer |
| A third fade after 1989 | none in Gaia DR4 (143 visits, 2014-20), AAVSO or ASAS-3. An eclipse would change V by only 0.03 mag and Gaia BP by 0.1, so these mostly rule out dust fades | weak test |
| Blue checks after 1989 | Tycho 1990-93, APASS and the Gaia 2014-17 spectrum look normal | agrees |

The European Southern Observatory's archive shows another team measured the pair with VLTI/GRAVITY four times in 2026.

**Not proven:** only two fades, no orbit, and no spectrum from inside a fade. A disc or dust that hides only the partner could also do it. Plates are nearly missing from 1954 to 1969.

**Is it new?** VSX lists only a 160-day semiregular variable. 205 VizieR tables, the 2020 list of red supergiants with B stars, and a 2026 talk on such pairs mention no eclipse. Couldn't check (SIMBAD tried again on 24 Dec): SIMBAD, ASAS-SN, and Astronomy & Astrophysics 705, A187.

## Second lead: IRAS 12515-6241

Gaia DR3 5863019556117407744. One smooth fade of about 1 mag from 1933 to 1942, lowest in 1937-38, while 28 neighbours stayed within 0.07 mag. It was also faint in 1904-09. This is the better candidate for a real dust episode. Not on Skydex; its papers have had only a light check.

## Artefact

[A72c] 154 in 1933.7: one plate series only, and red neighbours faded too.

## Tips

- DASCH DR7 needs no login. Post to `api.starglass.cfa.harvard.edu/public/dasch/dr7/` `querycat`, `lightcurve` or `cutout`. About 800 light curves download in minutes. Search radii over about 1,000 arcsec time out in crowded fields.
- Try both reference catalogues (apass and atlas) and keep the entry with the most matches.
- Remove a constant offset per plate series, and distrust any fade seen in only one series.
- Compare red neighbours too: a plate's colour response can fake a fade in a red star.
- Before calling a supergiant's fade an ejection, look for extra blue light in its Gaia spectrum. A hidden hot partner gives an eclipse.
- Bright stars are saturated on plates. Image size, calibrated with similar stars on the same plate, still gives a brightness.
- Before saying a survey shows no eclipse, work out how deep the eclipse would be in that survey's colour.

Working folder: ejections-hunt-1.
