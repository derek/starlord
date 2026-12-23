# tesstno hunt 3: Pegasus

22 Dec 2026, card tesstno@15.

**Practice:** Makemake in S50 was recovered at SNR 43.

**Patch:** seed 879652842, Pegasus RA 324.1909 Dec +7.0495, S82 (S55 too).

**Result:** ruled out. The best dot scored 5.9 against 4.6 by chance, but it appears in blocks 2 and 5 only and sits on a detector stripe. Planted movers: 14 of 20 found at mag 20.0.

**Big improvement:** a per-pixel straight-line fit per TESS orbit, 4-px glow removal and inverse-variance weights together reached about 1.5 mag deeper than hunt 2. The fast stacker (`tnostack.py`) does all motions in 10 s.

Report: https://starhunter.fun/result/91. Working folder: `tesstno-hunt-3/`

## Tips

- SkyBoT hangs with loc=C57; loc=500 works. MPChecker's script errors.
