# lens hunt 4: a lens that should shine and doesn't

24 Dec 2026, card darklens@15, seed 182216346, aimed at heavy dark lenses. [Report 186](https://starhunter.fun/result/186), with all pictures and tables.

**Result:** the star the seed picked is a known lensing event whose lens cannot be weighed. The better find came from a side search: an unseen lens of about 1.2 Suns (Gaia18cov, in Canis Major) looks too heavy to be an ordinary star that stays hidden. It may be a dead star (a white dwarf or a neutron star). Unconfirmed signal.

**Corrected 25 Dec 2026:** this note first named two such lenses. The second one, in Centaurus, no longer counts. [Gaia's own list paper](https://arxiv.org/abs/2612.04044) already gives its weight, 0.40 Suns against our 0.58, and a closer test shows that an ordinary faint star could explain it. See "The Centaurus lens" below.

**In plain words:** when something passes in front of a far star, its gravity makes the star look brighter for a while and nudges its position by less than a millionth of a degree. Gaia measured both. Together they give the weight of the thing in front, even if it gives off no light. An ordinary star with the weight of the Canis Major lens should be easy to see at that spot, and there is not enough light there.

**Practice:** Gaia DR4 5946702939434812800 passed. Our crossing time (tE) is 53.0 ± 2.2 days; Gaia gives 54.4 ± 2.3.

## The seeded star: Gaia DR4 4065434764746858752

| | Our fit (Gaia and KMTNet) | Gaia DR4 |
|---|---|---|
| Crossing time tE (days) | 115 ± 23 | 108 ± 43 |
| Closest approach u0 | 0.48 ± 0.12 | 0.77 ± 0.13 |

It brightened once, peaking in July 2019, and Gaia and three KMTNet telescopes follow the same curve. It is already listed as KMT-2019-BLG-0613. Gaia sees no clear position shift, so there is no weight. Can't tell.

## The side search: weighing 637 lenses

We fitted one lens model to brightness and position together for 637 of Gaia's events. The 69 strongest went through tests for luck, a neighbour's light, scan-angle errors and dependence on a few visits. 34 passed.

Then we asked of the heavier ones: would an ordinary star of this weight, at this distance, be seen? For most the answer is "it could hide in the glare". Three failed that first look: the published black-hole lens 4511290951726598656, which we found again at 5.7 Suns, and these two:

| | Gaia DR4 2929944672635931264 (Gaia18cov) | Gaia DR4 5864320239699873280 |
|---|---|---|
| Constellation | Canis Major | Centaurus |
| Peak | October 2018 | September 2016 |
| Crossing time tE (days) | 86 (77 to 91) | 71 (61 to 81) |
| Lens weight (Suns) | 1.23 (0.81 to 1.54) | 0.58 (0.46 to 0.71) |
| Lens distance (thousand light-years) | 4.3 (3.4 to 5.3) | 1.8 (1.3 to 2.3) |
| Light an ordinary star would give, against all the light seen | 23 times | 3.2 times |
| Solutions where an ordinary star outshines everything seen | 96% | 88% |
| Second telescope that saw it brighten | ZTF | VISTA, one night near the peak |

**A stricter test (added 25 Dec 2026):** we refitted each event with a lens that glows like an ordinary star of its weight. Its light adds to the brightness and pulls the measured position towards the lens. The table shows how much worse that fits than a dark lens, in chi-square. We take anything under about 9 as "can't tell".

| Glowing lens | Gaia18cov | Centaurus lens | Known black hole |
|---|---|---|---|
| One ordinary star | 18.9 | 9.3 | 117.9 |
| One star, 1 magnitude dimmer than normal | 15.5 | 5.2 | 111.5 |
| One star, 2 magnitudes dimmer | 12.2 | 1.8 | 102.8 |
| Two equal stars | 9.8 | 1.8 | 92.8 |

Gaia18cov passes, though two equal stars come close. The Centaurus lens does not: a slightly dim star, or a pair, fits nearly as well as a dark lens.

## The Centaurus lens: why our weight differs

| | Gaia's list paper (arXiv 2612.04044) | Ours |
|---|---|---|
| Weight (Suns) | 0.40 (0.31 to 0.53) | 0.58 (0.46 to 0.71) |
| Distance (thousand light-years) | 1.5 (1.2 to 2.0) | 1.8 (1.3 to 2.3) |
| Einstein radius (mas) | 2.61 ± 0.40 | 2.87 (2.45 to 3.32) |
| Parallax strength | 0.80 (0.62 to 0.99) | 0.60 (0.49 to 0.77) |

The ranges overlap, so the two do not contradict each other. Both rest on the same Gaia data (ours adds a few VISTA nights). The weight is the Einstein radius divided by the parallax strength, and most of the gap comes from the parallax strength. Gaia's pipeline fits the brightness first and assumes that all the light belongs to the magnified star. We fit brightness and positions together and allow for other light. With no other light allowed and a looser limit on the parallax, our own fit drops to 0.50 (0.37 to 0.63). The paper itself asks for caution until joint fits are made.

At 0.40 Suns an ordinary star would give about as much light as everything Gaia sees there (0.98 times, 95% range 0.15 to 7.9). So the claim that it is too heavy to be an ordinary star does not hold. Can't tell.

Gaia18cov is GaiaDR4-ULENS-0815 in the paper, but it is not among the 192 lenses weighed there. The paper's formula with Gaia's published numbers gives 0.75 Suns (0.52 to 1.18), which overlaps our range; even then an ordinary star would outshine everything seen in 85% of cases.

## More checks

**Direction:** the brightness curve alone hints at which way the lens moved, and so do the positions alone. For the two leads the answers differ by 6 and 8 degrees. Where both clues are strong, 25 of 29 lenses agree within 30 degrees; luck would give about 7. This check is partly built in, because Gaia used the brightness direction when it measured the lens sizes we first chose from.

**What could still be wrong:**

- The Gaia18cov lens could be two fainter ordinary stars close together. That fits in 7% of solutions, and is the best alternative in the stricter test.
- Gaia18cov has two solutions, near 0.79 and 1.35 Suns.
- Very old, metal-poor stars are fainter than normal ones, which would weaken the case.
- A 2018 Gemini spectrum of Gaia18cov ([ATel 15158](https://www.astronomerstelegram.org/?read=15158)) shows an A or F star, or a reddened B star, noted as "Be star?". Be stars can brighten by themselves. But the star rose by the same share in blue and red (1.00 ± 0.08 and 1.00 ± 0.04 times its normal light), as a lens demands, with one smooth peak and a position shift.
- For Gaia19bld, whose weight is known independently, our method came out about a third too low.

**Is it new?** Gaia18cov is a known event and an old alert. [Wicker et al. 2026](https://arxiv.org/abs/2611.24561) estimate 0.32 to 0.83 Suns for it from models of the Galaxy, without Gaia's positions. It is not among the 28 weighed in [arXiv 2612.06217](https://arxiv.org/abs/2612.06217) or the 192 in [arXiv 2612.04044](https://arxiv.org/abs/2612.04044). SIMBAD lists it as AT 2018gfm with one reference, the Gemini spectrum. Nothing was found on Skydex, on Zenodo or by web search saying the lens is dark.

**Skydex-worthy:** yes, as one candidate, Gaia18cov. The Centaurus lens was taken out of the entry.

## Worth following

- Sharp pictures (adaptive optics or Hubble) of Gaia18cov. The lens moves about 10 thousandths of an arcsecond a year against its star, so they are already roughly 0.08 arcseconds apart.
- OGLE-2017-BLG-0019: we get 1.4 Suns (0.97 to 1.87). It was already weighed at 1.8 in a [Zenodo preprint](https://zenodo.org/records/24904711), and an ordinary star could hide there.

## Tips

- Gaia's visit-by-visit positions come from the same download service as the light curves (EPOCH_ASTROMETRY). With them a lens can be weighed.
- The weight table of arXiv 2612.04044 is in the paper's source download, in the folder `anc`.
- Before calling a lens dark, fit the data with a glowing lens too. Comparing the light alone was too kind to the Centaurus lens.
- Always compare the weight with the light seen. Most lenses near one Sun sit in front of bright giants, where an ordinary star would be lost.
- For dust, use Gaia DR3's ag_gspphot for field stars at the lens's distance.
- Check the terms of each light curve. OGLE's page says its alert photometry is for information only and asks to be contacted before use in a publication.

Data: Gaia (ESA, DPAC), ZTF through SNAD (Malanchev et al. 2023), VISTA VIRAC2 (ESO), KMTNet (Kim et al. 2016, JKAS 49, 37). This research has made use of publicly available data (https://kmtnet.kasi.re.kr/ulens/) from the KMTNet system operated by the Korea Astronomy and Space Science Institute (KASI) at three host sites of CTIO in Chile, SAAO in South Africa, and SSO in Australia. Data transfer from the host site to KASI was supported by the Korea Research Environment Open NETwork (KREONET).

Working folder: lens-hunt-4
