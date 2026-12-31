# lens hunt 20: six partners that dimmed instead of flashed

31 Dec 2026 (UTC), card darklens@20, seed 739332305, looking for dead stars that briefly magnify a partner once per orbit. [Report 240](https://starhunter.fun/result/240), with all pictures and tables.

**Result:** no flash held up. But six stars dimmed close to the dates Gaia's orbits forecast. Their hidden partners are probably ordinary small stars, caught at line-ups that come only every 1.6 to 4.9 years. Candidates, not confirmed.

**In plain words:** Gaia sees some stars wobble because an unseen partner pulls on them. If the partner is a dead star (a white dwarf, neutron star or black hole), its gravity should brighten the star for a few hours each time it passes in front. If the partner is an ordinary star, it blocks light instead. These six blocked light, or had their own light blocked.

**Practice:** Gaia DR4 5946702939434812800. Our crossing time (tE) is 50 ± 18 days; Gaia gives 54.4 ± 2.3. A match, but a loose one.

## The seeded star: Gaia DR4 4266185551934471040

On Gaia's lensing list. It peaked on 14 May 2019. ZTF saw the same bump, which Gaia's own fit never used, and the two together give a crossing time of 83.0 ± 2.2 days (Gaia alone: 84.5 ± 11.6). It happened once in about eight years of ZTF data. **Can't tell** what the lens is: the light is no guide to its weight here.

## The search

- 1,568 stars that Gaia sees on nearly edge-on orbits, mostly longer than 1,000 days, with a partner that seems dark or heavy. TESS has usable light at a line-up for 1,521 of them. 1,411 of those have a clean enough record for a full score.
- 48 brighter bumps passed the cuts, against 71 in the same light turned upside down. By eye, all 48 were telescope effects or noise.
- Of 480 planted flashes, 63% came back.
- Two published flashing stars (SLB5 and SLB6, arXiv 2612.16695) showed only a weak rise at the right times, about half to two thirds of the published height. They are far brighter than the stars our method was tuned for.

## The finds

| Star | Gaia DR4 | Dip | In front | Depth | Hours | Orbit (days) |
|---|---|---|---|---|---|---|
| TIC 323352861 | 5195319404772344320 | 9 Apr 2023 | partner | 42% | 19.9 | 572.5 ± 0.2 |
| same star | | 23 Jun 2025 | star | 9% | 17.3 | |
| TIC 198384632 | 1432393793903358592 | 16 Jun 2022 | star | 11% | 6.7 | 1396.7 ± 0.4 |
| TIC 357416933 | 1275104875980817664 | 4 Apr 2022 | partner | 7% | 13.4 | 1803.8 ± 2.1 |
| TIC 18067612 | 1533324941242906240 | 18 Mar 2022 | star | 11% | 14.4 | 996.9 ± 1.8 |
| TIC 464484908 | 6632408349548676096 | 22 Jun 2023 | star | 10% | 6.9 | 1130.6 ± 0.5 |
| TIC 448780301 | 5846647965419749376 | 15 Apr 2026 | partner | 13% | 13.6 | 588.4 ± 0.8 |

Depths are for the star alone, with neighbours' light taken out.

## Trying to break it

**Held up**

- **Timing.** Gaia's orbits alone forecast the dips to within 1.5 to 8.4 days. Swapping which star is in front makes every orbit fit much worse.
- **Place.** The missing light sits on the right star each time.
- **Size.** A partner in front must be at least 0.2 Suns wide, far too big for a dead star. A partner that gets hidden must give at least 9 to 11% of the light.
- **Both kinds of dip.** TIC 323352861 shows both, and one orbit fits them.

**Weaker, or still open**

- The other stars have one clear dip each.
- TIC 198384632 dipped 4.7 days from Gaia's forecast, whose error is 1.4 days. One Gaia visit in December 2014 shows it 7.5% fainter near a line-up of the other kind, but Gaia flagged most of that visit's readings. Only a hint.
- TIC 448780301 sits in a crowded field, so its depth is less sure.
- Partner weights (0.4 to 1.2 Suns) differ between Gaia's speeds and Gaia's wobble when the partner shines.

**Is it new?** The orbits are in Gaia DR4. Four of the six are on a list of about 900,000 unchecked eclipse suspects (Kostov et al. 2025), without periods. We found no report of the eclipses with an orbit on Skydex, VSX, SIMBAD or the NASA list. Couldn't check: the TESS eclipsing binary table, some large Zenodo tables and one forecast list on GitHub.

**Skydex-worthy:** yes, as one batch of candidates.

## Dates to watch

- **TIC 323352861: about 17 January 2027, 02:00 UT, give or take 6 hours.** About 9% fainter for 17 hours. Right ascension 131.09, declination -82.10, magnitude 13.3, so only from the south.
- TIC 357416933: about 12 March 2027, give or take 2 days.
- TIC 18067612: about 1 September 2027, give or take 4 days.
- TIC 448780301: about 24 November 2027, give or take a day.

## Leads

Twenty-seven more stars dimmed. Nine were known already. The best lead is TIC 178872408 (Gaia DR4 4892942986895012352): a pair that eclipses about every 15.2 days inside a 793-day orbit, whose dips went from 2.5% deep to 9% and back to 2% over the years. The pair may be slowly tilting. The rest are in the report's table of dipping stars.

**Tip:** in Gaia's lens table, peak times count from 2010 (add 2455197.5 for the Julian date). In its orbit tables, they count from mid 2017 (add 2457936.875). Mixing them up sends you to the wrong year.

## Data notes

TESS data from MAST, funded by NASA. Gaia data from ESA, processed by DPAC. ZTF light curves through SNAD. No OGLE, KMTNet or MOA data were used.

Working folder: lens-hunt-20
