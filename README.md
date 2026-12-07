# Related story block, two ways

Northeastern Global News puts a related story in the middle of every article.
Today it is one line of grey text. Here is the same story as a photograph.

![Before and after on the whale article: a line of grey text, then a photograph card badged RELATED at the same depth](img/09-whale-composite-desktop.png)

**[Open the prototype](https://thara-messeroux.github.io/ngn-related-story-prototype/)**

## What changed

Only the look. The card sits in the same slot, at the same point in the page,
and points at the same story. Nothing about the recommendation moves.

It is also not a new design. The block's own stylesheet already ships this card
for left and right aligned blocks. No new component, one new CSS rule.

| Width | Today | The card |
| --- | --- | --- |
| Desktop, 1440 | 700 × 53, at 4.4% down the page | 400 × 329, at 4.4% |
| iPad, 768 | 700 × 53, at 13.6% | 400 × 329, at 13.5% |
| Galaxy S, 360 | 328 × 72, at 10.4% | 328 × 322, at 10.2% |

Measured on *How to speak whale*, which is the story this block's own Related
link already points at.

## In the column

The card floats right, so the article text wraps around it instead of being
pushed down the page. On a phone it drops the float and fills the column.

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

## What these pages are

Short excerpts from two published Northeastern Global News stories, linked back
to the originals, with just enough around them to put the block in a real
column. The card version is rendered locally. The live site does not serve it.
Every page is marked `noindex`.

Screenshots taken with Playwright at 360, 768 and 1440.
