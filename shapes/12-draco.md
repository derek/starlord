# shapes hunt 12: a galaxy with wings on both sides, in Draco

1 Jan 2027, card strangeshapes@6, seed 478596265. Euclid DR1 tile 102151311 (RA 277.25, Dec +55.0), first draw. [Report 255](https://starhunter.fun/result/255), with all pictures and tables. The pictures are not in this repo.

**Result:** one bright heart with broad fans of stars on opposite sides, about 83 kpc (270,000 light-years) from end to end. It is probably what is left after two galaxies merged. DESI gives a redshift of 0.3439, so its light left about 3.9 billion years ago. Its spectrum hints at a burst of star birth that has stopped, but the evidence is thin. All of this is unconfirmed.

## The search

- Practice passed: the known ring came first in the hollow list.
- 1,752 galaxies larger than 700 pixels. 40 pictures looked at before reading the scores. The artifact cut was skipped because its column is blank.

| List | Looked odd |
|---|---|
| Most disturbed | 19 of 20 |
| Hollow | 3 of 8 |
| Most lopsided | 3 of 4 |
| Ordinary, for comparison | 1 of 8 |

## The three finalists

| | Euclid object_id | RA, Dec | Redshift | Best guess | Main rival |
|---|---|---|---|---|---|
| 1. Wings on both sides | 2775191128550828093 | 277.51911 +55.08281 | 0.34394 ± 0.00010 (DESI DR1) | the remains of a merger | a galaxy pulled by a neighbour we have not picked out |
| 2. Bright bar with a long curved tail | 2769350207548119210 | 276.93502 +54.81192 | 0.31, from colours | pulled by the galaxy 4.0" east | a chance line-up: the neighbour's colours say 0.49 |
| 3. Straight tail under a round galaxy | 2770221343548930825 | 277.02213 +54.89308 | 0.34, from colours | pulled by the round galaxy (0.31698, DESI) | a chance line-up |

## A closer look at the first one

- **Fans:** seven spots on the fans stand 7 to 61 times above the sky noise in all four Euclid filters. Empty sky beside them shows nothing. The brighter parts also show in the Legacy Surveys red picture.
- **Redshift:** refitting the DESI spectrum with star models gives 0.344 again, far better than the next choice.
- **Hot stars:** adding hot stars to the fit improves it by 23.7 in chi-squared. H delta absorption is 8.7 ± 3.3 Å and there is little H alpha light. That mix is typical of a starburst that ended within about a billion years.
- **Control:** of 135 calm DESI galaxies at a like redshift, 2 score as high. Both have a smaller 4000 Å break (1.3 and 1.4) than this one (1.72 ± 0.17), which counts a little against the idea.
- **Weak points:** the spectrum is one 651 second exposure with a signal to noise of 3.3. The red arm alone shows no gain, and DESI's own fit calls the stars old.
- **The dot:** a sharp point of light (about magnitude 22.3) sits 0.8" from the heart. It is as sharp as the nearby stars. The chance of an unrelated point source this bright so close is about 0.3%, so it may be a second heart, but a star of our own Galaxy is not ruled out.

**Skydex-worthy? Not yet.** The shape is real and seems unlisted, but mergers are common, the redshift was already public, and the hint of a stopped starburst rests on one short exposure. A longer spectrum of the heart, the dot and one fan would settle it.

## Is it known?

- Listed as WISEA J183004.60+550458.0, a plain source in NED.
- Of 211 VizieR tables, all but 2 answered. 20 general surveys list it, and none notes the shape.
- Not in SIMBAD (South African mirror), the ECLIPSE lens list, the JHMW list, or on Skydex. A web search by name found nothing.

## Also in this patch

- 2771756998552306568: one arm bent into a big hook.
- 2771881169552206622: a chain of hearts with a hook on top.

## Tips

- Check DESI DR1 first when the patch is in the north. Two of the galaxies here already had public redshifts.
- If SPARCL drops the connection, read single rows of the DESI coadd files by byte range from the public Amazon bucket.
- To judge a noisy "stopped starburst" spectrum, fit a few hundred DESI galaxies at the same redshift in the same way, and divide each gain by the signal to noise squared.
