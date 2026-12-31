# lens hunt 18: two stars that parted

31 Dec 2026 (UTC), card darklens@20, seed 348002357, looking for old lenses that have since moved into view. [Report 236](https://starhunter.fun/result/236), with all pictures and tables.

**Result:** a small flare of April 2007 lies on the path of a nearby red dwarf. We worked out where the far star should be by 2025, then opened public Euclid pictures. A faint star sits 0.05 arcseconds from that place, and 0.36 arcseconds from the red dwarf. If it is the far star, both stars of an old line-up can now be seen side by side. Unconfirmed signal, with one real doubt about the weight.

**In plain words:** gravity bends light, so a star passing in front of another works like a magnifying glass. During the flare the two look like one star. Years later they have drifted apart, and a sharp picture can show both.

**Practice:** Gaia DR4 5946702939434812800 passed: 53.6 ± 2.6 days, Gaia gives 54.4 ± 2.3.

## The seeded star: Gaia DR4 4264648232803654144

RA 288.9426, Dec +0.9267, G 20.3. One flare, peak November 2017, crossing time (tE) 93 days if all the light is the far star's, or 79 ± 11 if other light is allowed (Gaia: 92 ± 6). Already listed as OGLE DG1070.17.3178 (Mróz et al. 2020). ZTF is flat from 2018 to 2025. **Can't tell** what the lens is.

## The search

We took 18,117 published flare listings from 1993 to 2018 (OGLE, MACHO, EROS-2, MOA, UKIRT, VVV) and ran nearby fast Gaia stars back to each flare date. 90 stars stood on a flare (98 matches, because some flares are in two or three lists). Random stars land on flares at least as often, so standing on a flare proves nothing alone. Six of them move fast enough (over 16 thousandths of an arcsecond, or mas, a year) for the far star to be clear by now. One of the six has public Euclid pictures.

## The find: OGLE-III BLG103.3.25608

Also OGLE3-ULENS-0303. RA 269.2285, Dec -30.0962. The near star is Gaia DR4 4056229516111352064: G 18.3, about 1,500 light-years away (parallax 2.17 ± 0.27 mas), moving 25.9 mas a year.

| | East (mas) | North (mas) |
|---|---|---|
| Forecast, written down first | 277 ± 50 | 232 ± 50 |
| Faint star, 12 Euclid exposures, 24 March 2025 | 245 | 268 |

The faint star is 3.6 magnitudes fainter than the red dwarf. It shows in every exposure, with a scatter of 8 mas, and with other star shapes and fit sizes. If it is the far star, it moves like an ordinary star of the Milky Way's bulge.

## Trying to break it

**Held up**

- **Luck.** The same blind search on 509 ordinary stars found a neighbour this close to the forecast place 5 times (1 in 100). With the forecast turned to eight directions: 22 of 4,072.
- **The flare is real** and happened once, in both versions of the published OGLE-III record.

**Open doubt: the weight**

| Weight of the lens | Suns |
|---|---|
| From its light | 0.37 (0.33 to 0.44) |
| Gravity, published flare length | 0.26 (0.15 to 0.43) |
| Gravity, with the far star's brightness taken from Euclid | 0.77 to 0.96 (four fits) |

The last row should match the first, and it does not. We planted 98 fake flares of a 0.37-Sun lens in quiet years. They came back at 0.45 (0.37 to 0.55), and only 4 were as heavy as the real one. Three ways out:

- the red dwarf has an unseen companion, such as a second red dwarf or a white dwarf;
- the old brightness record is not good enough;
- this faint star is not the one that was magnified. Another neighbour, 0.34 arcseconds to the southwest, matches the published share of light better, but it would need an unrelated lens.

**What would settle it:** a second sharp picture. The gap should grow by 20 mas a year, and the faint star should move about 5 mas west and 3 mas south a year. OGLE's own 2007 difference pictures could also show exactly where the flare was.

**Is it new?** The flare is in the OGLE-III list and in arXiv 2511.03307. We found nothing that names the lens or shows a separate far star: not in SIMBAD (mirror), Skydex, web searches, or the Keck, Gemini, ESO and MAST archives.

**Skydex-worthy:** yes, as a candidate.

## Leads

These stars also stood on their flare and move fast. They need a sharp picture; the offsets are forecasts for mid 2025, from the near star.

| Near star | Flare | Far star should be (mas) |
|---|---|---|
| Gaia DR4 4064927129703039872 | MOA-2010-BLG-385 | 73 west, 293 north |
| Gaia DR4 4089593543443926272 | BLG527.09.355 | 63 east, 205 north |
| Gaia DR4 5973647124680992768 | VVV-2013-BLG-0330 | 93 west, 133 north |

Gaia DR4 4107646905946264832 (BLG618.27.81400) is uncertain. The star at BLG660.01.149078 is out: its DR4 distance shows it is not nearby.

## Tips

- Check fast DR3 stars in DR4 before trusting them: one of six fell out.
- Euclid Q2 single exposures are 7 GB each, but IRSA serves byte ranges. Read only the rows you need.
- When the main VizieR site is down, vizier.idia.ac.za works.
- Allow a slow drift in old brightness records. Without it, this flare seems to last a year.

## Data credits

This work has made use of the Quick Release 2 (Q2) data from the Euclid mission of the European Space Agency (ESA), and of the NASA/IPAC Infrared Science Archive (10.26131/IRSA661). Gaia DR4 (ESA, DPAC), VIRAC2 and ZTF data were used. Flares: Wyrzykowski et al. 2015, ApJS 216, 12 (OGLE-III) and the other published lists. The OGLE-III brightness points were used for the weight and are not shown. No OGLE alert data or KMTNet data were used.

Working folder: lens-hunt-18
