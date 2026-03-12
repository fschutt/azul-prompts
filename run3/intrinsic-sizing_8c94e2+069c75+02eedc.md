# Spec Paragraph Review: Intrinsic Sizing — group 2/19

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Intrinsic Sizing** (id: `intrinsic-sizing`): Min-content, max-content, and fit-content

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)

## Spec Paragraph 1 (tag: `intrinsic-sizing:8c94e2`)

**Source**: 2.1. Auto Box Sizes (from `css-sizing-3.html`)
**Section ID**: `auto-box-sizes`
**Matched keywords**: min-content, max-content, fit-content, intrinsic size

> The box’s “ideal” size in the block axis (https://www.w3.org/TR/css-writing-modes-4/#block-axis) . Usually the block size (https://www.w3.org/TR/css-writing-modes-4/#block-size) of the content after layout. min-content size Nominally, the smallest size a box could take that doesn’t lead to overflow that could be avoided by choosing a larger size . Formally, the size of the box when sized under a min-content constraint , see § 5 Intrinsic Size Determination . min-content inline size The min-content size in the inline axis (https://www.w3.org/TR/css-writing-modes-4/#inline-axis) . Typically, the inline size (https://www.w3.org/TR/css-writing-modes-4/#inline-size) that would fit around its contents if all soft wrap opportunities within the box were taken. Note: This is called the “preferred minimum width” in CSS2.1§10.3.5 (https://www.w3.org/TR/CSS2/visudet.html#float-width) and the “minimum content width” in CSS2.1§17.5.2.2 (https://www.w3.org/TR/CSS2/tables.html#auto-table-layout) . min-content block size The min-content size in the block axis (https://www.w3.org/TR/css-writing-modes-4/#block-axis) . For block containers (https://www.w3.org/TR/css-display-3/#block-container) , tables, and inline boxes (https://www.w3.org/TR/css-display-3/#inline-box) , this is equivalent to the max-content block size . fit-content size fit-content inline size fit-content block size If the available space in a given axis is definite , equal to clamp( min-content size , stretch-fit size , max-content size ) (i.e. max( min-content size , min( max-content size , stretch-fit size )) ). When sizing under a min-content constraint , equal to the min-content size . Otherwise, equal to the max-content size in that axis. Note: This is called the “shrink-to-fit” width in CSS2.1§10.3.5 (https://www.w3.org/TR/CSS2/visudet.html#float-width) and CSS Multi-column Layout § 3.4 (https://www.w3.org/TR/css3-multicol/#pseudo-algorithm) . intrinsic size A max-content size or min-content size ,

## Spec Paragraph 2 (tag: `intrinsic-sizing:069c75`)

**Source**: 3.2. Sizing Values: the <length-percentage (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) , auto (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) | none , min-content , max-content , and fit-content() values (from `css-sizing-3.html`)
**Section ID**: `sizing-values`
**Matched keywords**: min-content, max-content, fit-content, automatic size

> Use the max-content size in the relevant axis; for a box’s block size (https://www.w3.org/TR/css-writing-modes-4/#block-size) , unless otherwise specified, this is equivalent to its automatic size . fit-content( <length-percentage (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) ) Use the fit-content formula with the available space (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) replaced by the specified argument, i.e. min( max-content , max( min-content , <length-percentage (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) )) , where the <length-percentage (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) argument is resolved exactly as for <length-percentage values standing alone. Negative <length-percentage (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) values are invalid. In all cases, the used value is floored to preserve a non-negative inner size (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) . Note: The min-content (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) , max-content (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) , and fit-content() values are new in Level 3. Note: The flex-basis (https://www.w3.org/TR/css-flexbox-1/#propdef-flex-basis) property hereby also gains these new keywords, as its values are defined by reference to < width . Note: This section previously defined stretch (https://www.w3.org/TR/css-sizing-4/#valdef-width-stretch) and fit-content (https://www.w3.org/TR/css-sizing-4/#valdef-width-fit-content) as keywords representing the stretch-fit size and fit-content size , respectively. These keywords have been deferred to Level 4 (along with an additional contain (https://www.w3.org/TR/css-sizing-4/#valdef-width-contain) keyword that behaves similarly to stretch but preserves the preferred aspect ratio , if any) to better work out the implications in situations with indefinite available space . 3.2.1. “Behaving as auto ” To have a common term for both when width / height computes to auto and when it is defined to behave as if auto were specified

## Spec Paragraph 3 (tag: `intrinsic-sizing:02eedc`)

**Source**: 2.1. Auto Box Sizes (from `css-sizing-3.html`)
**Section ID**: `auto-box-sizes`
**Matched keywords**: min-content, max-content, fit-content, intrinsic size

> Nominally, the smallest size a box could take that doesn’t lead to overflow that could be avoided by choosing a larger size . Formally, the size of the box when sized under a min-content constraint , see § 5 Intrinsic Size Determination . min-content inline size The min-content size in the inline axis (https://www.w3.org/TR/css-writing-modes-4/#inline-axis) . Typically, the inline size (https://www.w3.org/TR/css-writing-modes-4/#inline-size) that would fit around its contents if all soft wrap opportunities within the box were taken. Note: This is called the “preferred minimum width” in CSS2.1§10.3.5 (https://www.w3.org/TR/CSS2/visudet.html#float-width) and the “minimum content width” in CSS2.1§17.5.2.2 (https://www.w3.org/TR/CSS2/tables.html#auto-table-layout) . min-content block size The min-content size in the block axis (https://www.w3.org/TR/css-writing-modes-4/#block-axis) . For block containers (https://www.w3.org/TR/css-display-3/#block-container) , tables, and inline boxes (https://www.w3.org/TR/css-display-3/#inline-box) , this is equivalent to the max-content block size . fit-content size fit-content inline size fit-content block size If the available space in a given axis is definite , equal to clamp( min-content size , stretch-fit size , max-content size ) (i.e. max( min-content size , min( max-content size , stretch-fit size )) ). When sizing under a min-content constraint , equal to the min-content size . Otherwise, equal to the max-content size in that axis. Note: This is called the “shrink-to-fit” width in CSS2.1§10.3.5 (https://www.w3.org/TR/CSS2/visudet.html#float-width) and CSS Multi-column Layout § 3.4 (https://www.w3.org/TR/css3-multicol/#pseudo-algorithm) . intrinsic size A max-content size or min-content size , i.e. a size arising primarily from the size of the content. (Some uses of this term may refer also to sizes derived primarily from one of these two sizes.) Replaced elements (https://www.w3.org/TR/css-display-3/#replaced-element) frequently derive their intrinsic size from their natural dimensions (https://www.w3.org/TR/css-images-3/#natural-dimensions) .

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

