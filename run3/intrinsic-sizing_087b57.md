# Spec Paragraph Review: Intrinsic Sizing — group 8/19

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Intrinsic Sizing** (id: `intrinsic-sizing`): Min-content, max-content, and fit-content

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)

## Spec Paragraph 1 (tag: `intrinsic-sizing:087b57`)

**Source**: 4.1. (from `css-position-3.html`)
**Section ID**: `abspos-auto-size`
**Matched keywords**: max-content, fit-content, automatic size

> Its automatic size (https://www.w3.org/TR/css-sizing-3/#automatic-size) is its stretch-fit size (https://www.w3.org/TR/css-sizing-3/#stretch-fit-size) . Otherwise Its automatic size (https://www.w3.org/TR/css-sizing-3/#automatic-size) is its fit-content size (https://www.w3.org/TR/css-sizing-3/#fit-content-size) . However, if the box has an aspect-ratio, then an automatic size (https://www.w3.org/TR/css-sizing-3/#automatic-size) in the ratio-dependent axis (https://www.w3.org/TR/css-sizing-4/#ratio-dependent-axis) is instead resolved as a max-content size (https://www.w3.org/TR/css-sizing-3/#max-content) . When both axes have an automatic size , if only one axis has an auto inset then that axis is the ratio-dependent axis , else the block axis (https://www.w3.org/TR/css-writing-modes-4/#block-axis) is the ratio-dependent axis . An automatic size in the ratio-determining axis (https://www.w3.org/TR/css-sizing-4/#ratio-determining-axis) is determined as above. For the purpose of computing these sizes, any auto margins (https://www.w3.org/TR/css-box-4/#margin) are treated as zero. The automatic minimum size (https://www.w3.org/TR/css-sizing-3/#automatic-minimum-size) of an absolutely-positioned box is always zero. Note: To the extent that form controls can be resized (and are not directly representing replaced elements (https://www.w3.org/TR/css-display-4/#replaced-element) such as images), they are expected to be treated as non-replaced (https://www.w3.org/TR/css-display-4/#non-replaced) here. In HTML, all form controls other than <input type=image are treated as non-replaced . 4.2. Auto Margins of Absolutely-Positioned Boxes If either inset property in the relevant axis is auto , then any auto margins (https://www.w3.org/TR/css-box-4/#margin) resolve to zero. Otherwise, the remaining space is calculated as the size of its inset-modified containing block in the relevant axis minus the box’s used size in the relevant axis, and this remaining space is divided among any auto margins in the relevant axis. However, (all with respect to the writing mode (https://www.w3.org/TR/css-writing-modes-4/#writing-mode) of the containing block (https://www.w3.org/TR/css-display-4/#containing-block) ), if in the inline axis (https://www.w3.org/TR/css-writing-modes-4/#inline-axis) the remaining space is negative and both margins are auto , the start (https://www.w3.org/TR/css-writing-modes-4/#inline-start) margin resolves to zero and the end (https://www.w3.org/TR/css-writing-modes-4/#inline-end) margin receives the remaining space .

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

