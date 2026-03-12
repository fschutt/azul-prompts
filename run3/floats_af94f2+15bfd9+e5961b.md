# Spec Paragraph Review: Floats — group 19/29

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Floats** (id: `floats`): Float positioning and flow interaction

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `floats:af94f2`)

**Source**: 9.5 Floats (from `css22-visuren.html`)
**Matched keywords**: float

> because the content to the left of the float is displaced by the float and reflowed down its right side.

## Spec Paragraph 2 (tag: `floats:15bfd9`)

**Source**: 9.8.3 Floating a box (from `css22-visuren.html`)
**Matched keywords**: float

> Now consider the effect of floating the inner element's text to the right by means of the following rules:

## Spec Paragraph 3 (tag: `floats:e5961b`)

**Source**: 9.8.3 Floating a box (from `css22-visuren.html`)
**Matched keywords**: float

> cause the inner box to float to the right as before and the document's remaining text to flow into the vacated space:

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

