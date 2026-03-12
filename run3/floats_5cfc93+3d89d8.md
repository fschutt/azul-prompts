# Spec Paragraph Review: Floats — group 20/29

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Floats** (id: `floats`): Float positioning and flow interaction

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `floats:5cfc93`)

**Source**: 9.5.1 Positioning the float: the (from `css22-visuren.html`)
**Matched keywords**: float

> Similar to 'left', except the box is floated to the right, and content flows on the left side of the box, starting at the top.

## Spec Paragraph 2 (tag: `floats:3d89d8`)

**Source**: 9.5 Floats (from `css22-visuren.html`)
**Matched keywords**: float

> If there is not enough horizontal room for the float, it is shifted downward until either it fits or there are no more floats present.

**Full spec**: https://www.w3.org/TR/CSS22/visuren.html#floats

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

