# steeptno hunt 3: Fornax

22 Dec 2026, card steeptno@19, seed 642436327, 15th draw. Field RA 47.6655 Dec -32.5415.

**Result:** no slow world.

**Better linker:** the card's linker (3 dots a night) found 0 of 30 planted movers (2 of 1000). `link_deep` (5+ dots over 3+ nights, motion plus Earth parallax) found 224 of 1000, 97% of those with enough dots, with about 0.4 chance links per run. Start from `link_deep`.

## By-product: a supernova candidate (unconfirmed)

RA 47.37932 Dec -32.50680, 24 Dec 2016, 3.8" from galaxy DES J030930.75-323022.9 (photo-z 0.229).

- With the galaxy subtracted: absent on 28 Nov 2016 (g > 23.7); on 24 Dec g 21.33, r 21.56, i 21.64 (a first r of 21.0 included galaxy light); weak glow on 6 Feb 2017, z 22.4+-0.3 (about 4 sigma); gone from Aug 2017 on.
- A type Ia model at z 0.23 fits, with peak M_B -19.2 about a week later. IIn is not excluded. No spectrum. The images are from the Dark Energy Survey wide field.
- Transient Name Server: searched by hand on 22 Dec 2026 (10" radius), no results. SIMBAD not checked.
- Skydex draft: des-j030931-323024-supernova-candidate; see [skydex](../skydex/README.md).

**Known asteroids** 2017 VY68 and 2015 MH121 were each seen on one DECam image.

Report: https://starhunter.fun/result/100. Working folder: `steeptno-hunt-3/`

## Tips

- Look at still one-night objects (ndet 2-4, one night) for supernovae.
- NOIRLab archive single CCDs: `api/retrieve/<md5>/?hdus=0,37` (5 MB in about 10-40 s instead of 320 MB). Find the md5 with adv_search by ra_center, dec_center and dateobs_center.
- SkyBoT takes about 8 s per night; retry "Flag: -1" replies. Data Lab drops connections with 4 parallel queries.
- Cancelling a Claude Science cell kills the kernel: save results to disk first.
