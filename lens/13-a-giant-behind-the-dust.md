# lens hunt 13: a giant behind the dust

24 Dec 2026, card darklens@18, seed 540997355, looking for gravity lenses that dust hides from ordinary telescopes. [Report 204](https://starhunter.fun/result/204), with all pictures and tables.

**Result:** a giant star in Norma became about eight times brighter in infrared light in early 2018, then went back to exactly where it was. A star passing in front of it probably magnified it. Unconfirmed: nobody has taken its spectrum.

**In plain words:** when one star passes almost exactly in front of another, its gravity works like a magnifying glass. Lens searches mostly watch in visible light, so they miss stars behind thick dust. NASA's NEOWISE looked at the whole sky in infrared every six months for ten years. We searched its record for lights that rose once and did not change colour.

**Practice:** Gaia DR4 5946702939434812800 passed. Our crossing time (tE) is 53.6 ± 2.5 days; Gaia gives 54.4 ± 2.3.

## The seeded star: Gaia DR4 4150864687891514880

RA 271.4391, Dec -12.0145, G 20.1. It is on Gaia's lensing list and is also the alert Gaia18chq. One flare, peak August 2018.

| | Ours | Gaia |
|---|---|---|
| Crossing time (tE) | 75 ± 6 days | 78 ± 13 days |
| Closest approach (u0) | 0.18 | 0.18 |
| Share of light from the far star | 1.0 (upper limit of the fit) | 1.0 |

ZTF shows the same bump and no second one through 2025. The lens's weight can't be measured. **Can't tell** what the lens is.

## The find: WISE J161946.48-492722.27

RA 244.943737, Dec -49.456186. Also 2MASS 16194650-4927222. Ks 10.4, and almost nothing in visible light.

| Date | 3.4 micron | 4.6 micron | 2.15 micron (VISTA) |
|---|---|---|---|
| 27 June 2017 | | | 0.10 ± 0.02 |
| September 2017 | 0.28 | 0.29 | |
| Early March 2018 | 2.28 | 2.19 | |
| 5 April 2018 | | | 1.12 ± 0.04 |
| 11 May 2018 | | | 0.58 ± 0.04 |
| September 2018 | 0.14 | 0.11 | |
| 2019 | 0.04 | 0.04 | 0.00 ± 0.01 |

(Magnitudes brighter than usual. The rest of 2014 to 2024 is flat to 0.02 or 0.03.)

One lens fits if the Earth's motion around the Sun is included: crossing time 142 days (126 to 174), misfit 59 for 61 points.

## Trying to break it

**Stronger after the tests**

- **A second telescope:** NEOWISE alone forecasts VISTA rises of 0.13, 1.26, 0.64 and 0.62. VISTA measured 0.10, 1.12, 0.58 and 0.53, inside the 95% ranges or at their edge.
- **An outburst:** those usually change colour, leave dust or fade slowly. This one did none of that. Its colours out to 8 micron are those of an ordinary reddened giant.
- **The Earth's motion:** it improves the fit by 112. The best of 300 fakes without it gained 45.
- **The search itself:** the same search over 278 lights also returned Gaia22bpl, a lens that was already known.

**Weaker after the tests**

- **A dark lens:** a Milky Way model gives about 0.2 Suns (0.1 to 0.6), so probably a dim ordinary star. Such a star would be too faint to see there. A black hole is very unlikely in this model.
- **The weight itself:** one lens passing two source stars, with no Earth motion, fits about as well (misfit 62). Then the weight does not hold.

**Still open**

- No spectrum exists. One showing an ordinary giant would settle lens or outburst.
- No telescope caught the climb between September 2017 and March 2018, so the top may have been higher.
- A lens with a companion was not tested.

**Is it new?** Not in the VVV or OGLE disc lensing lists we checked, Gaia alerts, VSX, TNS or Skydex, and we found no paper on it. Couldn't check: SIMBAD (down) and MOA.

**Skydex-worthy:** yes, as a candidate.

## Leads

Five more lights show one peak with no colour change in ten years. Each has too few bright visits to say more.

- **WISE J171948.28-365200.64** (August 2016, up 2.15 in both colours, with a small rise the visit before). The best next one.
- WISE J174123.46-303629.53 (March 2016), J185846.27+033028.09 (April 2016), J182137.21-155358.21 (March 2018), J180949.69-183629.86 (March 2022).

Of the 278 lights, 186 had too few NEOWISE visits or no data, so they were not tested.

## Tips

- A star too bright for VISTA can still be measured from its outer rings of light (1.4 to 4.1 arcseconds), against 2MASS neighbours in the same photo.
- VISTA photos download by name from dataportal.eso.org, with no account.
- When ZTF at IRSA is down, SNAD (db.ztf.snad.space) has a copy.
- In NEOWISE, compare the rise at 3.4 and 4.6 micron first. A lens gives the same number twice.

## Data credits

NEOWISE is a project of the Jet Propulsion Laboratory/California Institute of Technology, funded by NASA. 2MASS is a joint project of the University of Massachusetts and IPAC/Caltech, funded by NASA and the NSF. VISTA data are from ESO programme 198.B-2004. We acknowledge ESA Gaia, DPAC and the Photometric Science Alerts Team (http://gsaweb.ast.cam.ac.uk/alerts). No OGLE or KMTNet photometry was used.

Working folder: lens-hunt-13
