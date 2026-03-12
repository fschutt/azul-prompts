# Spec Paragraph Review: Replaced Elements — group 2/9

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Replaced Elements** (id: `replaced-elements`): Intrinsic ratio sizing for images, video, canvas

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)
- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `replaced-elements:5a85ce`)

**Source**: 6.2. (from `css-position-3.html`)
**Section ID**: `abs-replaced-width`
**Matched keywords**: intrinsic ratio, intrinsic width, intrinsic height

> If height (https://www.w3.org/TR/css-sizing-3/#propdef-height) and width (https://www.w3.org/TR/css-sizing-3/#propdef-width) both have computed values of auto and the element has no intrinsic width, but does have an intrinsic height and intrinsic ratio; or if width has a computed value of auto , height has some other computed value, and the element does have an intrinsic ratio; then the used value of width is:

## Spec Paragraph 2 (tag: `replaced-elements:aedb26`)

**Source**: 6.2. (from `css-position-3.html`)
**Section ID**: `abs-replaced-width`
**Matched keywords**: replaced element, intrinsic ratio, intrinsic height

> If height (https://www.w3.org/TR/css-sizing-3/#propdef-height) and width (https://www.w3.org/TR/css-sizing-3/#propdef-width) both have computed values of auto , the element has an intrinsic ratio but no intrinsic height or width, and the containing block’s (https://www.w3.org/TR/css-display-4/#containing-block) width does not itself depend on the replaced element’s width, then the used value of width is calculated from the constraint equation used for block-level, non-replaced elements in (https://www.w3.org/TR/CSS21/visudet.html#blockwidth) normal flow (https://www.w3.org/TR/CSS2/visuren.html#normal-flow) .

**Full spec**: https://www.w3.org/TR/CSS22/visudet.html#inline-replaced-width, https://www.w3.org/TR/CSS22/visudet.html#inline-replaced-height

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

