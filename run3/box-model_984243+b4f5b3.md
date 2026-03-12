# Spec Paragraph Review: Box Model — group 25/113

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

## Spec Paragraph 1 (tag: `box-model:984243`)

**Source**: 6.1. (from `css-position-3.html`)
**Section ID**: `abs-non-replaced-width`
**Matched keywords**: margin, padding, border

> left + margin-left (https://www.w3.org/TR/css-box-4/#propdef-margin-left) + border-left-width (https://www.w3.org/TR/css-backgrounds-3/#propdef-border-left-width) + padding-left (https://www.w3.org/TR/css-box-4/#propdef-padding-left) + width (https://www.w3.org/TR/css-sizing-3/#propdef-width) + padding-right (https://www.w3.org/TR/css-box-4/#propdef-padding-right) + border-right-width (https://www.w3.org/TR/css-backgrounds-3/#propdef-border-right-width) + margin-right (https://www.w3.org/TR/css-box-4/#propdef-margin-right) + right = width of containing block

## Spec Paragraph 2 (tag: `box-model:b4f5b3`)

**Source**: 6.3. (from `css-position-3.html`)
**Section ID**: `abs-non-replaced-height`
**Matched keywords**: margin, padding, border

> top + margin-top (https://www.w3.org/TR/css-box-4/#propdef-margin-top) + border-top-width (https://www.w3.org/TR/css-backgrounds-3/#propdef-border-top-width) + padding-top (https://www.w3.org/TR/css-box-4/#propdef-padding-top) + height (https://www.w3.org/TR/css-sizing-3/#propdef-height) + padding-bottom (https://www.w3.org/TR/css-box-4/#propdef-padding-bottom) + border-bottom-width (https://www.w3.org/TR/css-backgrounds-3/#propdef-border-bottom-width) + margin-bottom (https://www.w3.org/TR/css-box-4/#propdef-margin-bottom) + bottom = height of containing block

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

