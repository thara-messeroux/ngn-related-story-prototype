# NUEAC-429 — Related story block, the two arms

A rapid prototype of an Adobe Target A/B test on Northeastern Global News.

**[Open the prototype](https://thara-messeroux.github.io/ngn-related-story-prototype/)**

The related-story block with the best reach on an NGN article is a single line
of grey text in the body of the story. Experience B gives that line a
photograph, badged **RELATED**, floated right with the body text wrapping
around it, and changes nothing else — not the slot, not the depth, not which
story it points at.

| | Arm A, today | Arm B, the card |
| --- | --- | --- |
| Desktop, 1440 | 700 × 53 at 4.4% | 400 × 329 at 4.4% |
| iPad, 768 | 700 × 53 at 13.6% | 400 × 329 at 13.5% |
| Galaxy S, 360 | 328 × 72 at 10.4% | 328 × 322 at 10.2% |

Measured on *How to speak whale*, the story this block's own Related link
points at.

## What these pages are

Short excerpts from two published Northeastern Global News stories, linked back
to the full articles, shown only to place the block in a real column. Arm B is
rendered locally: the live site does not serve it. The pages carry `noindex`.
Nothing here is a live Northeastern page.

Screenshots taken with Playwright at 360, 768 and 1440.
