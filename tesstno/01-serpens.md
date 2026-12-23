# tesstno hunt 1: Serpens

21 Dec 2026, card tesstno@1. A shift-and-stack search for far movers in TESS images. "starhunt tno" is this card.

**Practice:** Makemake in S23 was recovered at SNR 130 (43 in one 30-minute frame; 27.8 e/s at mag 17.03).

**Patch:** seed 655010047, try 2, RA 238.6986 Dec +4.2043 (Serpens, b +40.7), S51 only. S51 has heavy scattered light: 1,379 usable 10-minute frames (blocks BTJD 2699-2705 and 2706-2718).

**Result:** nothing. Across 3,463 motions of 0.3-4 px/day, the best real score was 6.46 against 6.64 shuffled, both on star-mask edges. Planted movers: 8 of 9 found at about mag 16.9, 4 of 9 at about 18.4. SkyBoT lists only main-belt asteroids of V 19-21.6, which are too fast.

Star Hunter report 48. Working folder: `tesstno-hunt/`

## Tips

- The TESScut REST limit is 10,000 px (98x98 is fine).
- FLUX_BKG is all 0 in TESScut; use the frame median.
- Mask pixels that are bad in a no-motion stack, or edges make fake dots.
- A 3,463-motion pass on 1-hour coadds takes about 3 minutes.
