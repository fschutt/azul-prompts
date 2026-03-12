# Spec Paragraph Review: Intrinsic Sizing — group 9/19

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Intrinsic Sizing** (id: `intrinsic-sizing`): Min-content, max-content, and fit-content

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)

## Spec Paragraph 1 (tag: `intrinsic-sizing:af39b6`)

**Source**: 2.1. Auto Box Sizes (from `css-sizing-3.html`)
**Section ID**: `auto-box-sizes`
**Matched keywords**: min-content, max-content, intrinsic size

> The size a box would take if its outer size filled the available space in the given axis; in other words, the stretch fit into the available space , if that is definite . Undefined if the available space is indefinite . Note: For the inline axis (https://www.w3.org/TR/css-writing-modes-4/#inline-axis) , this is called the “available width” in CSS2.1§10.3.5 (https://www.w3.org/TR/CSS2/visudet.html#float-width) and computed by the rules in CSS2.1§10.3.3 (https://www.w3.org/TR/CSS2/visudet.html#blockwidth) . Note: Calculations involving this size need to specify a fallback behavior for when the available space is indefinite if that happens to be possible. max-content size A box’s “ideal” size in a given axis when given infinite available space. Usually this is the smallest size the box could take in that axis while still fitting around its contents, i.e. minimizing unfilled space while avoiding overflow. max-content inline size The box’s “ideal” size in the inline axis (https://www.w3.org/TR/css-writing-modes-4/#inline-axis) . Usually the narrowest inline size (https://www.w3.org/TR/css-writing-modes-4/#inline-size) it could take while fitting around its contents if none of the soft wrap opportunities within the box were taken. (See § 5 Intrinsic Size Determination .) Note: This is called the “preferred width” in CSS2.1§10.3.5 (https://www.w3.org/TR/CSS2/visudet.html#float-width) and the “maximum cell width” in CSS2.1§17.5.2.2 (https://www.w3.org/TR/CSS2/tables.html#auto-table-layout) . max-content block size The box’s “ideal” size in the block axis (https://www.w3.org/TR/css-writing-modes-4/#block-axis) . Usually the block size (https://www.w3.org/TR/css-writing-modes-4/#block-size) of the content after layout. min-content size Nominally, the smallest size a box could take that doesn’t lead to overflow that could be avoided by choosing a larger size . Formally, the size of the box when sized under a min-content constraint , see § 5 Intrinsic Size Determination . min-content inline size The min-content size in the inline axis (https://www.w3.org/TR/css-writing-modes-4/#inline-axis) . Typically, the inline size (https://www.w3.org/TR/css-writing-modes-4/#inline-size) that would fit around its contents if all soft wrap opportunities within the box were taken. Note: This is called the “preferred minimum width” in CSS2.1§10.3.5 (https://www.w3.org/TR/CSS2/visudet.html#float-width) and the “minimum content width” in CSS2.1§17.5.2.2 (https://www.w3.org/TR/CSS2/tables.html#auto-table-layout) .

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

