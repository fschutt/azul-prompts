# Spec Paragraph Review: Box Model — group 36/113

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Box Model** (id: `box-model`): Content, padding, border, margin calculation

## Source Files to Read

- `layout/src/solver3/geometry.rs` (491 lines)
- `layout/src/solver3/getters.rs` (4632 lines)
- `css/src/props/layout/spacing.rs` (705 lines)

## Relevant Types

- `css/src/props/layout/spacing.rs:25` — struct LayoutPaddingTop
- `css/src/props/layout/spacing.rs:46` — struct LayoutPaddingRight
- `css/src/props/layout/spacing.rs:67` — struct LayoutPaddingBottom
- `css/src/props/layout/spacing.rs:88` — struct LayoutPaddingLeft
- `css/src/props/layout/spacing.rs:109` — struct LayoutPaddingInlineStart
- `css/src/props/layout/spacing.rs:130` — struct LayoutPaddingInlineEnd
- `css/src/props/layout/spacing.rs:151` — struct LayoutMarginTop
- `css/src/props/layout/spacing.rs:172` — struct LayoutMarginRight
- `css/src/props/layout/spacing.rs:193` — struct LayoutMarginBottom
- `css/src/props/layout/spacing.rs:214` — struct LayoutMarginLeft
- `css/src/props/layout/spacing.rs:235` — struct LayoutColumnGap
- `css/src/props/layout/spacing.rs:256` — struct LayoutRowGap
- `css/src/props/layout/spacing.rs:339` — struct LayoutPadding
- `css/src/props/layout/spacing.rs:468` — struct LayoutMargin

## Spec Paragraph 1 (tag: `box-model:be08c6`)

**Source**: 2. Terminology (from `css-sizing-3.html`)
**Section ID**: `terms`
**Matched keywords**: margin, padding, border

> The content-box (https://www.w3.org/TR/css2/box.html#box-dimensions) size of a box (https://www.w3.org/TR/css-display-3/#box) . Inner size outer size The margin-box (https://www.w3.org/TR/css2/box.html#box-dimensions) size of a box (https://www.w3.org/TR/css-display-3/#box) . Outer size definite size A size that can be determined without performing layout; that is, a <length (https://www.w3.org/TR/css-values-4/#length-value) , a measure of text (without consideration of line-wrapping), a size of the initial containing block (https://www.w3.org/TR/css-display-3/#initial-containing-block) , or a <percentage (https://www.w3.org/TR/css-values-4/#percentage-value) or other formula (such the “stretch-fit” sizing of non-replaced blocks (https://www.w3.org/TR/CSS2/visudet.html#blockwidth) [CSS2] (https://www.w3.org/TR/css-values-4/#percentage-value) ) that is resolved solely against definite (https://www.w3.org/TR/css-values-4/#length-value) sizes. Additionally, the size of the containing block (https://www.w3.org/TR/css-display-3/#containing-block) of an absolutely positioned element is always definite with respect to that element. indefinite size A size that is not definite . Indefinite available space is essentially infinite. available space A size representing the space into which a box is laid out, as determined by the rules of the formatting context in which it participates. The space available to a box is usually either a measurement of its containing block (https://www.w3.org/TR/css-display-3/#containing-block) (if that is definite ) or an infinite size (when it is indefinite ). Available space can alternatively be either a min-content constraint or a max-content constraint , which forces boxes laid into it to be laid out under that constraint. stretch fit The stretch fit into a given size is that size, minus the box’s computed margins (not collapsed, treating auto as zero), border, and padding in the given dimension (such that the outer size is a perfect fit), and flooring at zero (so that the inner size is not negative). Note: This is the formula used to calculate the auto widths

## Spec Paragraph 2 (tag: `box-model:33b951`)

**Source**: 2. Terminology (from `css-sizing-3.html`)
**Section ID**: `terms`
**Matched keywords**: margin, padding, border

> A size that is not definite . Indefinite available space is essentially infinite. available space A size representing the space into which a box is laid out, as determined by the rules of the formatting context in which it participates. The space available to a box is usually either a measurement of its containing block (https://www.w3.org/TR/css-display-3/#containing-block) (if that is definite ) or an infinite size (when it is indefinite ). Available space can alternatively be either a min-content constraint or a max-content constraint , which forces boxes laid into it to be laid out under that constraint. stretch fit The stretch fit into a given size is that size, minus the box’s computed margins (not collapsed, treating auto as zero), border, and padding in the given dimension (such that the outer size is a perfect fit), and flooring at zero (so that the inner size is not negative). Note: This is the formula used to calculate the auto widths of non-replaced blocks in normal flow in CSS2.1§10.3.3 (https://www.w3.org/TR/CSS2/visudet.html#blockwidth) . fallback size Some sizing algorithms do not work well with an infinite size. In these cases, the fallback size is used instead. Unless otherwise specified, this is the size of the initial containing block (https://www.w3.org/TR/css-display-3/#initial-containing-block) . 2.1. Auto Box Sizes There are four types of automatically-determined sizes in CSS (sizes resulting from auto sizing rules, depending on context): stretch-fit size stretch-fit inline size stretch-fit block size The size a box would take if its outer size filled the available space in the given axis; in other words, the stretch fit into the available space , if that is definite . Undefined if the available space is indefinite . Note: For the inline axis (https://www.w3.org/TR/css-writing-modes-4/#inline-axis) , this is called the “available width” in CSS2.1§10.3.5 (https://www.w3.org/TR/CSS2/visudet.html#float-width) and computed by the rules in CSS2.1§10.3.3 (https://www.w3.org/TR/CSS2/visudet.html#blockwidth) . Note: Calculations involving this size need to specify a fallback behavior

**Full spec**: https://www.w3.org/TR/CSS22/box.html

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

