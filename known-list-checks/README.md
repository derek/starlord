# Checking a light against known supernova lists

23 Dec 2026 (UTC). The Transient Name Server (TNS) returns 403 to our cloud machine, so this is how to check a light another way. **Use every list below, never the TNS copy alone**: it does not hold AT 2018pl (OGLE18pl), which Rochester and the Open Supernova Catalog do.

## Sources

1. **Fink's copy of TNS (best single source).** POST `{"resolver":"tns","name":"AT 2016","nmax":200000}` to `https://api.ztf.fink-portal.org/api/v1/resolver`. The name is a prefix, so going year by year gives the whole list with positions (AT, SN, TDE). Current to 20 Dec 2026. Almost nothing before 2016.
2. **Rochester/Purdue list:** https://www.physics.purdue.edu/brightsupernovae/snimages/sndateall.html. Covers 2013-2015 and DES names; only 2 of 117 southern DES names of 2016-17 are in the TNS copy.
3. **Open Supernova Catalog:** sne.space catalog.min.json.
4. **Gaia Alerts:** alerts.csv.

Not usable: SIMBAD and CDS VizieR (down), ATLAS and Blast (need a login), WISeREP (403), the Open Supernova Catalog's old API (shut down).

## Tool

`supernova-hunt/known-transient-check/known_transient_check.py` in the project files (needs numpy, pandas, requests). Run `script lights.csv results.csv` with columns light,ra,dec. The first run takes about 100 s, later ones about 10 s.

Tests: 478 of 478 southern Gaia-classified supernovas of 2016-2019 were found in the TNS copy, and three known events were found.

## Result for the first 14 lights

None of the 14 lights from steeptno hunts 3, 5, 7 and 8 is on any of the four lists. Nothing lies within 60"; the nearest entry is 122" away (AT 2021ebn, by hunt 7 light 3). The check is weaker for lights of 2013 to early 2015 (hunt 7 light 4, hunt 8 H and J). Two of the 14 were also searched by hand on the live TNS, with no results.

Later hunts ran the same checks; see each hunt's own note.
