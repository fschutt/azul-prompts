# Spec Paragraph Review: Intrinsic Sizing — group 1/19

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Intrinsic Sizing** (id: `intrinsic-sizing`): Min-content, max-content, and fit-content

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)

## Spec Paragraph 1 (tag: `intrinsic-sizing:ea2c2c`)

**Source**: 3.4. New Column Sizing Values: the min-content , max-content , and fit-content() values (from `css-sizing-3.html`)
**Section ID**: `column-sizing`
**Matched keywords**: min-content, max-content, fit-content, intrinsic size, extrinsic size

> Specifies the optimal column width as the min-content inline size of the multi-column container’s contents. max-content Specifies the optimal column width as the max-content inline size of the multi-column container’s contents. fit-content( <length-percentage (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) ) Specifies the optimal column width as min( max-content size (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) , max( min-content size , <length-percentage (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) )) Note: The column width never varies by column. When the column width is informed by the multi-column container’s contents (as in the keywords above), all of its contents are taken under consideration and the calculated width is shared by all the columns. 4. Extrinsic Size Determination (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) Extrinsic sizing determines sizes based on the context of an element, without regard for its contents. 4.1. Percentage Sizing Percentages specify sizing of a box with respect to the box’s containing block (https://www.w3.org/TR/css-display-3/#containing-block) . For example, in the following markup: < article style = "height: 60em" < figure style = "height: 50%;" < img style = "height: 50%;" </ figure </ article the <figure would be 30em tall = 50% of the definite 60em height of the <article the <img would be 15em tall = 50% of the <figure ’s height (which is itself definite because it’s a percentage resolved against a definite length) See § 5.2.1 Intrinsic Contributions of Percentage-Sized Boxes for details on how to resolve percentages when the size of the containing block (https://www.w3.org/TR/css-display-3/#containing-block) depends on the size of its content. 5. Intrinsic Size Determination Intrinsic sizing determines sizes based on the contents of an element, without regard for its context. 5.1. Intrinsic Sizes The min-content size of a box in each axis is the size it would have if it was a float given an auto size in that axis

## Spec Paragraph 2 (tag: `intrinsic-sizing:c587fd`)

**Source**: 2.1. Auto Box Sizes (from `css-sizing-3.html`)
**Section ID**: `auto-box-sizes`
**Matched keywords**: min-content, max-content, fit-content, intrinsic size

> The min-content size in the block axis (https://www.w3.org/TR/css-writing-modes-4/#block-axis) . For block containers (https://www.w3.org/TR/css-display-3/#block-container) , tables, and inline boxes (https://www.w3.org/TR/css-display-3/#inline-box) , this is equivalent to the max-content block size . fit-content size fit-content inline size fit-content block size If the available space in a given axis is definite , equal to clamp( min-content size , stretch-fit size , max-content size ) (i.e. max( min-content size , min( max-content size , stretch-fit size )) ). When sizing under a min-content constraint , equal to the min-content size . Otherwise, equal to the max-content size in that axis. Note: This is called the “shrink-to-fit” width in CSS2.1§10.3.5 (https://www.w3.org/TR/CSS2/visudet.html#float-width) and CSS Multi-column Layout § 3.4 (https://www.w3.org/TR/css3-multicol/#pseudo-algorithm) . intrinsic size A max-content size or min-content size , i.e. a size arising primarily from the size of the content. (Some uses of this term may refer also to sizes derived primarily from one of these two sizes.) Replaced elements (https://www.w3.org/TR/css-display-3/#replaced-element) frequently derive their intrinsic size from their natural dimensions (https://www.w3.org/TR/css-images-3/#natural-dimensions) . 2.2. Intrinsic Size Contributions max-content contribution The size that a box contributes to its containing block (https://www.w3.org/TR/css-display-3/#containing-block) ’s max-content size . min-content contribution The size that a box contributes to its containing block (https://www.w3.org/TR/css-display-3/#containing-block) ’s min-content size . intrinsic size contribution A max-content contribution , min-content contribution ,

## Spec Paragraph 3 (tag: `intrinsic-sizing:1ce4fa`)

**Source**: 3.2. Sizing Values: the <length-percentage (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) , auto (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) | none , min-content , max-content , and fit-content() values (from `css-sizing-3.html`)
**Section ID**: `sizing-values`
**Matched keywords**: min-content, max-content, fit-content, automatic size

> For width / height , specifies an automatic size ( automatic block size (https://www.w3.org/TR/css-writing-modes-4/#block-size) / automatic inline size (https://www.w3.org/TR/css-writing-modes-4/#inline-size) ). See the relevant layout module for how to calculate this. For min-width / min-height , specifies an automatic minimum size . Unless otherwise defined by the relevant layout module, however, it resolves to a used value of 0 . For backwards-compatibility, the resolved value (https://www.w3.org/TR/cssom-1/#resolved-value) of this keyword is zero for boxes of all [CSS2] display types (https://www.w3.org/TR/css-display-3/#display-type) : block and inline boxes, inline blocks, and all the table layout boxes. It also resolves to zero when no box is generated. none No limit on the size of the box. min-content Use the min-content size in the relevant axis; for a box’s block size (https://www.w3.org/TR/css-writing-modes-4/#block-size) , unless otherwise specified, this is equivalent to its automatic size . max-content Use the max-content size in the relevant axis; for a box’s block size (https://www.w3.org/TR/css-writing-modes-4/#block-size) , unless otherwise specified, this is equivalent to its automatic size . fit-content( <length-percentage (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) ) Use the fit-content formula with the available space (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) replaced by the specified argument, i.e. min( max-content , max( min-content , <length-percentage (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) )) , where the <length-percentage (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) argument is resolved exactly as for <length-percentage values standing alone. Negative <length-percentage (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) values are invalid.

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

