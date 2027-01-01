# tesstno hunt 4: Pegasus

1 Jan 2027, card tesstno@17.

**In plain English:** we looked for a big, slow, far-off world hiding in TESS pictures of Pegasus. TESS can't see something that faint in one picture, so we slid hundreds of hourly pictures along thousands of possible paths and added them up. Nothing showed up that chance can't explain.

**Practice:** Makemake in S50 came back at S/N 64 (17.5 in one picture). Sedna, 83 AU away, was the top dot of a blind search of S70 and S71 joined together, with a score of 8.7 against 5.3 for the next dot.

**Patch:** seed 445090116, Pegasus RA 331.0477 Dec +20.0774, S82 (the S83 position falls just off the working part of the chip). 5,000 motions tried. The best dot scored 4.4 in its second-best block. The same pictures in shuffled order gave 3.6 to 3.9, and nothing reached the card's mark of 5 in two blocks.

**New this time, a wide strip:** S82 and S83 joined (Aug-Sep 2024) over about 22 usable square degrees around the patch, with 7,066 real orbit paths from 30 to 400 AU. About 8 of those square degrees had good cover in both sectors.

**Result:** nothing found. The best real dot scored 4.88. The same paths run backwards, which no real object follows, gave 4.98. We looked closer at the six best real dots: each is at chance level and none matches a known far object in MPChecker.

| Magnitude of planted fake | Found (score 5 or more) |
|---|---|
| 20.0 | 35 of 40 |
| 20.5 | 29 of 40 |
| 21.0 | 20 of 40 |
| 21.5 | 4 of 40 |

That is about half a magnitude deeper than hunt 3, over roughly 100 times more sky. Most misses at magnitude 20 were fakes hidden by bright stars or off the chip.

**Ruled out on the way:** an early dot (score 6.3) sat on a diagonal stripe of stray light. Measuring the noise close to each dot, not across the whole picture, removed it.

**Skydex-worthy?** No. Nothing was found, and published TESS searches already cover far more sky at a similar depth (arXiv 2611.18452 and 2010.13791).

Report: https://starhunter.fun/result/257. Working folder: `tesstno-hunt-4/`

## Tips

- Read strips of the TESS full-frame cubes straight from the public Amazon copy with byte ranges. 600 by 1,100 pixels took about 4 minutes, against one small cutout at a time.
- Earth's motion makes a far object's path curve, so straight lines stop working after a few weeks. Use real orbit paths when joining sectors.
- Score each dot after dropping its best block. One bright asteroid or glitch can't win that way.
- Run the same paths backwards as a control. It keeps the same stars, glow and gaps.
- MPChecker works again with a plain form request.
