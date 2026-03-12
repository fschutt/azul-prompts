# Spec Paragraph Review: Height Calculation — group 11/30

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Height Calculation** (id: `height-calculation`): Computing heights for different box types

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)
- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `height-calculation:93e91c`)

**Source**: 6.3. (from `css-position-3.html`)
**Section ID**: `abs-non-replaced-height`
**Matched keywords**: margin-top, margin-bottom

> If none of the three are auto : If both margin-top (https://www.w3.org/TR/css-box-4/#propdef-margin-top) and margin-bottom (https://www.w3.org/TR/css-box-4/#propdef-margin-bottom) are auto , solve the equation under the extra constraint that the two margins get equal values. If one of margin-top or margin-bottom is auto , solve the equation for that value. If the values are over-constrained, ignore the value for bottom and solve for that value.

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

