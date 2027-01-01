# White dwarf dip hunt 3: dips every 14 hours and a possible dust glow

1 Jan 2027. Star Hunter "starhunt debris" (card wddips@31). Report: [253](https://starhunter.fun/result/253). Working folder: `debris-hunt-3/`

**Result:** a candidate, not a discovery. The faint white dwarf Gaia DR3 1721066238153407872 (TIC 1102678342, WDJ152441.21+805012.78, G 18.4, about 650 light-years, 11,300 K) dimmed by about 8% every 14.22 hours from November 2019 to February 2020. Weaker dips came back every 14.83 hours in 2022 and 2022-23, and every 14.15 hours in late 2024. It is also 3 to 4 times too bright in infrared, as warm dust would make it. Broken rock in orbit fits best.

## Why we believe the signal

- TESS full-frame images, 2019-20: strength 193, against at most 38 in 100 shuffled copies. Later seasons: 32 against 26, 52 against 30, and 40 against 30.
- In the ten sectors where the signal is strongest, it beats all 20 nearby stars of similar brightness in every one.
- The signal comes from the white dwarf's own position, on a 6-arcsecond grid. The nearest Gaia star is 25 arcseconds away and two magnitudes fainter.
- Spin or a companion would keep one rhythm. This one shifts by 4% and fades away in some seasons.
- Pulsation can't make a 14-hour signal here. The 30-minute exposures shrink minute-long pulses to 3% or less.

## What is not settled

- Only TESS shows the rhythm. Eight Gaia DR4 visits tend to agree with it, which is too few to count. ZTF shows no clear rhythm.
- The infrared glow is a hint. 40 of 1,434 similar white dwarfs look as red in WISE, usually because of a galaxy behind them. Deep images show no galaxy on top of this star down to about magnitude 23.
- The star is at the temperature where white dwarfs pulsate and is on a 2019 list of possible pulsators, so its faster flicker may be pulsation.
- There is no sharp spectrum. Zenodo's search, the community TESS list and the TESS eclipsing binary list couldn't be checked.

## Prior work

VSX lists the star as a variable white dwarf without a period, and Gaia DR3 flags it as variable. An infrared study measured the extra light (Madurga Favieres et al. 2024, A&A 688, A168) but its cut for faint stars left it as "no excess". We found no report of the 14-hour dips.

**Skydex:** worthy as a candidate. Entry id `wdj1524-8050-debris-dips-14p2-hours`, prepared with code and tables.

**Next:** two nights of fast photometry on a 1 to 4 metre northern telescope, and one sharp spectrum to look for metals.

## Also searched

- 8,739 white dwarfs of G 16 to 17.6 with TESS 2-minute light. The known debris star J0328-1219 was found again without being told where to look. 211 single dips looked at, nearly all asteroids or background.
- 18,453 other white dwarfs, G 16 to 18.8, in TESS full-frame images (17,937 had usable light). 239 show a repeating signal at or near the star, 129 of them in known lists. Most look like spin, a companion or a neighbour.
- Worth a look: Gaia DR3 5214732927531946752 (10.38-hour double wave that holds through 2018 to 2025, so spin or a companion is likely), Gaia DR3 1361979832309300224 (7.13 hours, changing shape) and TIC 950214193 (3.594 hours, narrow dips, looks like an eclipsing pair).

## Tips

- A dead star with 47% swings every 13.14 hours (Gaia DR3 6869681172113949824) is a trap: a known RR Lyrae star sits 3 arcseconds away.
- Read TESS full-frame cubes by byte range straight from the public S3 bucket. That measures about 5 faint white dwarfs a second and needs no TESScut.
- Gaia DR4 visit-by-visit light downloads from ESA's data server if you leave out the DATA_STRUCTURE setting. With it, the server answers 500.
- IRSA's table upload (Gator) matches 1,400 positions to CatWISE in under a minute. Single queries are far slower.
- Compare any infrared excess with similar white dwarfs at the same brightness. Chance galaxies are common at W1 near 17.
