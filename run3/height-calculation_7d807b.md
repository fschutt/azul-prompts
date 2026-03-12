# Spec Paragraph Review: Height Calculation — group 15/30

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Height Calculation** (id: `height-calculation`): Computing heights for different box types

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)
- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `height-calculation:7d807b`)

**Source**: 5.2.1. Intrinsic Contributions of Percentage-Sized Boxes (from `css-sizing-3.html`)
**Section ID**: `cyclic-percentage-contribution`
**Matched keywords**: height, content height

> < article style = "height:100px; min-height: min-content;" < aside style = "height: 50%;" < div style = "height: 150px;" </ div </ aside < section style = "height: 30px;" </ section </ article The initial height of the <article is 100px, as specified, which would make the <aside 50px tall when it resolved its percentage. However, we must calculate the min-height, by substituting it in for height . This causes the percentage on the <aside to behave as auto , so the <aside ends up 150px tall. The total height of the contents is thus 180px. This is larger than the specified 100px height, so the <article gets adjusted to 180px tall. Then, since the percentage could originally resolve against the (100px) height, it now resolves against the 180px height, so the <aside ends up being 90px tall. < article style = "height:auto; min-height: min-content;" < aside style = "height: 50%;" < div class = block style = "height: 150px;" </ div </ aside < section style = "height: 30px;" </ section </ article In this case, the percentage on the <aside won’t normally resolve, because the containing block’s height is auto (and thus depends on the size of its contents). Instead it behaves as auto , resulting in a height of 150px for the <aside , and an initial height of 180px for the <article The min-height doesn’t change this; height: min-content; acts similarly to height: auto; and results in the same sizes. < article style = "height:100px; min-height: min-content;" < aside style = "height: 200%;" < div style = "height: 150px;" </ div </ aside < section style = "height: 30px;" </ section </ article This is a variation on the first code block, and follows a similar path; the <aside initially wants to compute to 200px tall (200% of the 100px containing block height). When we calculate the effects of min-height , the percentage behaves as auto , causing it to become 150px tall, and the total min-content height of the containing block to be 180px tall. Since this is larger than 100px, the <article gets clamped to 180px, the percentage resolves against this new height, and the <aside ends up being 360px tall, overflowing the <article 5.2.2. Compressible Replaced Elements

**Full spec**: https://www.w3.org/TR/CSS22/visudet.html#Computing_heights_and_margins

## Instructions

1. Read the source files above
2. For EACH spec paragraph, find the code that implements (or should implement) what it describes
3. Check:
   - Is the requirement from each paragraph implemented at all?
   - If yes, does the implementation match the spec exactly?
   - Are edge cases from the paragraphs handled?
   - Are there TODO/FIXME/HACK comments near the relevant code?

## Response Format

For EACH paragraph, respond with:

**PARAGRAPH N** (tag: `<tag>`):

**IMPLEMENTED**: yes | partially | no

**LOCATION**: file:line where this is (or should be) implemented

**VERDICT**: `PASS` | `MINOR_ISSUES` | `NEEDS_CHANGES` | `NOT_IMPLEMENTED`

**DETAILS**: Explain what the code does vs what the paragraph requires.
Quote specific lines. If there are issues, describe the fix.

