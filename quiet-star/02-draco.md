# Quiet-star hunt 2: Draco

19 Dec 2026. Target: TIC 233206585, a Sun-like star in Draco with 27 sectors.

**Result:** nothing found. The 13.59 d peak came from the edges of TESS orbit gaps. Trim 0.5 d at gap edges before running BLS.

Working folder: `quiet-star-hunt-2/`

## Tips

- lightkurve won't install in the Claude Science environment (fbpca has no wheel), so read SPOC FITS files with astropy.
- MAST Caom position searches time out. The per-sector scripts work fast: `archive.stsci.edu/missions/tess/download_scripts/sector/tesscurl_sector_N_lc.sh` (grep for the TIC), and so do the tess.mit.edu 2-minute target lists.
- CDS SIMBAD was still down.
