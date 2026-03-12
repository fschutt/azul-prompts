# Spec Paragraph Review: Box Sizing — group 2/6

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Box Sizing** (id: `box-sizing`): box-sizing: border-box vs content-box width/height interpretation

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)
- `layout/src/solver3/getters.rs` (4632 lines)
- `css/src/props/layout/dimensions.rs` (763 lines)

## Relevant Types

- `css/src/props/layout/dimensions.rs:36` — enum CalcAstItem
- `css/src/props/layout/dimensions.rs:222` — enum LayoutWidth
- `css/src/props/layout/dimensions.rs:294` — enum LayoutHeight
- `css/src/props/layout/dimensions.rs:379` — enum LayoutBoxSizing

## Spec Paragraph 1 (tag: `box-sizing:8159a8`)

**Source**: 3.2. Sizing Values: the <length-percentage (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) , auto (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) | none , min-content , max-content , and fit-content() values (from `css-sizing-3.html`)
**Section ID**: `sizing-values`
**Matched keywords**: box-sizing, border-box, content-box

> Specifies the size of the box using <length (https://www.w3.org/TR/css-values-4/#length-value) and/or <percentage (https://www.w3.org/TR/css-values-4/#percentage-value) . The box-sizing (https://www.w3.org/TR/css-values-4/#percentage-value) property indicates whether the content box (https://www.w3.org/TR/css-box-4/#content-box) or border box (https://www.w3.org/TR/css-box-4/#border-box) is measured. Percentages are resolved against the width/height, as appropriate, of the box’s containing block (https://www.w3.org/TR/css-display-3/#containing-block) . If, in a particular axis, the containing block’s size depends on the box’s size, see the relevant layout module for special rules on how to resolve percentages. Negative values are invalid. auto For width (https://www.w3.org/TR/css-values-4/#length-value) / height , specifies an automatic size ( automatic block size (https://www.w3.org/TR/css-writing-modes-4/#block-size) / automatic inline size (https://www.w3.org/TR/css-writing-modes-4/#inline-size) ). See the relevant layout module for how to calculate this. For min-width / min-height , specifies an automatic minimum size . Unless otherwise defined by the relevant layout module, however, it resolves to a used value of 0 . For backwards-compatibility, the resolved value (https://www.w3.org/TR/cssom-1/#resolved-value) of this keyword is zero for boxes of all [CSS2] display types (https://www.w3.org/TR/css-display-3/#display-type) : block and inline boxes, inline blocks, and all the table layout boxes. It also resolves to zero when no box is generated. none No limit on the size of the box. min-content Use the min-content size in the relevant axis; for a box’s block size (https://www.w3.org/TR/css-writing-modes-4/#block-size) , unless otherwise specified, this is equivalent to its automatic size . max-content Use the max-content size in the relevant axis; for a box’s block size (https://www.w3.org/TR/css-writing-modes-4/#block-size) ,

## Spec Paragraph 2 (tag: `box-sizing:b0ff05`)

**Source**: 3.3. Box Edges for Sizing: the box-sizing property (from `css-sizing-3.html`)
**Section ID**: `box-sizing`
**Matched keywords**: border-box, content-box

> On the other hand, by changing to border-box , the border-box is set to 100px , with the content-box size calculating to 80px :

**Full spec**: https://www.w3.org/TR/css-sizing-3/#box-sizing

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

