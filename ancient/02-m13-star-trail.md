# ancient hunt 2: a trail of stars leaving the cluster M13

24 Dec 2026, card ancientimmigrants@5, seed 250657546. [Report 226](https://starhunter.fun/result/226), with all pictures and tables.

**Result:** the card's own top stars look ordinary. An extra search found 101 stars, 0.9 to 6 degrees from the globular cluster M13, that move like stars it has lost. About 13 are expected by chance. Their speeds change steadily along the trail, as a model of escaping stars predicts. Others had already suggested the trail from star positions and motions. We found no published speeds along it. These are candidates, not confirmed members.

## The card

| Step | Stars |
|---|---|
| Iron-poor giants in DESI DR1 (card's box, signal above 2, speed error below 15 km/s) | 30,859 |
| No spectrum warning | 30,016 |
| Signal at least 20, with a Gaia star | 14,870 |
| Unique Gaia star | 14,143 |
| Clean Gaia fit (RUWE below 1.4) | 14,089 |
| Random sample | 300 |
| Trusted SPDist distance | 291 |
| Suspect, set aside | 14 |
| Ranked | 277 |
| Backwards | 116 |

| Gaia DR3 | Score | Backwards in 200 reruns | Stays above the sample's top-5% line |
|---|---|---|---|
| 3586294913317321216 | 84.9 | 62% | 61% |
| 4404286651909675904 | 84.2 | 60% | 65% |
| 3824664563157991424 | 83.9 | 60% | 65% |

None stays clearly unusual. SIMBAD's South African copy lists none of the three, and LAMOST DR7 has no spectrum of them. The pick of [hunt 1](01-camelopardalis-backwards-star.md) came up again by chance, at rank 9.

## The M13 trail

We searched for lost members around 135 clusters and dwarf galaxies. We looked closer at M13 because papers disagree on whether it has a trail.

A star counts if it matches M13 in Gaia motion, distance limit, iron, colour and brightness, and then in speed. The control repeats the count at 14 wrong speeds.

| Distance from M13 | Right speed | Wrong speeds, average | Wrong speeds, most |
|---|---|---|---|
| 1 to 2 degrees | 24 | 1.2 | 6 |
| 2 to 3 degrees | 22 | 1.4 | 4 |
| 3 to 4 degrees | 19 | 2.0 | 5 |
| 4 to 6 degrees | 34 | 8.0 | 15 |
| 6 to 9 degrees | 46 | 32.6 | 63 |
| 9 to 12 degrees | 53 | 50.8 | 95 |

- **Two sides.** Stars ahead of M13 lie to the southeast, stars behind it to the northwest and west, as in the model (galpy particle spray, 2.5 billion years).
- **The speed trend does not need the model.** A free line through the stars within 4 degrees changes by -2.96 +- 0.53 km/s per degree and passes 1.4 km/s from M13's own speed. The model gives -3.0.
- **Newer motions agree.** Gaia DR4 motions, with errors about 2.5 times smaller, follow the model as well for most of the stars.
- **Another telescope agrees, in small numbers.** SDSS adds three stars within 4 degrees that DESI did not observe (0.3 expected). Four of the 101 have SDSS speeds too, within 7 km/s.

Weak spots: about one candidate in eight is probably a chance match, more beyond 4 degrees. The motion cut used the model, so agreement in motion is partly built in. DESI's patchy coverage hides the trail's true shape.

## Is it new?

- Suggested before: Kuzma et al. 2025 (arXiv 2507.05590, "tentatively" tail-like) and the StarStream catalogue (arXiv 2510.14924).
- No clear trail seen: Jordi and Grebel 2010 (1008.2966), arXiv 2402.01133 and 2601.01110.
- Speeds of lost stars close to the cluster: arXiv 1606.06430 and 2402.01133.
- Couldn't check: StarStream's list of stars, so some of the 101 may be on it.
- Skydex: entry `m13-tidal-tail-desi-speeds` prepared, with code and tables.

## Tips

- When Data Lab is down, read only the needed columns of DESI's own FITS files with HTTP range requests (`data.desi.lbl.gov/public/dr1/vac/dr1/mws/`).
- ESA Gaia uploads: write the match as `contains(point(u.ra,u.dec), circle(g.ra,g.dec,r))`, with the big table in the circle. The other way round timed out. This way 4,222 stars took two minutes in lists of 100.
- A search for cluster members needs a wrong-speed control. Without it, distant rings look full of members.
- Fit the trend without the model too. Stars chosen by a model will always agree with it.
- Next: the same search for the other clusters in the list whose trails have no published speeds.
