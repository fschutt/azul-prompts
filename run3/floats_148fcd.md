# Spec Paragraph Review: Floats — group 17/29

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Floats** (id: `floats`): Float positioning and flow interaction

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `floats:148fcd`)

**Source**: 2.1. Layout of Line Boxes (from `css-inline-3.html`)
**Section ID**: `line-boxes`
**Matched keywords**: float, floating box

> In general, the line-left (https://www.w3.org/TR/css-writing-modes-4/#line-left) edge of a line box touches the line-left edge of its containing block (https://www.w3.org/TR/css-display-3/#containing-block) and the line-right (https://www.w3.org/TR/css-writing-modes-4/#line-right) edge touches the line-right edge of its containing block , and thus the logical width (https://www.w3.org/TR/css-writing-modes-4/#logical-width) of a line box is equal to the inner (https://www.w3.org/TR/css-sizing-3/#inner-size) logical width of its containing block (i.e. the block container (https://www.w3.org/TR/css-display-3/#block-container) ’s content box (https://www.w3.org/TR/CSS21/box.html#x10) ). However, floating boxes or initial letter boxes can come between the containing block edge and the line box edge, reducing the space available to, and thus the logical width of, any such impacted line boxes . (See Cascading Style Sheets Level 2 Revision 1 (CSS 2.1) Specification § visuren#inline-formatting (https://www.w3.org/TR/CSS21//visuren#inline-formatting) / Cascading Style Sheets Level 2 Revision 1 (CSS 2.1) Specification § visuren#floats (https://www.w3.org/TR/CSS21//visuren#floats) and § 7 Initial Letters .)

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

