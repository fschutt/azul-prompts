# Spec Paragraph Review: Box Model — group 40/113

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

## Spec Paragraph 1 (tag: `box-model:cc170b`)

**Source**: 3.3. Box Edges for Sizing: the box-sizing property (from `css-sizing-3.html`)
**Section ID**: `box-sizing`
**Matched keywords**: margin, padding, border

> Sizes specified on sizing properties as <length-percentage (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) represent the box’s visually-apparent sizes, including the borders/padding (but not margin): they are applied to the border box (https://www.w3.org/TR/css-box-4/#border-box) . The padding and border of the box are laid out and drawn inside the specified width (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) and height , with the content box (https://www.w3.org/TR/css-box-4/#content-box) sized to fill the remaining space, floored at zero. The content width and height are calculated by subtracting the border and padding widths of the respective sides from the specified <length-percentage (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) . As the content width and height cannot be negative (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) , this computation is floored at zero. Used values, as exposed for instance through getComputedStyle() (https://www.w3.org/TR/cssom-1/#dom-window-getcomputedstyle) , also refer to the border box. Values affected by box-sizing include both raw <length-percentage (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) values and those used in functional notations such as fit-content() (https://www.w3.org/TR/css-values-4/#typedef-length-percentage) . In contrast, non-quantitative values such as auto and min-content are not influenced by the box-sizing property (unless otherwise specified). For example, the following properties set the content-box size of the box to 100px , with the border-box size calculating to 120px : .box { box-sizing : content-box ; /* default */ width: 100 px ; padding-left : 10 px ; border-left : 10 px solid ; } On the other hand, by changing to border-box , the border-box is set to 100px , with the content-box size calculating to 80px : .box { box-sizing : border-box ; width : 100 px ; padding-left : 10 px ; border-left : 10 px solid ; } The inner size can’t be less than zero, so if the padding (https://www.w3.org/TR/css-box-4/#propdef-padding) + border (https://www.w3.org/TR/css-backgrounds-3/#propdef-border) is greater than the specified border-box size, the box will end up larger than specified. In this case, the content-box size will floor at 0px so the border-box size ends up at 120px , even though width: 100px is specified for the border box:

## Spec Paragraph 2 (tag: `box-model:30b4d0`)

**Source**: 2. Terminology (from `css-sizing-3.html`)
**Section ID**: `terms`
**Matched keywords**: margin, padding, border

> The stretch fit into a given size is that size, minus the box’s computed margins (not collapsed, treating auto as zero), border, and padding in the given dimension (such that the outer size is a perfect fit), and flooring at zero (so that the inner size is not negative). Note: This is the formula used to calculate the auto widths of non-replaced blocks in normal flow in CSS2.1§10.3.3 (https://www.w3.org/TR/CSS2/visudet.html#blockwidth) . fallback size Some sizing algorithms do not work well with an infinite size. In these cases, the fallback size is used instead. Unless otherwise specified, this is the size of the initial containing block (https://www.w3.org/TR/css-display-3/#initial-containing-block) . 2.1. Auto Box Sizes There are four types of automatically-determined sizes in CSS (sizes resulting from auto sizing rules, depending on context): stretch-fit size stretch-fit inline size stretch-fit block size The size a box would take if its outer size filled the available space in the given axis; in other words, the stretch fit into the available space , if that is definite . Undefined if the available space is indefinite . Note: For the inline axis (https://www.w3.org/TR/css-writing-modes-4/#inline-axis) , this is called the “available width” in CSS2.1§10.3.5 (https://www.w3.org/TR/CSS2/visudet.html#float-width) and computed by the rules in CSS2.1§10.3.3 (https://www.w3.org/TR/CSS2/visudet.html#blockwidth) . Note: Calculations involving this size need to specify a fallback behavior for when the available space is indefinite if that happens to be possible. max-content size A box’s “ideal” size in a given axis when given infinite available space. Usually this is the smallest size the box could take in that axis while still fitting around its contents, i.e. minimizing unfilled space while avoiding overflow. max-content inline size The box’s “ideal” size in the inline axis (https://www.w3.org/TR/css-writing-modes-4/#inline-axis) . Usually the narrowest inline size (https://www.w3.org/TR/css-writing-modes-4/#inline-size) it could take while fitting around its contents if none of the soft wrap opportunities within the box were taken. (See § 5 Intrinsic Size Determination .) Note: This is called the “preferred width” in CSS2.1§10.3.5 (https://www.w3.org/TR/CSS2/visudet.html#float-width) and the “maximum cell width” in CSS2.1§17.5.2.2 (https://www.w3.org/TR/CSS2/tables.html#auto-table-layout) .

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

