# Vetting the supernova candidates

As of 23 Dec 2026 (UTC). All 85 lights from steeptno hunts 3, 5 and 7 to 11 were graded with shape fits and lookalike checks. Lights are named hunt-number, so 9-4 is hunt 9's light 4.

**Grades: 42 strong, 40 possible, 3 unlikely.** All are still candidates; none has a spectrum. The first round gave 38, 44 and 3. Evidence from [other telescopes](other-telescopes.md) then raised 9-2, 9-27, 10-12 and 10-21 to strong.

**These grades are provisional.** The chip-edge problem below is not yet applied, and the lights of hunts 12, 13 and 14 are not graded. A final vet is planned.

- **Best:** 9-4 (Sep to Dec 2014; smooth rise, peak and fade; no close template; maybe very luminous, about -21 if photo-z 0.33 holds). Then 10-2, 9-13, 10-1, 9-8, 10-13, 10-11, 10-3, 7-4, 8-I, 9-12, 9-9.
- **Unlikely:** 5-2 (already shining in 2015-2016, rebrightened in 2017), 10-14 (flickering galaxy core), 11-5 (cosmic-ray speck).
- **Only "possible", though older notes ranked them high:** 9-1, 9-3, 8-G, 11-1 (too few nights).
- Hunt 10's light 22 is hunt 11's light 17.

Working folder: `supernova-hunt/vetting/` (`REPORT.md`, `grades_85_lights.csv`, `all_measurements.csv`, `code/`). Videos of 9-4, 9-2 and 10-1 are in `supernova-hunt/videos/`.

## Traps

- **Chip edges.** Legacy Surveys cut-outs with a side under 98 px can be misplaced. There are 181 such photos in 37 of the 85 lights. Lining up neighbours with the DR10 catalogue, 19 of 40 testable cut photos are misplaced by over 0.8", against 0 of 34 full-size ones. The list is `vetting/chip_edge_photos.csv`. In the final vet, drop these photos or use whole chips, and regrade. 9-2 has none and 9-4 uses whole chips, so both are safe. Four Feb 2016 photos of 10-1 (exposures 514826-514828, 516805) are chip-edge cuts, and the one looked at is misplaced: drop them.
- **Erased lights.** Some DR10 processed copies have a short-lived light erased with no mask flag (5 of 186 photos checked). Check a surprising "absent" against the original: `datalab.noirlab.edu/svc/cutout?col=nsa&siaRef=<file>&extn=<n>` (returns the whole CCD; some files give 500).
- **Template fits** are weak evidence with 3 or 4 points: nearly anything fits. The known type II LSQ14ebu came out as type II, but with a rough fit.

## Photo route

legacysurvey.org exposures-tgz gives calibrated DECam stamps. It returns error 500 for about half the positions; then use viewer/image-data and dq-data per CCD.
