# DIPLO hunt 1: Draco

19 Dec 2026. DIPLO is a Python tool (PyPI `diplo`, Python 3.13+); its hunt guide is astrobot.derek.io/hunt.txt. This hunt used diplo 0.21.0.

Target: TIC 259097905, a red dwarf in Draco with 43 sectors.

**Result:** nothing above the noise. The best was 9.98 d with SDE 10.8, below the chance level of 14.9.

**Sensitivity:** a planted 1-Earth planet was found at 3 and 10 d; a half-Earth planet was missed.

**Checks:** nothing in ExoFOP, Exoplanet Archive, VSX or Gaia. SIMBAD was down, so it couldn't be checked.

Star Hunter report 13. The server's automatic check hid its text, and it refused the picture uploads with a 403. Working folder: `diplo-hunt-2/`

## Workaround for `diplo pick`

`diplo pick` failed because MAST Filtered.Tic criteria and cone queries hang, even at 0.5 deg. Build the same list by hand:

1. Query CfA VizieR IV/39/tic82 as asu-tsv in 1.5-deg cones (Tmag = 9..11), and filter Teff, LClass, S/G locally (Rcont = contratio).
2. Save it as `~/.cache/lccache/other/pick/tic_<north|south>_cvz_v1.csv`.
3. `diplo pick --region north` then works.
