# tesstno hunt 2: Aquarius

21 Dec 2026, card tesstno@3.

**Practice:** Haumea in S50 was recovered at SNR 77.6 (18.6 in one 10-minute frame; 26.49 e/s at mag 17.22).

**Patch:** seed 479687464, try 1, Aquarius RA 328.4131 Dec +0.3736 (b -39.2), sectors 42, 55, 82 and 92. S82 was picked (22.7 clean days of 200-s frames, 9,991 kept, 506 1-hour coadds, 5 blocks).

**Result:** ruled out. The best real score was 7.92 (x21 y55, 0.47 px/day, only in blocks 1-2) against a shuffled best of 7.49 with the same blocks 1-2 pattern. The best real score at 1 px/day or more was 6.42. Planted movers: 7 of 10 found at mag 18.5, 1 of 10 at 19.0. SkyBoT (C57) lists 15 main-belt and Hungaria asteroids of V 18.8-22, all fast.

**Lesson:** per-block stacks had a smooth sky pattern (sd 0.65 against 0.08 expected) that hid the planted movers. Removing a Gaussian (4 px) blur per coadd cut the noise about 5x (the mask was then 53%).

Star Hunter report 54. Working folder: `tesstno-hunt-2/`
