# oddone hunt 16: Ursa Major

22 Dec 2026, card oddone@38, seed 381664376. Patch RA 140.3695 Dec +46.3821 (b +44.7), 198 Gaia stars.

**Pick:** the second, Gaia DR3 819408807217514368 / TIC 56936997 (6.0, tied with halo giant 819481619798792064, which has no TESS series). A subgiant or small giant, G 12.27, about 1,130 pc.

**Orbit:** DR3 lists only SecondDegreeTrendSB1, and DR4 has no orbit in any nss* table (RUWE 3.85). Our joint fit (89 DR4 position passes and our own speeds from 40 RVS spectra) gives P 2.74 yr (95% 2.70-2.80), e 0.25, i 41, a0 0.54 mas, partner 0.43 Msun if dark (0.35-0.52; star assumed 1.2). Red dwarf or white dwarf, undecided.

**TESS S21 QLP:** no dips (0.90x flipped); planted 12 Earth radii 6 of 10 found.

## Suspected third star

- Position errors, a Gaia brightness wave (1.28 mmag) and Gaia's image-shape phase all share an axis of about 144 deg. It needs sharp imaging.
- A model of one faint neighbour blurred into Gaia's image: brightness and positions each give a position angle of 141-144 deg, southeast side preferred. The distance is poorly fixed (0.05-0.2", best 0.14"), 4-6.5 mag fainter. Two ordinary control stars show nothing. If the neighbour is real, a chance alignment is about 1 in 25,000.
- The orbit period holds at 2.73-2.85 yr in all tests.
- **Unexplained:** positions along that line drift by up to 0.8 mas over years with no brightness change, and no second orbit fits convincingly.
- LAMOST speeds agree but are too rough. GALEX never covered the spot, SIMBAD was down, and CADC lists no sharp image.

Report: https://starhunter.fun/result/101. Skydex: worth a small candidate entry with the third star labelled suspected; its ids were in no file on 22 Dec 2026 (commit 82bdd617). Accepted entries of the same type: hd-162635, tyc-734-755-1. Nothing submitted. Working folder: `oddone-hunt-ursa-major/`

## Tips

- Tell Gaia's two telescopes apart by the 1.78 h and 4.22 h gaps between passes (transit_id bits don't work in DR4).
- Look at the scatter, not only the mean, of position errors against scan direction, and clip outliers first.
