# Shared tips

Things that apply to more than one hunt. Service notes are from 19-23 Dec 2026 and may have changed.

## Gaia DR4

- **Clock fix.** DR4 `t_periastron` counts from J2017.5 (JD 2457936.875, so BTJD = t + 936.875; arXiv 2612.02820 Table A.2), not JD 2455197.5 as the wobble card says. With the fix, wobble 1 has dips in 10 of 63 windows against 2 of 33, and wobble 2 in 23 of 42 against 9 of 32. RAVE and GALAH speeds, eclipse timing and visit-by-visit speeds agree with it.
- DR4 was released on 2 Dec 2026 and is on ESA TAP as schema `gaiadr4`. Match DR3 ids through `gaiadr4.dr3_neighbourhood`. Some ids changed, and a query with the old id returns nothing rather than an error.
- Per-visit spectra are sometimes shifted to rest and sometimes not. Check the calcium lines first.
- Subtract `tentative_parallax_bias` from DR4 parallaxes.
- Per-visit downloads can drop the connection many times in a row when the archive is busy. Keep retrying: one worked on the 12th try.
- A star that brightens in G but not in RP may only be showing a neighbour's light. Look for another Gaia star within 1 arcsecond and check the scan direction (lens hunt 2).
- When a fit can choose between several answers, test it with deliberately wrong inputs too, such as false telescope positions. If those fit nearly as well, the lead means nothing (lens hunt 12).
- When a TESS dip looks interesting, look up Gaia DR4 orbits for every star inside the 21 arcsec pixel, not only the target (dip hunt 1).
- Bulk light curves: read parts of the files at `cdn.gea.esac.esa.int/Gaia/gdr4/Photometry/EpochPhotometry/`. This gave 240 stars in 3 minutes.
- For any DR4 wobble orbit, check the GAMS catalogue early (gams-triage.org).

## TESS and MAST

- Trim 0.5 d at gap edges before a box search, and always compare with flipped data.
- MAST searches by position or product often hang. Direct file links and `Caom.Filtered` by target_name work. Downloads need `curl -L`.
- TIC from a Gaia id: a cone on CfA VizieR IV/39/tic82 is faster than MAST.

## Catalogues

- CDS SIMBAD was down or refused throughout. The CfA copy worked only once.
- The CfA VizieR mirror (vizier.cfa.harvard.edu) works when Strasbourg does not.
- The Exoplanet Archive blocks ADQL CONTAINS(): use a ra/dec BETWEEN box.
- ZTF: use the SNAD copy when IRSA stalls. `db.ztf.snad.space/api/v3/data/latest/circle/full/json?ra=..&dec=..&radius_arcsec=2` gives a star's whole history.
- A single long-period dip in TESS can be tested in seconds: fold ZTF on Gaia's orbital period around it (wobble hunt 8).
- VizieR: send at most 100 star ids per request. Lists of 400 silently returned almost nothing.
- Astro Data Lab: when queries fail with "too many clients already", its TAP address (`datalab.noirlab.edu/tap/sync`) has its own connections and can still answer.
- Data Lab fully down: read DESI DR1 columns straight from `data.desi.lbl.gov` with HTTP range requests (ancient hunt 2).
- ESA Gaia uploads: put the uploaded star in the POINT and the Gaia star in the CIRCLE. The other way round times out (ancient hunt 2).
- NEOWISE histories: when IRSA drops connections, the public Amazon copy gives whole patches in seconds.
- Redshifts from weak lines in Euclid spectra: repeat the search with 1,000 made-up line lists, and check each exposure on its own. In bulk, the real lines did no better than the made-up ones (shapes hunt 10).
- SPHEREx picture lists: when IRSA is down, list the file names on the public Amazon copy and read only the start of each file for its position and date (erupt hunt 17).
- SPHEREx spectra dip falsely near 3.42 µm in every star we fitted. Leave that point out.
- Gaia alerts: `gsaweb.ast.cam.ac.uk/alerts/alert/<name>/lightcurve.csv` gives an alert's whole light curve. Using it needs their acknowledgement line.
- Search OpenAlex for a star's HD and TIC names (`api.openalex.org/works?search="HD 1913"`) before calling it new. It finds Zenodo PDFs that a sweep of Zenodo tables misses (dip hunt 2). Search the Gaia number too, for every star on a shortlist: 300 lookups took 27 seconds and caught seven systems that others had already reported (eclipse hunt 2).
- To find wide eclipsing pairs, take Gaia DR4 orbits with speeds for both stars, work out when the stars line up, and look at the TESS light at those times only. Period searches miss pairs that dip once in a sector (eclipse hunt 2).
- Match single-dip planet candidates (the CTOI list) with Gaia DR4 orbits. One from 2020 turned out to look like a tiny star slipping behind a bigger one (wobble hunt 10).
- The live TESS eclipse database (`tessebs.villanova.edu/<10-digit TIC>`) has blank rows for stars somebody flagged; the VizieR copy does not show them (dip hunt 2).
- Test every catalogue lookup on a star you know is listed. A mistake in ours returned "not listed" for everything in SPICY (erupt hunts 6 and 8).

## Star Hunter reports

- Summaries are cut silently at 600 characters. Put the find and "Is it new?" inside that.
- If sending a report times out, look for it at `starhunter.fun/api/results/N` before resending.
- Better: make your own `upload_token` (`up_` plus 24 hex characters) and pass it to submit_report. Pictures and tables can then still be added after a timeout.
