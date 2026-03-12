# Spec Paragraph Review: Width Calculation — group 5/47

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Width Calculation** (id: `width-calculation`): Computing widths for different box types

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)
- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `width-calculation:c120b3`)

**Source**: 6.1. (from `css-position-3.html`)
**Section ID**: `abs-non-replaced-width`
**Matched keywords**: width, margin-left, margin-right, auto

> If all three of left , width (https://www.w3.org/TR/css-sizing-3/#propdef-width) , and right are auto : First set any auto values for margin-left (https://www.w3.org/TR/css-box-4/#propdef-margin-left) and margin-right (https://www.w3.org/TR/css-box-4/#propdef-margin-right) to 0 . Then, if the direction (https://www.w3.org/TR/css-writing-modes-3/#propdef-direction) property of the element establishing the static-position containing block (https://www.w3.org/TR/css-display-4/#containing-block) is ltr (https://www.w3.org/TR/css-writing-modes-4/#valdef-direction-ltr) set left to the static position and apply rule number three below; otherwise, set right to the static-position and apply rule number one below.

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

