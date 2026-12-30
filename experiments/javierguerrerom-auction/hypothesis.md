# Hypothesis (written before running the change)

Scenario: auction
NANDA Town commit: <your hash>

Setting changed: bidder-late bid_delay: 6.0 -> 1.6
Held fixed: seed 42; auctioneer close_after 3.0; all other bidders'
valuations, delays and balances unchanged.

Prediction:
- bidder-late's 950 bid is sent at about t=2.2 and arrives before the
  auction closes at t=3.5, so it is accepted.
- bidder-late wins at 950 instead of bidder-y at 900, pays once, and
  receives the item.
- Expected checks: announced = pass, bidding = pass, award = pass,
  settlement = pass, delivery = pass.
- I expect the check that covers the late bid to pass, because there
  is no late bid to reject in the first place.

Reasoning:
- The auction opens at t=0.5, and close_after counts from the opening,
  so it closes at t=3.5.
- bid_delay counts from when a bidder receives the opening message
  (about t=0.6), so bidder-late now bids at about t=2.2.
- The highest on-time bid wins, and bidder-late has the highest
  valuation (950 vs 900 and 700).

## Further check (written before running)
Setting changed (from original auction): bidder-x bid_delay: 1.0 -> 4.0
Explanation being tested: the bidding check counts exactly 2 on-time bids
plus a rejection, rather than testing the auction rule.
Prediction: Bidder-y wins at 900 cents because bidder-x and bidder-late's bids both come late and are therefore both rejected. All checks pass except for 'bidder' which fails because it is expecting only one bid to be rejected, not two. 