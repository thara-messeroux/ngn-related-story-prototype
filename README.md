# Related story block, two ways

Northeastern Global News puts a related story in the middle of every article.
Today it is one line of grey text. Here is the same story as a photograph.

**[Open the prototype](https://thara-messeroux.github.io/ngn-related-story-prototype/)**
· **[Browse all 24 screenshots](img/)**

| Story | Today | The card |
| --- | --- | --- |
| How to speak whale | [whale-a](https://thara-messeroux.github.io/ngn-related-story-prototype/whale-a.html) | [whale-b](https://thara-messeroux.github.io/ngn-related-story-prototype/whale-b.html) |
| The blue lobster | [lobster-a](https://thara-messeroux.github.io/ngn-related-story-prototype/lobster-a.html) | [lobster-b](https://thara-messeroux.github.io/ngn-related-story-prototype/lobster-b.html) |

![Before and after on the whale article: a line of grey text, then a photograph card badged RELATED at the same depth](img/09-whale-composite-desktop.png)

## What changed

Only the look. Same slot, same point in the page, same story. The block's own
stylesheet already ships this card, so there is no new component and one new
CSS rule.

| Width | Today | The card |
| --- | --- | --- |
| Desktop, 1440 | 700 × 53, at 4.4% down the page | 400 × 329, at 4.4% |
| iPad, 768 | 700 × 53, at 13.6% | 400 × 329, at 13.5% |
| Galaxy S, 360 | 328 × 72, at 10.4% | 328 × 322, at 10.2% |

## In the article

The card floats right and the text wraps around it. On a phone it fills the
column.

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

[All 24 are in `img/`](img/), taken with Playwright at 360, 768 and 1440.
Filenames are a number, a story and a width.

| Number | What it shows |
| --- | --- |
| `05`, `10` | Before, close up |
| `07`, `12` | After, close up |
| `06`, `08`, `11`, `13` | The whole page |
| `09`, `14` | Before over after, measured |
| `15` | Before over after, in the article column |

Stories are `whale` and `lobster`. Widths are `desktop`, `ipad` and `galaxy-s`.

## What these pages are

Short excerpts from two published Northeastern Global News stories, linked back
to the originals, with just enough around them to put the block in a real
column. The card version is rendered locally. The live site does not serve it.
Every page is marked `noindex`.
