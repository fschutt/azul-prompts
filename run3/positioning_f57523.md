# Spec Paragraph Review: Positioning — group 58/137

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Positioning** (id: `positioning`): Relative, absolute, fixed positioning

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)
- `layout/src/solver3/mod.rs` (816 lines)

## Spec Paragraph 1 (tag: `positioning:f57523`)

**Source**: 2. Terminology (from `css-sizing-3.html`)
**Section ID**: `terms`
**Matched keywords**: position, absolute, positioned element

> A one- or two-dimensional measurement: a block size (https://www.w3.org/TR/css-writing-modes-4/#block-size) and/or inline size (https://www.w3.org/TR/css-writing-modes-4/#inline-size) ; alternatively a width and/or height . Whether the width or height corresponds to an inline size (https://www.w3.org/TR/css-writing-modes-4/#inline-size) or block size (https://www.w3.org/TR/css-writing-modes-4/#block-size) depends on the writing mode (https://www.w3.org/TR/css-writing-modes-4/#writing-mode) . inner size The content-box (https://www.w3.org/TR/css2/box.html#box-dimensions) size of a box (https://www.w3.org/TR/css-display-3/#box) . Inner size outer size The margin-box (https://www.w3.org/TR/css2/box.html#box-dimensions) size of a box (https://www.w3.org/TR/css-display-3/#box) . Outer size definite size A size that can be determined without performing layout; that is, a <length (https://www.w3.org/TR/css-values-4/#length-value) , a measure of text (without consideration of line-wrapping), a size of the initial containing block (https://www.w3.org/TR/css-display-3/#initial-containing-block) , or a <percentage (https://www.w3.org/TR/css-values-4/#percentage-value) or other formula (such the “stretch-fit” sizing of non-replaced blocks (https://www.w3.org/TR/CSS2/visudet.html#blockwidth) [CSS2] (https://www.w3.org/TR/css-values-4/#percentage-value) ) that is resolved solely against definite (https://www.w3.org/TR/css-values-4/#length-value) sizes. Additionally, the size of the containing block (https://www.w3.org/TR/css-display-3/#containing-block) of an absolutely positioned element is always definite with respect to that element. indefinite size A size that is not definite . Indefinite available space is essentially infinite.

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

