# Spec Paragraph Review: Height Calculation — group 23/30

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Height Calculation** (id: `height-calculation`): Computing heights for different box types

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)
- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `height-calculation:b32921`)

**Source**: 6.4. (from `css-position-3.html`)
**Section ID**: `abs-replaced-height`
**Matched keywords**: height

> After establishing the height (https://www.w3.org/TR/css-sizing-3/#propdef-height) , in order to position the replaced element, apply the following rules as appropriate.

## Spec Paragraph 2 (tag: `height-calculation:e7dfbc`)

**Source**: 6.4. (from `css-position-3.html`)
**Section ID**: `abs-replaced-height`
**Matched keywords**: height

> Otherwise, if height (https://www.w3.org/TR/css-sizing-3/#propdef-height) has a computed value of auto and the element has an intrinsic ratio then the used value of height is:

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

