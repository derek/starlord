# boom hunt 1: Libra

23 Dec 2026 (UTC), card supernova@1, seed 788656099. Patch RA 222.66436 Dec -16.25201. "starhunt boom" is the supernova card.

**Result:** no supernova. 94 lights passed the search: 42 were glare from Alpha Librae, 37 known asteroids at standstill, 13 steady or noise, 1 a probable unlisted asteroid (126013_13165, 7 Mar 2016) and 1 a slow mover that was already listed (see below). The search found 15% of planted fakes. Bonus draws 2, 5 and 9 were not checked (Data Lab down).

## The slow mover: almost certainly already listed (GCT0065)

NSC 124989_13502, VR 22.6, is on one path in all 20 DECam VR photos of 20-24 May 2015. Position: RA 223.17366 Dec -15.84073 at MJD 57166.008.

It is almost certainly **GCT0065**, listed by Gioele Cerati in the Skydex entry [gct-archive-407-tnos](https://skydex.org/gct-archive-407-tnos.md) (`catalog.csv`) and on cerati.org/astronomy.html. That object is marked as submitted to the Minor Planet Center, with no designation yet.

- Its orbit (a 44.05, e 0.107, i 4.97, seen 2014-2023, H 6.8) passes 4.6" from our path and matches our speed to 0.06" over 4 days. No other nearby listed orbit matches as well.
- This is not proven by position, because its sightings and mean anomaly are not published.
- A Skydex entry is drafted as an independent recovery, with Cerati credited as the first finder (`decam-2015-gct0065-independent-recovery`). Nothing goes to the Minor Planet Center.

**Lesson:** a position search of Skydex finds nothing for objects listed by orbit only. For any slow mover, first test the orbits in the gct-archive-407-tnos catalogue, the positions in Hugging Face `huangzs/decam-tno-candidates`, and the Minor Planet Center's isolated tracklet file. Cerati has already searched NSC DR2 for these (arXiv 2611.14330), so slow movers seen there on 4+ nights are often taken.

Report: https://starhunter.fun/result/120. Working folder: `boom-hunt/`

## Tips

- Patches near the ecliptic fill with asteroids standing still. Run SkyBoT (-rd is degrees, -rs arcsec) on every light. It later blocked our address (403).
- Avoid patches with naked-eye stars. Check leftovers for drift between photos.
- Cutouts from `datalab.noirlab.edu/svc/cutout` with SIZE and the right extn work when the archive is down. `code/chip.py` works out which chip holds a position.
