# Spec Paragraph Review: Box Model — group 37/113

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

## Spec Paragraph 1 (tag: `box-model:02e0f9`)

**Source**: 6.2. Trimming Over/Under Text: the text-box-trim property (from `css-inline-3.html`)
**Section ID**: `text-box-trim`
**Matched keywords**: content edge, padding, border

> For block containers (https://www.w3.org/TR/css-display-3/#block-container) and column boxes (https://www.w3.org/TR/css-multicol-1/#column-box) : trim the block-end (https://www.w3.org/TR/css-writing-modes-4/#block-end) side of the last formatted line to the specified metric of its root inline box . If there is no such line, or if there is intervening non-zero padding or borders, there is no effect. For inline boxes (https://www.w3.org/TR/css-display-3/#inline-box) : trims the block-end (https://www.w3.org/TR/css-writing-modes-4/#block-end) side of the box to match its content edge (https://www.w3.org/TR/css-box-3/#content-edge) to the metric specified by text-box-edge . trim-both Specifies the behavior of trim-start and trim-end simultaneously. Note: Like ::first-line (https://www.w3.org/TR/css-pseudo-4/#selectordef-first-line) , this property does not apply to, or propagate through, flex, grid, or table formatting contexts (https://www.w3.org/TR/css-display-3/#formatting-context) . Note: The block-end (https://www.w3.org/TR/css-writing-modes-4/#block-end) side does not coincide with the line-under (https://www.w3.org/TR/css-writing-modes-4/#line-under) side when writing-mode (https://www.w3.org/TR/css-writing-modes-4/#propdef-writing-mode) is vertical-lr (https://www.w3.org/TR/css-writing-modes-4/#valdef-writing-mode-vertical-lr) . If multiple ancestors specify trimming on the same line box , the metric used is that of the innermost block container (https://www.w3.org/TR/css-display-3/#block-container) that requests trimming on that side of the line box . Note: Content and ink overflowing a box due to non-initial values of text-box-trim is handled the same as content that would overflow the box or line box otherwise. Unlike ::first-line (https://www.w3.org/TR/css-pseudo-4/#selectordef-first-line) , when applying to the first (or last) formatted line of a multi-column container (https://www.w3.org/TR/css-multicol-1/#multi-column-container) , this property applies to the first (or last) formatted lines of every column in the multi-column container . What happens if the column is split by a spanner? [Issue #11363] When the box to which text-box-trim has been applied is split by fragmentation (https://www.w3.org/TR/css-break-4/#fragmentation) [CSS-BREAK-3] , whether trimming is applied per fragment

## Spec Paragraph 2 (tag: `box-model:929f42`)

**Source**: 6.2. Trimming Over/Under Text: the text-box-trim property (from `css-inline-3.html`)
**Section ID**: `text-box-trim`
**Matched keywords**: content edge, padding, border

> No special handling of the first/last line box when applied to a block container (https://www.w3.org/TR/css-display-3/#block-container) . When applied to an inline box (https://www.w3.org/TR/css-display-3/#inline-box) , specifies that the over/under content edges (https://www.w3.org/TR/css-box-3/#content-edge) coincide with the text-over / text-under baselines regardless of text-box-edge . trim-start For block containers (https://www.w3.org/TR/css-display-3/#block-container) and column boxes (https://www.w3.org/TR/css-multicol-1/#column-box) : trim the block-start (https://www.w3.org/TR/css-writing-modes-4/#block-start) side of the first formatted line (https://www.w3.org/TR/css-pseudo-4/#first-formatted-line) to the specified metric of its root inline box . If there is no such line, or if there is intervening non-zero padding or borders, there is no effect. For inline boxes (https://www.w3.org/TR/css-display-3/#inline-box) : trims the block-start (https://www.w3.org/TR/css-writing-modes-4/#block-start) side of the box to match its content edge (https://www.w3.org/TR/css-box-3/#content-edge) to the metric specified by text-box-edge . trim-end For block containers (https://www.w3.org/TR/css-display-3/#block-container) and column boxes (https://www.w3.org/TR/css-multicol-1/#column-box) : trim the block-end (https://www.w3.org/TR/css-writing-modes-4/#block-end) side of the last formatted line to the specified metric of its root inline box . If there is no such line, or if there is intervening non-zero padding or borders, there is no effect. For inline boxes (https://www.w3.org/TR/css-display-3/#inline-box) : trims the block-end (https://www.w3.org/TR/css-writing-modes-4/#block-end) side of the box to match its content edge (https://www.w3.org/TR/css-box-3/#content-edge) to the metric specified by text-box-edge . trim-both Specifies the behavior of trim-start and trim-end simultaneously. Note: Like ::first-line (https://www.w3.org/TR/css-pseudo-4/#selectordef-first-line) , this property does not apply to, or propagate through, flex, grid, or table formatting contexts (https://www.w3.org/TR/css-display-3/#formatting-context) . Note: The block-end (https://www.w3.org/TR/css-writing-modes-4/#block-end) side does not coincide with the line-under (https://www.w3.org/TR/css-writing-modes-4/#line-under) side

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

