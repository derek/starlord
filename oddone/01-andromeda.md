# oddone hunt 1: Andromeda

20 Dec 2026, card oddone@14, seed 20261220051. Patch RA 4.406 Dec +44.58, 698 Gaia stars.

**Pick:** Gaia DR3 385745031629630976 / TIC 440109389, a halo K subdwarf at 327 pc, moving 368 km/s relative to the Sun, RUWE 3.3. TESS QLP S17, 57 and 84 show no dips (6.9 against 8.8 flipped).

**Gaia DR4:** a resolved partner, Gaia DR4 385745035924832384 (G 17.4, 0.89" away, about 261 AU, curved relative motion). Parallax 3.39 (295 pc), [M/H] -0.69, RUWE now 1.41.

Star Hunter report 31. Working folder: `oddone-hunt/`

## Tips

- ESA Gaia TAP works. astroquery `get_product_list` hangs; use the Caom query dataURL and `api/v0.1/Download/file`.
- Most faint stars have only HLSP full-frame data (QLP, TESS-SPOC).
- CDS SIMBAD said "page unavailable"; CfA SIMBAD was empty.
- Gaia DR4 (released 2 Dec 2026) is on ESA TAP as schema `gaiadr4`. Match DR3 ids through `gaiadr4.dr3_neighbourhood`; see also nss_resolved_pair, nss_masses, ap_chem. A 22-table IN() sweep took 3.5 minutes.
