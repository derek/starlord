# wide hunt 1: Capricornus

1 Jan 2027, card widetwins@31. The card asks for two stars far apart that travel together: find pairs in Gaia, check them against known lists, and say how far apart they really are. Report: [starhunter.fun/result/243](https://starhunter.fun/result/243).

**Search.** All 341,442 Gaia DR4 stars with a parallax above 9.8 mas, whole sky. 28,197 pairs share distance and motion; 26,817 after leaving out clusters. Control: the same search with one copy of the sky shifted, 20 times. At 60 to 180 arcsec: 1,385 real pairs, 0.8 by chance. At 800 to 1,200 arcsec: 63 real, 7.4 by chance.

**Pick:** HD 197818, a Sun-like star (G1V, G 7.5) 120 light-years away, and Gaia DR4 6861955140133629568, a dim red object (G 18.3, about M9 to L0 from its brightness). RA 311.643 Dec -17.145.

- Gap 65.7 arcsec, 2,417 AU or more. One lap about 110,000 years.
- Parallax 27.17 +- 0.01 and 27.32 +- 0.16 mas. Speeds 0.21 km/s apart; escape speed there 0.93 km/s. CatWISE gives the partner the same motion.
- The dim object has its own 3.2-year wobble in Gaia DR4 (1,169 +- 7 d, 9.6 mas). Our fit to Gaia's 65 visits agrees: chi-square 120 with the orbit, 7,018 without. Leaving out the 23 visits where a background star 2.4 arcsec away could interfere changes nothing.
- So the partner may be two objects. If the second gives no light it weighs about 0.04 Suns, 41 to 44 Jupiters: a brown dwarf. If it does give light it is heavier.
- Age from the bright star: 1.9 to 12.4 billion years (published, 95% range).

**Is it new?** The pair is not in El-Badry 2021, WDS, the Multiple Star Catalogue (June 2026), SUPERWIDE, Tian 2020, Kervella 2022, the GCNS pairs, the Ultracool Dwarf Companion Catalogue, SIMBAD or Skydex. The wobble is in Gaia DR4, so only the link to the star is new. Gaia DR3 had the partner's distance 3.4 sigma off, probably because of the wobble, so DR3 lists missed it. Of 82 nearby ultracool dwarfs with a DR4 orbit, 7 have a wide partner; this is the only one beside a star like the Sun.

**Verdict:** unconfirmed signal, Skydex-worthy. It needs a spectrum (type, and a speed near 43 km/s) and a very sharp photo (the two objects would be about 30 mas apart).

**The 3-degree patch.** Centred on the pick, so not chosen at random. 63 stars within 100 parsecs, five pairs: 283, 2,110, 2,417 (the pick), 188 and 115 AU apart. Three are in El-Badry 2021. The pick and the 115 AU pair (6886365707014003072 and 6886364955396405504, 1.2 arcsec apart) are not.

**Left for later.** 264 pairs wider than 5 arcsec are on none of the lists above; 16 of them already sit in files on Skydex. 20 of the other 248 include an ultracool dwarf. Good ones: 2MASS J08004839-0847437 and J08004766-0847465 (two ultracool dwarfs, 659 AU apart), and Gaia DR4 6546210417499759744. The full table is on the report page. Each still needs its own literature check.

## Tips

- Check a dim partner against Gaia DR4's orbit tables. A wobble DR3 did not know about shifts the distance, and the pair drops out of older lists.
- Globular clusters make thousands of fake nearby pairs from bad distances. So do the Hyades, for another reason: real neighbours that share a motion. Count neighbours moving alike and leave out the crowded ones.
- SIMBAD copies differ: one still called HD 2475C by a bare Gaia number. Check the newest copy.
- El-Badry 2021 is not on the VizieR mirrors. Use Zenodo 4435257 (1.4 GB) and stream it.
- Gaia visit-by-visit positions: ask the ESA data server for EPOCH_ASTROMETRY with the ID written as `Gaia DR4 <number>` and no DATA_STRUCTURE.
- Near crowded Milky Way fields the ESA archive times out: split the query into smaller slices.

Working folder: `wide-hunt-1/` (pictures, tables, code).
