# ancient hunt 1: an old star that circles the Galaxy backwards

24 Dec 2026, card ancientimmigrants@5, seed 270941655. [Report 170](https://starhunter.fun/result/170), with all pictures, a short movie and the tables.

**Result:** Gaia DR3 1095721237536095872, an old, iron-poor giant in Camelopardalis, travels against the disk's spin on a long stretched orbit. It resembles a known group of backwards stars (Antaeus and Sequoia). That does not prove where it was born, and it is not a discovery.

## The count

| Step | Stars |
|---|---|
| Iron-poor giants in DESI DR1 (card's box) | 37,278 |
| No spectrum warning | 30,544 |
| Signal at least 20 | 11,049 |
| Unique Gaia star | 10,634 |
| Clean Gaia fit (RUWE below 1.4) | 10,591 |
| Random sample | 300 |
| Trusted SPDist distance | 287 |
| Suspect, set aside | 6 |
| Ranked | 281 |
| Backwards | 124 |

## Top three, rerun 200 times with 20% distance errors

| Gaia DR3 | Score | Backwards | Stays above the sample's top-5% line |
|---|---|---|---|
| 1382360173684564352 | 81.4 | 100% | 69% |
| **1095721237536095872** | 80.4 | 99% | **99.5%** |
| 3659744312981952640 | 80.0 | 68% | 35.5% |

The top scorer depends heavily on its distance: one list gives an orbit reaching 60 kpc and the other 340 kpc. The pick was the only one of the three to hold up.

## The pick

- RA 116.6022, Dec +66.3444, G 17.6, line-of-sight speed -332.3 km/s.
- Distance 20.9 kpc (SPDist) and 20.2 kpc (SpecDis).
- The orbit runs from 7.8 to 60.8 kpc from the centre and rises up to 24.5 kpc from the disk. Spin (Lz) is -2,939 kpc km/s.
- [Fe/H] -1.78, [alpha/Fe] 0.41, which is on the low side for its iron.
- It swings farther from the disk than typical Antaeus stars (arXiv 2504.20327).
- **Weak spot:** the Gaia DR4 parallax is 1.4 sigma larger than expected. At the distance from that parallax alone, 7.8 kpc, the star would orbit forwards.
- Not in VSX, the TESS candidate lists, Gaia's orbit and variable star lists, LAMOST, APOGEE DR17, GALAH, or two published lists of halo stars. SIMBAD was down, so we couldn't check it.
- Skydex: not submitted. It is one more example of a known kind. A sharp spectrum with detailed chemistry could change that.

## Extra: are any stars escaping?

We ran the same orbits for 10,019 stars with Gaia DR4 motions. 169 seemed to be escaping or on huge orbits. For the 166 whose orbits reach past 100 kpc, DR4 parallaxes average 1.57 +- 0.03 times what the listed SPDist distances predict, against 0.96 for ordinary stars. They sit closer than listed on average, so they move slower too. A simulation with ordinary 20 to 30% distance errors makes as many false fast stars as we saw. No real escapee is needed.

## Tips

- VizieR lists of 400 ids silently returned almost nothing (190 of 10,591 rows). Lists of 100 worked for every star.
- galpy hangs forever if a proper motion is missing. Drop DR4 stars that have positions only.
- Use DR4 parallaxes as a group check on any distance list: average many faint stars even when each one is too noisy.
- Next: rerun the top 20 of the full table with DR4 motions, then check SIMBAD.
