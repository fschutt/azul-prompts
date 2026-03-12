# Spec Paragraph Review: Width Calculation — group 34/47

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Width Calculation** (id: `width-calculation`): Computing widths for different box types

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)
- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `width-calculation:16c305`)

**Source**: 6.4. (from `css-position-3.html`)
**Section ID**: `abs-replaced-height`
**Matched keywords**: width, auto

> Otherwise, if height (https://www.w3.org/TR/css-sizing-3/#propdef-height) has a computed value of auto , but none of the conditions above are met, then the used value of height must be set to the height of the largest rectangle that has a 2:1 ratio, has a height not greater than 150px , and has a width not greater than the device width.

## Spec Paragraph 2 (tag: `width-calculation:3b0efe`)

**Source**: 6.2. (from `css-position-3.html`)
**Section ID**: `abs-replaced-width`
**Matched keywords**: width, auto

> Otherwise, if width (https://www.w3.org/TR/css-sizing-3/#propdef-width) has a computed value of auto , but none of the conditions above are met, and then the used value of width becomes 300px . If 300px is too wide to fit the device, user agents should use the width of the largest rectangle that has a 2:1 ratio and fits the device instead.

**Full spec**: https://www.w3.org/TR/CSS22/visudet.html#Computing_widths_and_margins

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

