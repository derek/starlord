# White dwarf dip hunt 2: dips every 15.8 hours

1 Jan 2027. Star Hunter "starhunt debris" (card wddips@31). Report: [246](https://starhunter.fun/result/246). Working folder: `debris-hunt-2/`

**Result:** a candidate, not a discovery. The faint white dwarf Gaia DR4 5477544518994531584 (TIC 737185905, WDJ060624.85-641925.79, G 18.2, 344 light-years) dims every 15.8 hours. In July and August 2018 the dips were about 30% deep and came on all 38 rounds. Weaker dips at nearly the same rhythm are still there in 2025, and their shape changes. Broken rock in orbit fits best.

## Why we believe the signal

- TESS full-frame images, 33 good sectors: average strength 22 at 15.83 hours, and 2.6 for the best of 20 shuffled copies.
- Eight ordinary faint white dwarfs measured the same way reach at most 5 (this star reaches 35 in its first 10 sectors). The known debris star J0328-1219 gave back its 9.9-hour signal.
- The signal comes from within about 1 arcsecond of the white dwarf. The nearest Gaia star is 7.6 arcseconds away and fits much worse.
- Gaia DR4 shows the star mostly steady until mid-2017, then about 8% fainter and flickering, equally in blue and red light.
- The period drifts a little by season: 15.89, 15.85, 15.79 and 15.75 hours.

## What is not settled

- There is no sharp spectrum, so nobody knows if rock is falling on the star.
- Gaia and TESS agree on the timing of one deep drop in September 2018. Over all ten shared visits the match is not significant.
- TESS is noisy for a star this faint, so single dips after 2018 can't be seen one by one.
- Zenodo's search, the community TESS list and the TESS eclipsing binary list couldn't be checked.

## Prior work

The fading was already listed as a Gaia-only lead in [wd-fading-gaia-dr4](https://github.com/CraigVG/wd-fading-gaia-dr4). We found no report of the 15.8-hour dips.

**Skydex:** worthy as a candidate. Entry id `wdj0606-6419-debris-dips-15p8-hours`, prepared with code and tables.

**Next:** two nights of fast photometry on a 1 to 4 metre southern telescope, and one sharp spectrum to look for metals.

## Also searched

- 1,891 white dwarfs brighter than G 16 with TESS light: 107 single dips looked at, all asteroids, background or artefacts. The known debris star WD 1054-226 was found again without being told where to look.
- 457 candidates from 25,248 white dwarfs with Gaia DR4 variability numbers. Almost all the good ones are already listed by others.

## Tips

- Neighbours fool this search. One control star showed a strong 43.6-hour signal that belongs to a star 17 arcseconds away. The listed dimmer Gaia DR4 5266565932888683904 shows a strong 6.94-hour signal in TESS that belongs to an RR Lyrae star 31 arcseconds away. Always map which pixels carry the signal.
- Many "dips" of bright white dwarfs in Gaia DR4 during 2014 and 2015 are an instrument fault: they show in G and BP but not in RP.
- TESS sector 27 has a strong 24-hour instrument signal at this star. Leave it out.
- Gaia DR4 visits plus TESS full-frame images reach white dwarfs two magnitudes fainter than the card's limit.
