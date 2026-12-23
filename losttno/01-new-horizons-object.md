# losttno hunt 1: 2014 MT69

21 Dec 2026, card losttno@1, seed 107536112. The list held 991 lost objects beyond Neptune (data_arc < 60 d, last seen before 2020; 503 rows with a blank data_arc were left out).

**Pick:** the first, 2019 GV207, had no covariance (Horizons 3-sigma "n.a."). The second, 2014 MT69, qualified: 3-sigma 16-104" from 9 Jun to 28 Aug 2014, so only around its own 2014 arc. It is a Hubble-only object (MPC code 250, mags 26.4-29.0) from the 2014 New Horizons HST search. Its orbit (a 43.2, e 0.10, i 3.2) is close to Arrokoth's.

**Result:** not found. NSC DR2 has 40 DECam VR 150 s exposures on the spot from 29 and 30 Jun 2014 (depth95 about 22.6). There were 128 dots with 1-2 detections, no 3-exposure tracklet, and no 2-night link beyond random pairs. The predicted magnitude was 27.85, about 127x too faint.

**Checks:** SkyBoT W84 shows 2014 MT69 at the predicted spot, plus asteroid 2006 WW90 86" away. The Legacy Survey DR10 cutout is blank there (not covered).

Star Hunter report 47. Working folder: `losttno-hunt/`

## Tips

- The SBDB query and Horizons API are fast. Horizons CSV rows can carry an extra flag column ("*s") that shifts fields: drop NaN rows.
- Data Lab TAP sync takes about 30-40 s per query and works with plain boxes.
- MPC observations: `data.minorplanetcenter.net/api/get-obs` (GET with JSON body `{"desigs":[..],"output_format":["OBS80"]}`).
- Lesson: the 600" rule tends to pick objects only inside their own discovery window, and Hubble- or Subaru-only finds are far too faint for NSC.
