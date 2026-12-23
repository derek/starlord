# vanish hunt 2: a light in Andromeda that switched on and is slowly fading

23 Dec 2026, card vanishedstar@1, seed 730264. [Report 144](https://starhunter.fun/result/144), with all pictures and tables.

**Result:** nothing vanished. 2,326 old stars (Pan-STARRS, 2010-14, magnitude 14 to 19.5) were compared with ZTF photos from August 2025 to July 2026. The recipe flagged 74 and we looked at all of them: 67 still there, 5 couldn't be checked in the glare of a bright neighbour, 2 faded, 0 gone.

**Practice:** M31-2014-DS1, the known vanished star, was the only one flagged of 553, as the card expects.

## The four patches

Each is a circle of radius 0.12 degrees.

| Patch | Galaxy | RA, Dec | Old stars | Checked | Crowded, left out | Too few photos | Too bright | Flagged |
|---|---|---|---|---|---|---|---|---|
| 1 | M33 | 23.4259, +30.5794 | 2,277 | 1,274 | 975 | 18 | 10 | 70 |
| 2 | M31 | 10.9133, +41.4298 | 466 | 342 | 16 | 92 | 16 | 2 |
| 3 | M31 | 11.5215, +41.9919 | 370 | 343 | 14 | 0 | 13 | 0 |
| 4 | M31 | 11.0496, +42.0268 | 407 | 367 | 26 | 0 | 14 | 2 |

Planted vanishings: with each star's own entry deleted from the new lists, the recipe would flag 2,242 of 2,326 (96%).

In the bright centre of M33, many old "stars" are clumps of glowing light. There, "still there" often means the light looks the same then and now.

## Pick: Gaia DR3 387313180021884288 (unconfirmed signal)

RA 11.14665, Dec +42.01646, in the outer disc of Andromeda. Gaia DR4 gives it a 99.9999% chance of belonging to Andromeda.

| When | Source | Brightness |
|---|---|---|
| Oct 1953, red plate | Palomar | unclear: a faint excess at 3.2 times the noise, matched by 11 of 400 empty places |
| Nov 1986, red plate | Palomar | not there; every comparison star of red magnitude 19.5 to 20.0 is |
| Sep 1987, blue plate | Palomar | not there; every comparison star of green magnitude 20.0 to 20.5 is |
| Jan 2002 | XMM optical camera | V 20.1, and bright in ultraviolet |
| Oct 2002 | SDSS | g 19.7, r 19.6 |
| 2011 | Pan-STARRS | r 19.2 |
| 2014 to 2016 | Gaia | G 19.6 falling to 20.5 |
| 2018 | ZTF | r 20.3 |
| 2021 | ZTF | r 20.9 |
| 2025 | ZTF | r 21.3 |

- The fading is not a star-list error: brightness measured directly in 43 ZTF photos drops by about 1.0 magnitude from 2018 to 2025-26.
- ZTF near-infrared light has stayed close to i 20.1 since 2018, and Spitzer and WISE show star-like infrared colours. That looks like a cool star beside a hot source that is dying down.
- Gaia sees no sideways motion, so it is not a nearby star that moved.
- Gaia DR4's low-resolution data hint at a strong red hydrogen line.

As a control, a neighbour 9 arcseconds away stays between red magnitude 19.82 and 19.92 in ZTF from 2018 to 2025.

**What it may be:** a symbiotic nova, an outburst lasting decades on a white dwarf fed by a red giant. A luminous blue variable is also possible. An ordinary nova fades in months, and the infrared colours don't fit a quasar. Only a spectrum can settle the type.

**Is it new?** The source is already catalogued; the outburst and the fading are not reported anywhere we looked. (Corrected on 23 Dec 2026: the first version of this note missed these listings.)

- H II region 3034 in Azimlu et al. 2011, from hydrogen-light photos.
- A cool luminous star, 4200 K, in red supergiant lists (Massey et al. 2021 and 2023, Ren et al. 2021), and a blue supergiant according to one machine-learning list.
- A far-ultraviolet source in the UVIT survey of Andromeda.
- ZTF alert ZTF23aavfamc, made automatically because the star is fainter than in ZTF's reference picture.

- Gaia DR3 gives it a 44% chance of being a quasar, but two later studies (Hughes et al. 2022, J-PLUS) class it as a star.
- APM-North, a list made from the 1950s Palomar plates, has a faint red object 1.7 arcseconds away. Measured directly, the 1953 red plate is too noisy there to say whether the star was present, so it may have existed at a fainter level before 1987.

These come from a second, complete search on 23 Dec 2026: 281 VizieR tables cover this spot, each was asked on its own, and 35 list something here. The one that gave no complete answer is an index of archived spectra and images.

Together they fit a hot, hydrogen-bright source beside a cool star. None of them mentions a change in brightness. Not found in VSX, Gaia's variable-star classes for DR3, Gaia alerts, the copy of the Transient Name Server list at Fink, the Rochester supernova list, an M31 nova table, a symbiotic star database, Skydex, or 13 papers on Andromeda's variables, novae and quasars. SIMBAD, reached through its mirror at simbad.cfa.harvard.edu, lists it only as the H II region and the Ren et al. star. Single NEOWISE photos couldn't be checked.

**Skydex-worthy?** Yes, as a candidate of unknown type. Nothing has been submitted.

## The other faded star

M33 Var C (RA 23.39626, Dec +30.60008) is 1.6 magnitudes fainter than in 2010-14. It is a famous luminous blue variable that has gone up and down for a century.

## Tips

- Look at the old Palomar plates for every faded star. If it is missing there too, it was an outburst, not a star that vanished. Test the plate's depth with nearby stars of known brightness.
- ZTF's green-light list near magnitude 21.3 only holds the nights when the star looked bright, so it hides fading. Measure on the photos.
- A VizieR search over all catalogues at once can stop early without saying so. Even a search volume by volume can be cut short. Ask the CDS MOC server which tables cover the star, then query each one alone and check that the answer is complete.
- Skydex's own checker also queries NED and ZTF alerts. Run it before calling something new.
- CFHT cut-outs can land on a blank strip between chips. Pick the chip where the star has real pixels.

Working folder: `vanish-hunt-2/`
