# hfxchristmasmarket.ca audit backlog

Running backlog from the nightly website agent. Rejected items are never re-raised.

## Open

### P1
- **Evening session times don't match Bloom (found 2026-11-27).** Site says Fri and Sat evening is 5:00 pm to 8:00 pm (hero line, ticket cards, FAQ and FAQ schema). Bloom event 4628 lists the third Fri and Sat session at **4:00 PM**. One of them is wrong a week before opening. If 5 pm is right, fix the two Bloom sessions. If 4 pm is right, the site needs "4:00 pm to 7:00 pm" in the hero timed-entry line, both ticket cards and both FAQ copies (visible + JSON-LD), and the 1pm session would end at 4 with no gap.
- **Door sales message conflicts.** Bloom description says "Tickets will be available at the door for purchase as well!" while the site says "No gate sales guaranteed". Pick one wording for both.

### P2
- No CLAUDE.md in this repo (the other three sites have one). Worth adding design tokens and do-not-flag notes.
- privacy.html has no og:image.

## Done
- 2026-11-27: Fixed 14px horizontal scroll at 390px. The pulsing booth-price legend items on the floor plan couldn't wrap; added `flex-wrap: wrap; max-width: 100%` to `.legend-item-pulse`.
