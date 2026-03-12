# Spec Paragraph Review: Min/Max Width & Height — group 12/14

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Min/Max Width & Height** (id: `min-max-sizing`): min-width, max-width, min-height, max-height constraints

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)

## Spec Paragraph 1 (tag: `min-max-sizing:411904`)

**Source**: 5.2.1. Intrinsic Contributions of Percentage-Sized Boxes (from `css-sizing-3.html`)
**Section ID**: `cyclic-percentage-contribution`
**Matched keywords**: min-height, percentage height

> < article style = "width: min-content" < aside style = "width: 50%;" LOOOOOOOOOOOOOOOOOOOONG </ aside </ article When calculating the width of the outer <article , the inner <aside behaves as width: auto , so the <article sets itself to the width of the long word. Since the <article ’s width didn’t depend on "real" layout, though, it’s treated as definite for resolving the <aside , whose width resolves to half that of the <article . In this example, < article style = "height:auto" < aside style = "height: 50%;" < div class = block style = "height: 150px;" </ div </ aside < section style = "height: 30px;" </ section </ article because the percentage block size (https://www.w3.org/TR/css-writing-modes-4/#block-size) ( height , in this case) on block-level elements is defined to not resolve inside content-sized containing blocks, the percentage height on the <aside is ignored, that is, it behaves exactly as if auto were specified. Letting percentages still resolve against a definite height when the min-height is intrinsic is an open issue. (CSS2 has a general statement about "height depending on contents", which this technically is, even though CSS2 didn’t have content-dependent keywords for min-height . Since this is new, we think we could have this different behavior.) The following examples illustrate how block-axis percentages resolve against a containing block whose size depends on its contents. < article style = "height:100px; min-height: min-content;" < aside style = "height: 50%;" < div style = "height: 150px;" </ div </ aside < section style = "height: 30px;" </ section </ article The initial height of the <article is 100px, as specified, which would make the <aside 50px tall when it resolved its percentage. However, we must calculate the min-height, by substituting it in for height . This causes the percentage on the <aside to behave as auto , so the <aside ends up 150px tall. The total height of the contents is thus 180px. This is larger than the specified 100px height, so the <article gets adjusted to 180px tall. Then, since the percentage could originally resolve against the (100px) height, it now resolves against the 180px height, so the <aside ends up being 90px tall. < article style = "height:auto; min-height: min-content;"

## Spec Paragraph 2 (tag: `min-max-sizing:737e62`)

**Source**: 5.2.1. Intrinsic Contributions of Percentage-Sized Boxes (from `css-sizing-3.html`)
**Section ID**: `cyclic-percentage-contribution`
**Matched keywords**: min-height, percentage height

> < article style = "height:auto" < aside style = "height: 50%;" < div class = block style = "height: 150px;" </ div </ aside < section style = "height: 30px;" </ section </ article because the percentage block size (https://www.w3.org/TR/css-writing-modes-4/#block-size) ( height , in this case) on block-level elements is defined to not resolve inside content-sized containing blocks, the percentage height on the <aside is ignored, that is, it behaves exactly as if auto were specified. Letting percentages still resolve against a definite height when the min-height is intrinsic is an open issue. (CSS2 has a general statement about "height depending on contents", which this technically is, even though CSS2 didn’t have content-dependent keywords for min-height . Since this is new, we think we could have this different behavior.) The following examples illustrate how block-axis percentages resolve against a containing block whose size depends on its contents. < article style = "height:100px; min-height: min-content;" < aside style = "height: 50%;" < div style = "height: 150px;" </ div </ aside < section style = "height: 30px;" </ section </ article The initial height of the <article is 100px, as specified, which would make the <aside 50px tall when it resolved its percentage. However, we must calculate the min-height, by substituting it in for height . This causes the percentage on the <aside to behave as auto , so the <aside ends up 150px tall. The total height of the contents is thus 180px. This is larger than the specified 100px height, so the <article gets adjusted to 180px tall. Then, since the percentage could originally resolve against the (100px) height, it now resolves against the 180px height, so the <aside ends up being 90px tall. < article style = "height:auto; min-height: min-content;" < aside style = "height: 50%;" < div class = block style = "height: 150px;" </ div </ aside < section style = "height: 30px;" </ section </ article In this case, the percentage on the <aside won’t normally resolve, because the containing block’s height is auto (and thus depends on the size of its contents). Instead it behaves as auto , resulting in a height of 150px for the <aside , and an initial height of 180px for the <article The min-height doesn’t change this; height: min-content; acts similarly to height: auto; and results in the same sizes.

**Full spec**: https://www.w3.org/TR/CSS22/visudet.html#min-max-widths, https://www.w3.org/TR/CSS22/visudet.html#min-max-heights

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

