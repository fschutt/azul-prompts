# Spec Paragraph Review: Intrinsic Sizing — group 3/19

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Intrinsic Sizing** (id: `intrinsic-sizing`): Min-content, max-content, and fit-content

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)

## Spec Paragraph 1 (tag: `intrinsic-sizing:127a10`)

**Source**: 2.1. Auto Box Sizes (from `css-sizing-3.html`)
**Section ID**: `auto-box-sizes`
**Matched keywords**: min-content, max-content, fit-content, intrinsic size

> A box’s “ideal” size in a given axis when given infinite available space. Usually this is the smallest size the box could take in that axis while still fitting around its contents, i.e. minimizing unfilled space while avoiding overflow. max-content inline size The box’s “ideal” size in the inline axis (https://www.w3.org/TR/css-writing-modes-4/#inline-axis) . Usually the narrowest inline size (https://www.w3.org/TR/css-writing-modes-4/#inline-size) it could take while fitting around its contents if none of the soft wrap opportunities within the box were taken. (See § 5 Intrinsic Size Determination .) Note: This is called the “preferred width” in CSS2.1§10.3.5 (https://www.w3.org/TR/CSS2/visudet.html#float-width) and the “maximum cell width” in CSS2.1§17.5.2.2 (https://www.w3.org/TR/CSS2/tables.html#auto-table-layout) . max-content block size The box’s “ideal” size in the block axis (https://www.w3.org/TR/css-writing-modes-4/#block-axis) . Usually the block size (https://www.w3.org/TR/css-writing-modes-4/#block-size) of the content after layout. min-content size Nominally, the smallest size a box could take that doesn’t lead to overflow that could be avoided by choosing a larger size . Formally, the size of the box when sized under a min-content constraint , see § 5 Intrinsic Size Determination . min-content inline size The min-content size in the inline axis (https://www.w3.org/TR/css-writing-modes-4/#inline-axis) . Typically, the inline size (https://www.w3.org/TR/css-writing-modes-4/#inline-size) that would fit around its contents if all soft wrap opportunities within the box were taken. Note: This is called the “preferred minimum width” in CSS2.1§10.3.5 (https://www.w3.org/TR/CSS2/visudet.html#float-width) and the “minimum content width” in CSS2.1§17.5.2.2 (https://www.w3.org/TR/CSS2/tables.html#auto-table-layout) . min-content block size The min-content size in the block axis (https://www.w3.org/TR/css-writing-modes-4/#block-axis) . For block containers (https://www.w3.org/TR/css-display-3/#block-container) , tables, and inline boxes (https://www.w3.org/TR/css-display-3/#inline-box) , this is equivalent to the max-content block size . fit-content size fit-content inline size fit-content block size If the available space in a given axis is definite ,

## Spec Paragraph 2 (tag: `intrinsic-sizing:ea6108`)

**Source**: 5.1. Intrinsic Sizes (from `css-sizing-3.html`)
**Section ID**: `intrinsic-sizes`
**Matched keywords**: min-content, max-content, intrinsic size

> Although the auto size of text input controls such as HTML’s <input type=text and <textarea elements is typically a fixed size, the contents of such elements can be used to determine a content-based intrinsic size , as for non-replaced block containers. The min-content and max-content keywords of the sizing properties thus represent content-based sizes for form controls which render their value as text contained within their box, allowing such controls to size to fit their visible contents similarly to regular non-replaced elements.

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

