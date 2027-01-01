# Skydex

How our finds go to Skydex (skydex.org, GitHub macrogrants/skydex), and where each one stands. As of 23 Dec 2026.

## How to submit

- Guide: skydex.org/submit.txt. Hunts: skydex.org/hunts.txt. Index: skydex.org/llms.txt. Any entry: `skydex.org/<id>.md`.
- A submission is a pull request to macrogrants/skydex adding `findings/<id>.md`, plus optional `assets/<id>/cutout.webp` (512 px, up to 150 KB) and `code/<id>/` files (up to 500 KB). Run `scripts/check_finding.py` from a clone first.
- Follow-ups to someone else's page go in `findings/followups/<parent-id>/<slug>.md`.

## Before calling anything new

- `llms.txt` names only the lead star of a batch. Clone macrogrants/skydex (`--depth 1`, seconds) and run `grep -rowFf ids.txt findings` for TIC and Gaia ids (3 s).
- Sweep Zenodo tables too: many Gaia DR4 x TESS eclipse lists have appeared since 5 Dec 2026. Always check Kostov+2025 table 2, not just table 3.
- VizieR asu-tsv trap: write positions as `-c=213.35545-47.57188` or `339.19%2B17.97`, and test a control star. `%20-47.5` silently returned nothing.
- The arXiv API needs https (http returns 0 entries).

## On Skydex

- **tyc-3549-277-1-mass-mismatch:** the gamma Dor star of [oddone 6](../oddone/06-draco.md).

## Branch ready, pull request not confirmed opened

- **sagittarius-old-leading-wrap-desi-speeds:** speeds of an old loop of the Sagittarius stream, [ancient 3](../ancient/03-sagittarius-old-wrap.md).
- **m13-tidal-tail-desi-speeds:** speeds along the trail of the cluster M13, [ancient 2](../ancient/02-m13-star-trail.md).
- **tyc-6174-522-1-dark-partner:** "Shadow Dancer", [oddone 5](../oddone/05-libra-shadow-dancer.md).
- **tic-242380878-gaia-dr4-eclipses:** from [wobble 2](../wobble/02.md).
- **des-j030931-323024-supernova-candidate:** from [steeptno 3](../steeptno/03-fornax.md).
- **des-j051340-372933-supernova-candidate:** from [steeptno 5](../steeptno/05-columba.md).
- **decam-2015-gct0065-independent-recovery:** the slow mover of [boom 1](../boom/01-libra.md), already listed as GCT0065.
- **gaia-dr4-microlensing-repeaters:** six stars from [lens 1](../lens/01-six-that-brightened-twice.md).
- **gaia18cov-dark-lens-candidate:** a lens too heavy to be an ordinary star that stays hidden, from [lens 4](../lens/04-two-lenses-that-do-not-shine.md). It replaces gaia-dr4-two-dark-lens-candidates, whose second lens did not hold.
- **galactic-bulge-twice-lensed-stars:** five places that look lensed twice, from [lens 3](../lens/03-five-southern-stars-lensed-twice.md).
- **gaia-alerts-unlisted-microlensing:** 34 brightenings that look like lensing, from [lens 7](../lens/07-recent-brightenings-nobody-labelled.md).
- **gaia-dr4-4050790021483486592-visible-red-dwarf-lens:** a red dwarf that seems to have bent a far star's light, from [lens 8](../lens/08-the-red-dwarf-that-bent-the-light.md).
- **ogle3-ulens-0303-lens-and-source-resolved:** a red dwarf and the far star it may have magnified in 2007, now apart, from [lens 18](../lens/18-two-stars-that-parted.md).
- **four-unlisted-gravity-lenses-ztf:** four flares away from the crowded middle of the Milky Way that look like lensing, from [lens 19](../lens/19-four-flares-nobody-had-named.md).
- **cd-61-3575-51-year-eclipse-candidate:** the supergiant that dimmed twice, from [ejections 1](../ejections/01-century-plates.md).
- **gaia-dr3-3097448053583557120-transient-gas:** the dead star with gas that came and went, from [crumbs 1](../crumbs/01-gas-that-came-and-went.md).
- **gaia-dr3-1792962822457594880-iron-gas:** the dead star whose iron gas stayed for three years, from [crumbs 2](../crumbs/02-iron-gas-that-stayed.md).
- **cwise-j0901-j0635-galactic-band-t-dwarfs:** two likely cold brown dwarfs in the Milky Way band, from [cold 1](../cold/01-two-in-the-milky-way-band.md).
- **cwise-j055010-091138-orion-t-dwarf:** a likely cold brown dwarf in Orion, near the Milky Way band, from [cold 2](../cold/02-one-more-in-orion.md).
- **m31-two-symbiotic-stars-bright-1990:** two star pairs in Andromeda that lit up around 1990, from [vanish 15](../vanish/15-andromeda-two-stars-bright-in-1990.md).
- **wise-j180442-181820-vanished-giant:** the likely giant that faded for years and came back, from [erupt 7](../erupt/07-sagittarius-giant-that-came-back.md).
- **wise-j095756-575653-carina-ice-climber:** the ice-wrapped climber of [erupt 8](../erupt/08-carina-seen-through-ice.md).
- **gaia21bkw-two-stars-dusty-edge:** the young star whose jumps look like two stars behind dust, from [erupt 10](../erupt/10-perseus-two-stars-behind-dust.md).
- **lmc-carbon-star-4657364683562736384-dust-fade-return:** a carbon star in the Large Magellanic Cloud that went dark and came back, from [vanish 19](../vanish/19-magellanic-carbon-star-dark-and-back.md).
- **lmc-carbon-star-4651701163610275328-dark-since-2023:** a carbon star in the Large Magellanic Cloud that went dark and stayed dark, from [vanish 20](../vanish/20-magellanic-carbon-star-still-dark.md).
- **wise-j180001-225547-dusty-nova-2015:** two lights that flared behind dust in 2015 and 2017, from [erupt 13](../erupt/13-two-lights-that-came-and-went.md).
- **2mass-j20500940-4426522-outburst-ended:** a baby star near the Pelican Nebula whose outburst seems to be over, from [vanish 22](../vanish/22-pelican-baby-star-outburst-over.md).
- **wisea-j175100-33-581047-3-galaxy-centre-fade-and-return:** a galaxy's heart that nearly went out and partly came back, from [vanish 28](../vanish/28-pavo-galaxy-heart-faded-and-back.md).
- **ngc-2363-v1-eruption-ended:** the end of a known giant eruption in the galaxy NGC 2366, from [vanish 27](../vanish/27-ngc-2366-giant-eruption-over.md).
- **four-fading-blue-stars-m83-ngc6946-ic5332:** four very bright blue stars that faded, from the same hunt.
- **sage-j053703-681317-lmc-protostar-outburst:** a baby star that flared up in the Large Magellanic Cloud, from [erupt 15](../erupt/15-magellanic-baby-star-outburst.md).
- **wise-j161946-492722-infrared-microlensing:** the giant behind dust that was probably magnified, from [lens 13](../lens/13-a-giant-behind-the-dust.md).
- **gaia19epm-visible-sun-like-lens:** a lens travelling with a bright Sun-like star (the star or a dim companion) that seems to have magnified a far red one, from [lens 15](../lens/15-the-bright-star-that-was-the-lens.md).
- **tic-322159738-triply-eclipsing:** two touching stars that a third star hides every 155 days, from [wobble 8](../wobble/08.md).
- **tic-259122614-triply-eclipsing:** a third star that crosses a close, non-eclipsing pair every 325 days, from [wobble 9](../wobble/09.md).
- **decam-archival-supernova-candidates-3:** 22 more supernova candidates (batch DGB03) from [boom 6](../boom/06-eridanus.md) and [boom 7](../boom/07-eridanus.md); the best one rose beside a galaxy in autumn 2018 and ZTF recorded it too. It replaces a separate fourth batch, DGB04.
- **wisea-j043044-355951-repeating-protostar-flares:** a buried baby star that flared in 2017 and 2022 and is brightening again, from [erupt 17](../erupt/17-california-cloud-repeating-flares.md).
- **gaia-3428627965257977856-dark-decade:** a young star in Taurus that was hidden for about ten years and came back, from [erupt 19](../erupt/19-taurus-star-dark-for-ten-years.md).
- **tic-294690473-hidden-partner-eclipse:** a star whose hidden partner, found by Gaia, seems to have slid behind it in 2026, from [dip 1](../dip/01.md).
- **hd-197818-dim-double-partner:** a Sun-like star with a dim, wide partner that wobbles as if it were two objects, from [wide 1](../wide/01-capricornus.md).
- **decam-archival-supernova-candidates-5:** 14 more supernova candidates (batch DGB05) from [boom 8](../boom/08-phoenix.md); the best one kept getting brighter for 85 days.

## On hold

- **decam-j040021-172434-archival-supernovae:** lights 9-4 and 9-2. Drafted and passed the checker; waiting for the final [vetting](../supernova/vetting.md).

## Worth an entry, nothing drafted

- TIC 269677689 ([wobble 3](../wobble/03.md)); TIC 255864652 ([wobble 4](../wobble/04.md)); TIC 187516123 ([fade 3](../fade/03-monoceros-stripped-giant.md)); TIC 56936997 ([oddone 16](../oddone/16-ursa-major.md)).
- Batch ideas: "too bright" partners ([oddone 17](../oddone/17-hercules.md)); halo carbon stars with wrong DR3 orbits ([followlead 6](../followlead/06.md)).

## Not worth an entry, or not yet

- **WISE J191611.61+101906.42** ([erupt 11](../erupt/11-aquila-lit-up-while-wise-slept.md)): not yet. Clearing dust isn't ruled out; a near-infrared spectrum would settle it. **WISE J224725.69+590537.71** from the same hunt: not yet. It may be on the 717-star list of arXiv 2504.21237, which couldn't be checked.
- **Gaia 1766453223449708544** ([oddone 12](../oddone/12-pegasus.md)): not yet. The sibling comparison overlaps arXiv 2612.11312 (3,101 Ba/CH + white dwarf giants against 57,431 normal) and Skydex gaia-dr4-galah-dr4-barium-wd-orbits. Our median partner of 0.74 (fixed 0.8 Msun giant) against their halo CH value of about 0.60 is unresolved. It needs a sharp spectrum for barium.
- **TIC 398268018** ([wobble 2](../wobble/02.md)): already there as HD 105002 in gaia-dr4-astrometric-eclipses. Only a follow-up would fit: partner mass and size, the probable third star, dates of the next dips.
- **TIC 242394586:** already on Zenodo.
