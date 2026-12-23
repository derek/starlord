# losttno hunt 2: none qualified

21 Dec 2026, card losttno@3, seed 446356588. This version of the card adds an H <= 7.5 filter (222 objects), a V < 23 rule, a stop after 60 objects, and counts only dates 30+ days outside the arc.

**Result:** none of the first 60 qualified, so there was no NSC search. That is a real result. 14 had boxes under 600", but all were V >= 23.08. The closest was 2003 UG292 (a 43.4, e 0.10, i 7.1, seen 2003-10-23 to 12-21): V 23.08 and 80" on 2003-09-18, which is before DECam anyway. Horizons gave no uncertainty for 2019 QA136.

Star Hunter report 51. Working folder: `losttno-hunt-2/`

## Tips

- Horizons with CSV_FORMAT=YES and ANG_FORMAT=DEG parses cleanly (fields 3, 4 are RA/Dec, 5 is V, 7, 8 are 3-sigma).
- Lesson: with H <= 7.5 at about 40 AU, V is about 23-24, so V < 23 almost never passes.
- Data Lab TAP answered in 4 s, though the field notes said it was down.
