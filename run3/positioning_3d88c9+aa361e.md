# Spec Paragraph Review: Positioning — group 82/137

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Positioning** (id: `positioning`): Relative, absolute, fixed positioning

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)
- `layout/src/solver3/mod.rs` (816 lines)

## Spec Paragraph 1 (tag: `positioning:3d88c9`)

**Source**: 4. (from `css-position-3.html`)
**Section ID**: `abspos-layout`
**Matched keywords**: position, absolute

> Because an absolutely positioned box does not affect the size of its containing block (https://www.w3.org/TR/css-display-4/#containing-block) , its available space (https://www.w3.org/TR/css-sizing-3/#available) is always definite (https://www.w3.org/TR/css-sizing-3/#definite) .

## Spec Paragraph 2 (tag: `positioning:aa361e`)

**Source**: 2. (from `css-position-3.html`)
**Section ID**: `position-property`
**Matched keywords**: position, absolute

> The position property determines which of the positioning schemes is used to calculate the position of a box. Values other than static make the box a positioned box , and cause it to establish an absolute positioning containing block for its descendants. Values have the following meanings:

**Full spec**: https://www.w3.org/TR/CSS22/visuren.html#positioning-scheme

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

