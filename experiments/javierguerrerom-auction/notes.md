# Auction Experiment Notes

## Auction-Changed Prediction:

If I change bidder late’s bid to a delay of 1.6 seconds, I expect it to win the bid because it has a higher bid price and if the bid came in at t=2.2 it would be valid. I also expect the auctioneer’s “late bid rejected” check to pass because there would be no late bid to reject in the first place.

## Auction-Further-Check Prediction:

If I change bidder-x’s bid to a delay of 4.0 seconds, I expect it to be rejected because it came in too late, same as bidder-late’s bid. I expect the ‘bidding’ check to fail because it expects two bids to be accepted and one to come in late instead of two coming in late.

## Scenario Comparison

| Check | Baseline | Changed (bidder-late 6.0 -> 1.6) | Further check (bidder-x 1.0 -> 4.0) | Matched my prediction? |
|---|---|---|---|---|
| announced | Passed | Passed | Passed | Yes |
| bidding | Passed | Failed | Failed | Changed: No<br>Further Check: Yes |
| award | Passed | Passed | Passed | Yes |
| settlement | Passed | Passed | Passed | Yes |
| delivery | Passed | Passed | Passed | Yes |
| ledger_conserved | Passed | Passed | Passed | Yes |
| Privacy | Not tested | Not tested | Not tested | Yes |
| Overall verdict | All checks PASSED | FAILED; The auction worked correctly: bidder-late's 950-cent bid arrived on time and won (award passed). But the bidding check expects exactly two on-time bids plus a rejected late bid, so a valid three-bid auction is marked FAILED. | FAILED. The auction worked correctly: both late bids were rejected and bidder-y's 900-cent bid won. But the bidding check requires exactly two on-time bids, and there was only one. | Changed: No; I predicted all checks would pass.<br><br>Further Check: Yes |

| Results | Baseline | Changed (bidder-late 6.0 -> 1.6) | Further check (bidder-x 1.0 -> 4.0) | Matched my prediction? |
|---|---|---|---|---|
| Winner | Bidder-y (line 31) | Bidder-late (line 34) | Bidder-y (line 28) | Yes |
| Winning Price | 900 cents (line 31) | 950 cents (line 34) | 900 cents (line 28) | Yes |
| Number of bids accepted/rejected | 2 accepted / 1 rejected (line 27, 30, 52) | 3 accepted / 0 rejected (line 27, 30, 33) | 1 accepted / 2 rejected (line 27, 49, 52) | Yes |

Line citations correspond to the events.jsonl files of the Auction-Baseline (sim-97645411ded4), Auction-Changed (sim-63c056f176a4) and Auction-Further-Check (sim-252bcda7f135) scenarios

Bidding check: src/nandatown/sim/validators.py, line 1075 (len(bids) == 2 and bool(rejected)): passes only with exactly 2 accepted bids and at least one rejected bid.

## Limitations

One seed (42), scripted rule-following agents rather than AI models, and a single auction; results may not generalize.
