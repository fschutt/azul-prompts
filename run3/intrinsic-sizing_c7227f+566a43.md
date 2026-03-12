# Spec Paragraph Review: Intrinsic Sizing — group 15/19

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Intrinsic Sizing** (id: `intrinsic-sizing`): Min-content, max-content, and fit-content

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)

## Spec Paragraph 1 (tag: `intrinsic-sizing:c7227f`)

**Source**: 4.1. (from `css-position-3.html`)
**Section ID**: `abspos-auto-size`
**Matched keywords**: max-content, automatic size

> However, if the box has an aspect-ratio, then an automatic size (https://www.w3.org/TR/css-sizing-3/#automatic-size) in the ratio-dependent axis (https://www.w3.org/TR/css-sizing-4/#ratio-dependent-axis) is instead resolved as a max-content size (https://www.w3.org/TR/css-sizing-3/#max-content) . When both axes have an automatic size , if only one axis has an auto inset then that axis is the ratio-dependent axis , else the block axis (https://www.w3.org/TR/css-writing-modes-4/#block-axis) is the ratio-dependent axis . An automatic size in the ratio-determining axis (https://www.w3.org/TR/css-sizing-4/#ratio-determining-axis) is determined as above.

## Spec Paragraph 2 (tag: `intrinsic-sizing:566a43`)

**Source**: 4.1. (from `css-position-3.html`)
**Section ID**: `abspos-auto-size`
**Matched keywords**: automatic size

> Its automatic size (https://www.w3.org/TR/css-sizing-3/#automatic-size) is its stretch-fit size (https://www.w3.org/TR/css-sizing-3/#stretch-fit-size) .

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

