# Spec Paragraph Review: Containing Block — group 5/80

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Containing Block** (id: `containing-block`): Containing block establishment and resolution

## Source Files to Read

- `layout/src/solver3/mod.rs` (816 lines)

## Spec Paragraph 1 (tag: `containing-block:6bcb0c`)

**Source**: 2.1. (from `css-position-3.html`)
**Section ID**: `def-cb`
**Matched keywords**: containing block, initial containing block, ancestor, padding edge

> the containing block (https://www.w3.org/TR/css-display-4/#containing-block) is formed by the padding edge (https://www.w3.org/TR/css-box-4/#padding-edge) of the ancestor, unless otherwise specified (for example, see CSS Grid Layout 1 § 9.1 With a Grid Container as Containing Block (https://www.w3.org/TR/css-grid-1/#abspos-items) ). If the ancestor is an inline box (https://www.w3.org/TR/css-display-4/#inline-box) , using the writing mode (https://www.w3.org/TR/css-writing-modes-4/#writing-mode) of that box, the containing block (https://www.w3.org/TR/css-display-4/#containing-block) is formed by forming a rectangle from the start (https://www.w3.org/TR/css-writing-modes-4/#start) -most content edges (https://www.w3.org/TR/css-box-4/#content-edge) (in both axes) of the first box fragment (https://www.w3.org/TR/css-break-4/#box-fragment) of the ancestor, and the end (https://www.w3.org/TR/css-writing-modes-4/#end) -most content edges of the end -most box fragment (s) of the ancestor in each axis. If there are multiple fragments on the same line (e.g. due to bidi reordering (https://www.w3.org/TR/css-writing-modes-3/#bidi-box-model) ), take the start -most fragment as the first fragment. What is a useful containing block to form when the box is fragmented across multiple lines? [Issue #8284] Note: The containing block (https://www.w3.org/TR/css-display-4/#containing-block) formed by a fragmented inline box (https://www.w3.org/TR/css-display-4/#inline-box) was undefined in [CSS2] . If no ancestor establishes one, the absolute positioning containing block is the initial containing block (https://www.w3.org/TR/css-display-4/#initial-containing-block) . Note: Properties that can cause a box to establish an absolute positioning containing block include position , transform (https://www.w3.org/TR/css-transforms-1/#propdef-transform) , will-change (https://www.w3.org/TR/css-will-change-1/#propdef-will-change) , contain (https://www.w3.org/TR/css-contain-2/#propdef-contain) … If the box has position: fixed : The containing block (https://www.w3.org/TR/css-display-4/#containing-block) is established by the nearest ancestor box that establishes an fixed positioning containing block , with the bounds of the containing block determined identically to the absolute positioning containing block . Note: Properties that can cause a box to establish

## Spec Paragraph 2 (tag: `containing-block:657f2f`)

**Source**: 2.1. (from `css-position-3.html`)
**Section ID**: `def-cb`
**Matched keywords**: containing block, initial containing block, ancestor

> its containing block is no longer "body"; it becomes the initial containing block (since there are no other positioned ancestor boxes).

## Spec Paragraph 3 (tag: `containing-block:7f5090`)

**Source**: 2.1. (from `css-position-3.html`)
**Section ID**: `def-cb`
**Matched keywords**: containing block, initial containing block, ancestor

> If no ancestor establishes one, the absolute positioning containing block is the initial containing block (https://www.w3.org/TR/css-display-4/#initial-containing-block) .

**Full spec**: https://www.w3.org/TR/CSS22/visudet.html#containing-block-details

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

