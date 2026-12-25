# shapes hunt 11: three galaxies in one glow, in Camelopardalis

25 Dec 2026, card strangeshapes@5, seed 518984588. Euclid DR1 tile 102164289 (RA 201.33, Dec +77.0), first draw. [Report 230](https://starhunter.fun/result/230), with all pictures and tables.

**Result:** three galaxies sit in a row, wrapped in one faint glow, with a tail in the north and a fan in the south. They are probably merging. The middle one has a redshift of 0.0439 ± 0.0003, measured from its public Euclid spectrum, so its light left about 600 million years ago. Catalogues list 0.109, a guess from colours.

## The search

- Practice passed: the known ring came first in the hollow list.
- 1,343 galaxies larger than 700 pixels. 39 pictures looked at before reading the scores, not 40, because the hollow list came up one short. The artifact cut was skipped because its column is blank.

| List | Looked odd |
|---|---|
| Most disturbed | 20 of 20 |
| Hollow | 3 of 7 |
| Most lopsided | 1 of 4 |
| Ordinary, for comparison | 3 of 8 |

## The three finalists

| | Euclid object_id | RA, Dec | Redshift | Best guess | Main rival |
|---|---|---|---|---|---|
| 1. Three in one glow | 2014936603769363482 (north), 2014985727769336490 (middle), 2015003942769315607 (south) | 201.49858 +76.93365 | middle 0.0439; south probably 0.045, not firm; north not measured | three galaxies merging | a group that overlaps without merging |
| 2. Two hearts and a curved arm | 2003913061769042149, 2003889708769044363 | 200.39131 +76.90421 | 0.3144, likely | two galaxies merging | one heart far behind the other |
| 3. Two hearts and a long third galaxy | 2014396433771000011, 2014408163771012027 | 201.43964 +77.10000 | 0.27 (0.26-0.30) and 0.34 (0.27-0.42), from colours | a close pass or merger | a chance line-up |

## Testing the first one

- **Shared glow:** seven spots on the glow, tail and fan stand 5.7 to 252 times above the sky noise in four Euclid filters and in Legacy Surveys g and r. The shallower ground z picture misses the faintest ones.
- **Gas lines:** [Fe II] 1.257, Pa beta and [Fe II] 1.644 fit one redshift. The score, 11.6, is the best of 1,027 spectra on the tile (next: 10.7). None of 5,000 made-up line lists did as well.
- **Starlight alone:** with those lines hidden, star templates give 0.044. The fit improves by 332, against at most 59 for nine sets of fake templates.
- **Halves:** the first, second, even and odd exposures give 0.0438, 0.0439, 0.0436 and 0.0442.
- **South galaxy:** starlight gives 0.045 with all exposures, but only one of four halves agrees over the full range.
- **Size:** at this distance the hearts are about 9 and 7 kpc (31,000 and 22,000 light-years) apart as seen on the sky.
- **Chance line-up:** only five galaxies this large lie on the whole tile.

**Skydex-worthy? Yes,** as a candidate. A spectrum covering all three would settle whether they share one distance.

## Is it known?

- The middle one is listed as WISEA J132559.70+765600.0, the south one as 2MASX J13260005+7655537. NED has a plain galaxy. Its 0.109054 comes from colours.
- All 181 VizieR tables that cover the spot answered, and none has a measured redshift. Galaxy Zoo DESI's automatic votes for a merger are 0.67 to 0.71 for each of the three, so a computer already leaned that way.
- Not in SIMBAD (South African mirror), the ECLIPSE lens list, or on Skydex. DESI DR1 has no usable spectrum. A web search by name found nothing.

## The second one

Both hearts, 2.1" apart, show the same lines at redshift 0.3144: [S III] 0.953, He I 1.083 and Pa beta. None of 2,000 made-up line lists fits both spectra as well. But the spectra are so close together that they may share light, and Euclid's colours put the smaller heart at 0.76. So the second heart's distance is not proven.

## Also in this patch

- 2013601737769948514: a pair with a long curved tail.
- 2012171788770534899: a stretched galaxy with tails beside a bright one.
- 2006225638769075319: two hearts with faint streams, redshift perhaps 0.296.
- 2008331902772112520: two galaxies curled together.

## Tips

- Bright nearby galaxies show few gas lines in Euclid spectra, but their starlight works. Divide by a broad smooth curve and fit a few PHOENIX star templates at each redshift. Take out the pattern that other bright spectra on the tile share.
- Test it with mirrored or shifted templates, and with halves of the exposures.
- The shape table leaves out some big galaxies. Two of these three were missing from it, so look at the neighbours too.
