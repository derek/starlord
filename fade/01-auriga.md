# fade hunt 1: Auriga

22 Dec 2026, card faders@29. 391 candidates checked.

**Pick:** Gaia DR3 3448836993272291584 (RA 84.1557 Dec +33.0011), a young A5 star with 24 irregular fades of over 0.3 mag in ZTF from 2018 to 2025. The deepest was 2.2 mag in r on 23 Apr 2018, also measured in the ZTF images.

It reddens when faint, has an H-alpha emission core (LAMOST 2014) and a strong infrared excess: UX Orionis type behaviour. It is already a listed Herbig Ae star (arXiv 2601.12007; Zhang 2022; Vioque 2020). VSX says RS, Gaia DR4 class S. We did not find it listed as a UX Ori fader; SIMBAD couldn't be checked. Rated "notable", a re-find.

**Others:** V0488 Cep (known UX Ori star) and 428909457258627200 (known young star, few ZTF points). Most other deep dimmers were eclipsing pairs. Avoid re-picking these.

Report: https://starhunter.fun/result/99. Working folder: `fade-hunt/`

## Tips

- Rank candidates with gaiadr3.vari_summary (range > 0.3, skewness > 1, low abbe, not an eclipsing binary, parallax S/N > 5).
- IRSA nph_light_curves stalls under parallel use. The SNAD copy is fast: `db.ztf.snad.space/api/v3/data/latest/circle/full/json?ra=&dec=&radius_arcsec=2` (4 threads, 391 stars in 3.5 minutes).
- ZTF images: IRSA ibe/search then ibe/data cutouts work. IRSA TAP refused a query with many OR'd cones.
