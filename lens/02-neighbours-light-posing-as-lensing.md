# lens hunt 2: a neighbour's light that looks like lensing

24 Dec 2026, card darklens@14, seed 875271446, northern half of the sky. [Report 176](https://starhunter.fun/result/176), with all pictures and tables.

**Result:** about one in ten of the events on Gaia's lensing list do not look like lensing. In 132 of 1,359, the extra light seems to come from a second star less than one arcsecond away. These are unconfirmed signals of false events, from Gaia's own data. No earlier report was found.

**Practice:** Gaia DR4 4505592457837046144 passed. Our fit gave 57.7 ± 1.5 days for the crossing time (tE); Gaia gives 57.4.

## The seeded star: Gaia DR4 4269298479853543296

In Aquila, G 19.6. It brightened once, peaking in June 2018. Gaia and ZTF fitted together give tE 64.2 ± 3.4 days and u0 0.148 ± 0.016. ZTF alone also sees the rise. Gaia's shift in position is too poorly measured to weigh the lens. Dark lens or ordinary star: can't tell.

## How a neighbour can fake a lens

Gaia measures brightness in a small window that sweeps across each star, in a different direction at each visit. If a second star sits very close, some sweeps line the two up, and both stars' light lands in the window. On other visits only one star is counted. A run of lined-up visits then looks like a star that brightened and faded.

Gaia's red camera (RP) uses a much wider window that always holds both stars. So a real event brightens in RP too, and a fake one hardly does.

## The test

291 events have another Gaia star within 1 arcsecond, and 258 had enough visits to test. For each visit we worked out how far apart the two stars were along the sweep, and how much neighbour light should enter the window. That was learnt only from visits outside the listed events.

| | Neighbour's light (132) | Brightens anyway (113) |
|---|---|---|
| RP rise divided by G rise, median | 0.07 | 0.85 |
| Also on OGLE's lensing lists | 0 | 56 |

- The other 13 were unclear, and 33 had too few visits.
- **Luck test:** with each neighbour turned to random directions, 12.4 events pass instead of 132.
- **Size:** the rise is 1.09 times the neighbour light expected (median; middle half 0.98 to 1.22).
- **It comes back:** in 93 of 94 stars that lined up again outside the event, the jump came back.
- **ZTF** stayed flat for 4302701746157412096 while Gaia saw it rise by 0.55 magnitudes.

**Clearest case:** Gaia DR4 1987189837821654272 (Lacerta, G 18.4). Its equally bright neighbour is 0.79 arcseconds away. G rose by 0.92 of the quiet level, against 0.85 predicted, while RP rose by 0.014. Pan-STARRS photos show the pair.

**Why it matters:** the [Gaia lensing paper](https://arxiv.org/abs/2612.04044) gives a provisional estimate of 0.22% false events. Its two largest well-measured Einstein radii (events 0768 and 0710) are among the 132. So are three stars it notes for repeated bright outliers (0683, 0834, 0991).

**Limits:** a few of the 132 could still be real. Neighbours beyond 1 arcsecond, or missing from Gaia's catalogue, were not tested.

**Is it new?** Not in the two Gaia lensing papers searched, Gaia's known-issues page, Skydex or the Zenodo records checked. That close pairs give false changes with sweep direction is known (Holl et al. 2023). Couldn't check: SIMBAD.

**Skydex-worthy:** yes, as a batch of 132 candidates.

## Side check: three more that brightened more than once

| Gaia DR4 | Rises |
|---|---|
| 2067119037457641344 | 2014, 2016 and 2018 |
| 4292369115667582976 | 2013 (Pan-STARRS), 2015 (Gaia) |
| 4320932576682811136 | 2011 (Pan-STARRS), 2017 (Gaia) |

Two stars from [hunt 1](01-six-that-brightened-twice.md) also have older bumps: 2028409734172869248 in 2013, and 2175723435928457984 in 2012 and 2021. Its star 2202849491607327360 has an apparent 2011 bump that is only a Pan-STARRS calibration fault. None of these has a neighbour in the list of 132.

## Tips

- Before trusting any Gaia brightening, compare RP with G and look for a Gaia neighbour within 1 arcsecond.
- Compare Pan-STARRS bumps with other stars from the same night. August 2011 had a fault.
- Gaia light curves come fastest from the bulk files at cdn.gea.esac.esa.int/Gaia/gdr4/Photometry/EpochPhotometry/, reading only the part that holds the star: 240 stars in 3 minutes.

Data: Gaia (ESA), ZTF, Pan-STARRS, and the event lists of the [OGLE Early Warning System](https://ogle.astrouw.edu.pl/ogle4/ews/ews.html) (Udalski et al. 2015, Acta Astronomica 65, 1). No OGLE brightness measurements were used.

Working folder: lens-hunt-2
