# Proposal: a Star Hunter supernova hunt

23 Dec 2026 (UTC). The steeptno hunts kept finding supernova candidates by accident, so this proposes turning steeptno into a supernova hunt. The full write-up is `supernova-hunt/supernova_hunt_brain_dump.md` in the project files.

It holds a short tested script: still dots in NSC DR2, deltamjd < 120, 2+ deeper misses, cuts and a score. How well it re-finds earlier lights:

| Patch | Lights | Rank |
|---|---|---|
| Columba (hunt 5) | both | 1 and 2 of 994 |
| Eridanus (hunt 7) | 4 and 5 | 2 and 11 of 552 |
| Phoenix (hunt 8) | G and H | 1 and 3 of 1,402 |
| Indus (hunt 8) | I and J | 2 and 7 of 14,881 |

- Look at the top 15, and don't require a galaxy.
- Reject cosmic rays on the sharpest fwhm (< 0.6"), not the median.
- Key ask to the Star Hunter team: a daily copy of the Transient Name Server public list (tns_public_objects.csv.zip) behind check_known.
