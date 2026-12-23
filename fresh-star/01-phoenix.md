# Fresh-star hunt 1: Phoenix

19 Dec 2026. Target: TIC 41860304, a G8 dwarf in Phoenix (S2, 3, 29, 30).

**Result:** ruled out ("Wobble"). The best was 0.80 d at SDE 8.9 against 7.2 flipped, a faint sine-like wobble that lasts 3x too long to be a planet dip. A planted 1.5-Earth planet at 3.1 d was recovered.

Star Hunter report 17. Working folder: `fresh-star-hunt/`

## Tips

- The star was picked from MIT target lists S1-13 and S27-39, minus the ExoFOP TOI and CTOI CSVs.
- MAST Caom.Filtered by target_name gives dataURLs; download through `api/v0.1/Download/file?uri=` (fast).
- Full-baseline astropy BLS on 10-minute bins with about 218k log-spaced periods takes about 35 s.
- The container has no SVG renderer: draw a PNG twin in matplotlib.
