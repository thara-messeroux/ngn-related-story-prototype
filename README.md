# Related story block, three directions

Every Northeastern Global News article has a related story in the middle. Right now, it's a line of grey text. What if we showed it as a photo card instead?

The card can be drawn three ways, and the team picks one before the test runs. They differ in one thing: where the headline sits.

**[Open the prototype](https://thara-messeroux.github.io/ngn-related-story-prototype/)** · **[Browse all 24 screenshots](img/)**

| Direction | Headline sits | Size | Open on the whale story |
| --- | --- | --- | --- |
| A | on the photo | 400 x 267 | [direction-a](https://thara-messeroux.github.io/ngn-related-story-prototype/direction-a.html) |
| B | below the photo | 400 x 351 | [direction-b](https://thara-messeroux.github.io/ngn-related-story-prototype/direction-b.html) |
| C | beside the photo | 400 x 132 | [direction-c](https://thara-messeroux.github.io/ngn-related-story-prototype/direction-c.html) |

Today's text line, for comparison: [whale-a](https://thara-messeroux.github.io/ngn-related-story-prototype/whale-a.html) and [lobster-a](https://thara-messeroux.github.io/ngn-related-story-prototype/lobster-a.html). The card as first built: [whale-b](https://thara-messeroux.github.io/ngn-related-story-prototype/whale-b.html) and [lobster-b](https://thara-messeroux.github.io/ngn-related-story-prototype/lobster-b.html).

## What came out of review

A headline on a photograph isn't safe on every photograph. Three things were raised. Two are answered with measurements, one isn't.

| Raised | Where it stands |
| --- | --- |
| A long headline overruns the photo | Answered. It overhung by 31px on the whale and 65px on the lobster. Pinned to the foot of the card now, so every line lands on the photo. |
| White text won't read on a bright photo | Answered. 1.63:1 with the scrim alone, 5.92:1 with the card's backdrop, against a 4.5:1 minimum. Measured against the brightest pixel under the text, as [W3C F83](https://www.w3.org/WAI/WCAG22/Techniques/failures/F83) requires. |
| A photo with a face under the text | Open. No scrim fixes a focal point. B and C remove the question. |

![Before and after on the whale article: a line of grey text, then a photograph card badged RELATED at the same depth](img/09-whale-composite-desktop.png)

## What changed

Just the look. The story and its placement stay the same. We're using a card that's already styled in the block's stylesheet. No new component. One new CSS rule.

| Width | Today | The card |
| --- | --- | --- |
| Desktop, 1440 | 700 × 53, at 4.3% down the page | 400 × 267, at 4.3% |
| iPad, 768 | 700 × 53, at 13.5% | 400 × 267, at 13.4% |
| Galaxy S, 360 | 328 × 72, at 11.7% | 328 × 266, at 11.6% |

## In the article

Text wraps around the card on the right, the way it would around any floated image in a story. On phones the card takes the full column.

![The whale story before and after in context: the line of text, then the card floated right with paragraphs wrapping beside it](img/15-whale-in-context.png)

<table>
<tr>
<td width="50%"><img src="img/09-whale-composite-ipad.png" alt="The same before and after at tablet width"></td>
<td width="50%"><img src="img/09-whale-composite-galaxy-s.png" alt="The same before and after at phone width, where the card fills the column"></td>
</tr>
<tr>
<td>iPad, 768</td>
<td>Galaxy S, 360</td>
</tr>
</table>

## The screenshots

[All 24 are in `img/`](img/), taken with Playwright at 360, 768 and 1440. Each filename tells you the number, the story and the width.

| Number | What it shows |
| --- | --- |
| `05`, `10` | Before, close up |
| `07`, `12` | After, close up |
| `06`, `08`, `11`, `13` | The whole page |
| `09`, `14` | Before over after, measured |
| `15` | Before over after, in the article column |

Stories are `whale` and `lobster`. Widths are `desktop`, `ipad` and `galaxy-s`.

## What these pages are

These pages use short excerpts from two published Northeastern Global News stories, linked back to the originals, so you can see the block sitting in a real article column rather than on a blank page. The card is rendered locally. The live site doesn't serve it. Every page is marked `noindex`.
