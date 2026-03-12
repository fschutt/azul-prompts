# Spec Paragraph Review: Intrinsic Sizing — group 4/19

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Intrinsic Sizing** (id: `intrinsic-sizing`): Min-content, max-content, and fit-content

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)

## Spec Paragraph 1 (tag: `intrinsic-sizing:8f3c0c`)

**Source**: 8.2. Hanging Glyphs (from `css-text-3.html`)
**Section ID**: `hanging`
**Matched keywords**: min-content, max-content, intrinsic size

> When a glyph at the start or end edge of a line hangs , it is not considered when measuring the line’s contents for fit, alignment, or justification. Depending on the line’s alignment/justification, this can result in the mark being placed outside the line box. The hanging glyph is also not taken into account when computing intrinsic sizes (https://www.w3.org/TR/css-sizing-3/#intrinsic-size) ( min-content size (https://www.w3.org/TR/css-sizing-3/#min-content) and max-content size (https://www.w3.org/TR/css-sizing-3/#max-content) ), and any sizes derived thereof. (The interaction of this measurement and kerning is currently UA-defined; the CSSWG welcomes advice on this point.)

**Full spec**: https://www.w3.org/TR/css-sizing-3/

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

