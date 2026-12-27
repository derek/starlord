# boom hunt 6: Eridanus, and 20 bonus patches

24 Dec 2026 (UTC), card supernova@8, seed 750424915. Main patch RA 41.27348 Dec -9.63569 (Eridanus), 115 photos on 52 nights in 6 seasons, plus 20 bonus patches from the same draw. [Star Hunter report 217](https://starhunter.fun/result/217).

**Result:** 13 supernova candidates, possibly unreported, by the same rules as the two earlier Skydex batches, and five lights that are less sure. The best one was caught before, during and after: it rose and faded like a type Ia supernova (an exploding white dwarf) in December 2013. No spectra exist and none can be taken now, so they all stay candidates.

## The best light: NSC DR2 162619_5537

Eridanus, RA 41.717349, Dec -40.903469. Verdict: **Unconfirmed signal**. It is 4.5" from an edge-on galaxy of r 19.4 (WISEA J024652.57-405411.1).

| Night | g | r | z |
|---|---|---|---|
| 28 Oct 2013 | > 24.1 | | |
| 11 to 20 Nov 2013 | > 23.4 | | > 23.3, > 22.8 |
| 3 Dec 2013 | | 20.99 | |
| 7 Dec 2013 | | 20.59 | |
| 10 Dec 2013 | | 20.40 | |
| 12 Dec 2013 | | | 21.18 |
| 24 Dec 2013 | | | 21.73 |
| 28 Dec 2013 | 21.29 | | |
| 22 Jan 2014 | 23.22 | 21.90 | |
| 2016 to 2018, 12 nights | > 23.3 to 24.4 | > 23.7 to 24.1 | > 22.8 to 23.4 |

- **Distance:** the galaxy's redshift is about 0.17 (0.15 to 0.17) from public SPHEREx images, roughly two billion light-years. No published redshift was found. The light would then have reached about -19.2 in r, normal for a type Ia.
- **Kind:** 16 standard supernova curves were compared with 12 measurements. Type Ia (SALT3) gives chi-squared 7.0, the next best (IIn) 104. With the distance left free, type Ia still wins, at redshift 0.12.
- **Controls:** eight empty spots around each of six lights gave nothing above 5 sigma in 475 measurements. One green photo (7 Dec 2013) fitted badly, gave false signals and was left out. The light stayed within 0.1" in every other sharp photo and was seen on four different camera chips.
- **Asteroids:** SkyBoT shows none within 3' on any of the seven nights.

## The other counted lights

| NSC DR2 | Constellation | Seen | Brightest | Beside |
|---|---|---|---|---|
| 178417_12881 | Horologium | 30 Dec 2016 to 21 Jan 2017 | r 19.61 | 2.3" from a galaxy of r 17.0, redshift about 0.08 (SPHEREx) |
| 178362_7031 | Phoenix | 3 Sep to 7 Dec 2013 | z 20.40 | 3.3" from a galaxy of r 19.8 |
| 164554_5496 | Grus | 4 Sep to 13 Nov 2014 | i 20.27 | 1.9" from LCRS B213642.3-422351, redshift 0.064 (published) |
| 138019_9309 | Cetus | 10 to 18 Sep 2018 | r 21.47 | nothing bright |
| 178360_23252 | Phoenix | 23 Jul to 19 Aug 2015 | r 21.98 | 3.4" from a faint source of r 23.2 |
| 157980_8505 | Sculptor | 13 Oct to 10 Nov 2017 | i 21.50 | 7.0" from a galaxy of r 18.8 |
| 173936_9262 | Phoenix | 16 Aug to 1 Sep 2016 | r 21.76 | nothing bright |
| 162107_7434 | Eridanus | 9 Sep to 6 Dec 2016 | i 21.34 | 4.9" from a galaxy of r 20.2 |
| 133917_8612 | Cetus | 8 Oct to 18 Nov 2015 | r 21.80 | 3.9" from a galaxy of r 19.9 |
| 126794_5340 | Eridanus | 27 Oct 2014 to 14 Jan 2015 | i 22.15 | 3.5" from a galaxy of r 20.2 |
| 134430_8901 | Cetus | 28 Nov to 2 Dec 2016 | r 22.73 | 9.4" from a galaxy of r 21.0 |
| 126283_7238 | Eridanus | 26 Oct to 5 Dec 2016 | i 22.69 | 4.1" from a galaxy of r 20.7 |

**Less sure** (too few nights, or three days or less): 115002_8836, the best light of the main patch (r 20.45, October 2016, 3.6" from a galaxy of r 18.5), 162590_8128, 169545_9227, 179173_20591 and 149355_7476.

## The search

- Practice test passed: 157551_9151 ranked 2nd of 41, the cosmic-ray pair 157552_12483 was rejected.
- Over all 21 patches 141,164 short-lived dots went down to 1,409. In the main patch 34,090 went down to 77.
- Planted fakes: 2 of 30 found in the main patch, 51 of 630 over all patches. A larger run found 2,554 of 21,000 (12%). Of the 2,320 that had been photographed on two or more nights, 1,916 were found (83%). So most supernovas would be missed, for lack of photos.
- Of the 21 patches, 9 hold a counted light.

## Is any of it known?

- Found again: PS15ces (136483_8842), AT 2014gn (183644_6634), and four lights of our own second Skydex batch (DGB02-013, -014, -015 and -222). This shows that the search finds real events.
- None of the 18 lights is on the TNS copy at Fink, the Rochester list, the Open Supernova Catalog, VSX or Gaia's supernova class. NED shows only galaxies. A search of all Skydex files found no match.
- Couldn't check: the live TNS site and SIMBAD. [TNS search link for the best light](https://www.wis-tns.org/search?ra=41.717349&decl=-40.903469&radius=10&coords_unit=arcsec).

## Tips

- The rule that drops lights seen by only one camera chip also drops the card's own practice light. Dropping a light only when it stays within a few pixels of one chip spot works better.
- Bonus patches pay: the card allows many draws, and the main patch gave no counted light.
- The host templates of Vincenzi et al. 2019 have tiny fluxes in sncosmo. A lower limit on the scale factor can spoil the fits without any warning.
- NED's table service works with `SELECT * FROM objdir` and a cone on (ra, dec).

## Update, 27 December 2026

All 13 keep their names (DGB03-001 to -013) in a joint Skydex batch, DGB03, with nine lights from [boom 7](07-eridanus.md). The entry with 22 candidates is ready (decam-archival-supernova-candidates-3); its lead is the light that two telescopes saw.

- **164554_5496** (DGB03-004) looks like a type II, an exploding giant star: at the galaxy's published redshift the best of 29 curves is a type II (chi-squared 13.6 for 12 measurements), about -17.3 in r at its peak.
- **178362_7031** (DGB03-003) shone for at least 95 days, which may be unusual. Its galaxy's distance is too rough to tell (SPHEREx gives 0.08 to 0.46), and several kinds of supernova fit.
- **157980_8505** (DGB03-007): the galaxy 7" away has a redshift of about 0.16 (SPHEREx, 0.12 to 0.18).
- **134430_8901** (DGB03-012) rests on two nights only and could be something other than a supernova.
- NED lists no supernova within 12" of any of the 13.
