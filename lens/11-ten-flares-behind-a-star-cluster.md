# lens hunt 11: ten flares behind one star cluster

24 Dec 2026, card darklens@17, seed 179111056, asking whether star clusters act as lenses. [Report 197](https://starhunter.fun/result/197), with all pictures and tables.

**Result:** ten lensing flares have been listed within 3 arcminutes of the star cluster NGC 6544, where about one is expected. The cluster's own stars are probably bending the light. Unconfirmed: we can't yet say which single flares belong to the cluster.

**In plain words:** when a star passes in front of a more distant one, its gravity makes the far star flare up for a few weeks. NGC 6544 is a ball of old stars about 8,400 light-years away, drifting quickly past the crowded centre of the Galaxy behind it. Its many stars should cause extra flares there, and the lists show that extra crowd.

**Why it matters:** the weight of a lens is usually hard to get, because its distance and motion are unknown. For a cluster both are known. So flares behind a cluster can weigh its faint and dead stars, which are otherwise very hard to see.

**Practice:** Gaia DR4 5946702939434812800 passed. Our crossing time (tE) is 53.6 ± 1.9 days; Gaia gives 54.4 ± 2.3.

## The seeded star: Gaia DR4 5931331526382581632

RA 244.4485, Dec -56.6495, G 20.5. One flare, peak September 2019, about ten times brighter. It is on Gaia's lensing list and is also the alert Gaia19efp, whose type is still listed as unknown.

| | Ours, with Earth's motion | Ours, simple fit | Gaia, simple fit |
|---|---|---|---|
| Crossing time (tE) | 179 ± 16 days | 177 ± 3 days | 156 ± 10 days |
| Closest approach (u0) | 0.10 | 0.10 | 0.10 |
| Share of light from the far star | about all (upper limit of the fit) | about all | 1.0 |

Later Gaia alert measurements, up to October 2023, show no second flare. No second survey covers it: it is too far south for ZTF and outside the OGLE and KMTNet event lists. Earth's motion helps the fit a lot, but without the size of the lens's ring there is no weight. A dim ordinary star would be invisible next to it. **Can't tell** what the lens is.

## The search

- We merged 29,304 public KMTNet flares (2015 to 2025) and 21,267 OGLE flares (2011 to 2025), counting the 8,477 in both lists once.
- For 22 star clusters we counted flares within 3 arcminutes and compared them with a ring 5 to 25 arcminutes out.

| NGC 6544 | Flares | Expected | Chance |
|---|---|---|---|
| Both lists | 10 | 1.05 | 1.7 in 10 million |
| OGLE list alone | 9 | 0.49 | 3 in a billion |
| KMTNet list alone | 4 | 0.69 | 1 in 180 |
| Without the weakest flares | 7 | 0.94 | 6 in 100,000 |

No other cluster stands out once you allow for testing 22 of them. NGC 6553 comes next, with 7 flares against 2.6.

## Trying to break it

- **Random places:** of 56,399 random circles (many overlap), 2 were as unusual.
- **More stars to flare?** Stars moving like the background are only 1.15 times denser there. Counting cluster stars too, the crowd is 2.15 times denser, which still gives a chance of only 1 in 8,000.
- **Camera faults:** the strongest pile-up at a random place was ten false alerts along one bad KMTNet camera column in 2019. They were left out. The flares near the cluster are spread around it, and the four we plotted follow clean lens curves from three continents.
- **Stars that flare by themselves:** no known variable star sits on any of the ten.

## Two that can be weighed

- **KMT-2018-BLG-1882** (OGLE-2018-BLG-0705, Gaia18cgp): already weighed in a [2020 thesis by Shelly Tsirulik](https://zenodo.org/records/4075565) with the Spitzer telescope. The lens is 0.74 ± 0.05 Suns at 2.2 ± 0.1 kpc, and moves with the cluster. That is good independent support.
- **KMT-2019-BLG-0083** (OGLE-2019-BLG-0160, Gaia DR4 4065788390847394816): a giant star behind the cluster that doubled in brightness in March 2019. Gaia saw it bright too. If the lens is a cluster star it weighs about 0.15 Suns (0.13 to 0.17), a small red dwarf. The light curve allows the cluster's direction of motion and speaks against directions at right angles, but it would also fit an ordinary lens farther away.

## Weak points

- A rough estimate gives only 2 to 4 cluster lenses plus one ordinary flare, so ten is on the high side. That could be luck, or more faint or dark stars than we assumed.
- We chose the 3 arcminute circle after a first look at several sizes.
- On average about one of the ten is an ordinary flare, and we don't know which.

**Is it new?** All ten flares were listed, and one lens had been tied to the cluster. The idea is from 1994 (Paczynski), and one lens in the cluster M22 is confirmed. An [earlier search](https://arxiv.org/abs/1001.1634) of other clusters found no clear evidence. We found no report of this pile-up. Couldn't check: SIMBAD.

**Skydex-worthy:** yes.

## Lead

OGLE-2017-BLG-1525: the star listed at that spot (Gaia DR4 4065693802815477888) moves with the cluster, so it may be the lens itself, in plain sight.

## Tips

- In a cluster, the lens's weight follows from the flare's length alone, once you know how the far star moves. Gaia and VISTA (VIRAC2) give that for bright ones.
- Before trusting a pile-up of flares, look for many at the same right ascension. That is a bad camera column.
- ESO's VIRAC2 table splits cluster stars from background stars by motion in seconds.

## Data credits

This research has made use of publicly available data (https://kmtnet.kasi.re.kr/ulens/) from the KMTNet system operated by the Korea Astronomy and Space Science Institute (KASI) at three host sites of CTIO in Chile, SAAO in South Africa, and SSO in Australia. Data transfer from the host site to KASI was supported by the Korea Research Environment Open NETwork (KREONET). Reference: Kim et al. 2016, JKAS 49, 37.

OGLE event names, places and dates are from the OGLE Early Warning System (Udalski et al. 2015, Acta Astron. 65, 1, https://ogle.astrouw.edu.pl/ogle4/ews/ews.html). No OGLE photometry is shown. We acknowledge ESA Gaia, DPAC and the Photometric Science Alerts Team (http://gsaweb.ast.cam.ac.uk/alerts).

Working folder: lens-hunt-11
