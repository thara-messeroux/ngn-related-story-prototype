# Related story block, two ways

Northeastern Global News puts a related story in the middle of every article. Right now it's a line of grey text. This prototype shows what it would look like as a card with a photograph.

**[Open the prototype](https://thara-messeroux.github.io/ngn-related-story-prototype/)** · **[Browse all 24 screenshots](img/)**

| Story | Today | The card |
| --- | --- | --- |
| How to speak whale | [whale-a](https://thara-messeroux.github.io/ngn-related-story-prototype/whale-a.html) | [whale-b](https://thara-messeroux.github.io/ngn-related-story-prototype/whale-b.html) |
| The blue lobster | [lobster-a](https://thara-messeroux.github.io/ngn-related-story-prototype/lobster-a.html) | [lobster-b](https://thara-messeroux.github.io/ngn-related-story-prototype/lobster-b.html) |

![Before and after on the whale article: a line of grey text, then a photograph card badged RELATED at the same depth](img/09-whale-composite-desktop.png)

## What changed

It's just a visual change.

The block stays where it is in the article and still links to the same story. We already have this card in the block's stylesheet, so there's no need for a new component. The change takes one new CSS rule.

| Width | Today | The card |
| --- | --- | --- |
| Desktop, 1440 | 700 × 53, at 4.4% down the page | 400 × 329, at 4.4% |
| iPad, 768 | 700 × 53, at 13.6% | 400 × 329, at 13.5% |
| Galaxy S, 360 | 328 × 72, at 10.4% | 328 × 322, at 10.2% |

## In the article

The card floats to the right with the article text wrapping around it. On a phone it fills the column.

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

[All 24 are in `img/`](img/). They were taken with Playwright at 360, 768 and 1440.

If you're looking for a particular one, the filename gives you the number, the story (`whale` or `lobster`) and the width (`desktop`, `ipad` or `galaxy-s`). Here's what the numbers mean:

| Number | What it shows |
| --- | --- |
| `05`, `10` | Before, close up |
| `07`, `12` | After, close up |
| `06`, `08`, `11`, `13` | The whole page |
| `09`, `14` | Before over after, measured |
| `15` | Before over after, in the article column |

## What these pages are

Short excerpts from two published Northeastern Global News stories, linked back to the originals, with just enough around them to put the block in a real column. The card version is rendered locally. The live site does not serve it. Every page is marked `noindex`.
