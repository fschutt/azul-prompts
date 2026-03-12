# Spec Paragraph Review: Box Model — group 71/113

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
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

## Spec Paragraph 1 (tag: `box-model:a2f1c1`)

**Source**: 6.4. Inline Box Drawing Height: the inline-sizing property (from `css-inline-3.html`)
**Section ID**: `line-fill`
**Matched keywords**: margin edge, margin

> The content area (https://www.w3.org/TR/css-box-4/#content-area) of the inline box (https://www.w3.org/TR/css-display-3/#inline-box) is sized and positioned to fit (possibly hypothetical) text from its first available font (https://www.w3.org/TR/css-fonts-4/#first-available-font) . If text-box-trim indicates trimming, then the specified metric must be used. Otherwise, this specification does not specify how. A UA may, e.g., use the maximum ascender and descender of the font. (This would ensure that glyphs with parts above or below the em-box still fall within the content area, but leads to differently sized boxes for different fonts.) Note: If more than one font is used (which happen when glyphs are found in different fonts), the logical height (https://www.w3.org/TR/css-writing-modes-4/#logical-height) of the content area (https://www.w3.org/TR/css-box-4/#content-area) is not affected by the glyphs from the fallback fonts, and only depends on the first available font (https://www.w3.org/TR/css-fonts-4/#first-available-font) . However, these fallback glyphs can still affect the line box size when line-height is normal ; see § 5.3 Calculating the Logical Height Contributions (“Layout Bounds”) of Inline Boxes . stretch Once the line box has been sized and its contents positioned as for normal , the inline box (https://www.w3.org/TR/css-display-3/#inline-box) ’s box edges (https://www.w3.org/TR/css-box-4/#box-box-edge) are shifted such that its over (https://www.w3.org/TR/css-writing-modes-4/#over) / under (https://www.w3.org/TR/css-writing-modes-4/#under) margin edges (https://www.w3.org/TR/css-box-3/#margin-edge) coincide with the corresponding line box ’s edges, stretching the inline box ’s inner (https://www.w3.org/TR/css-sizing-3/#inner-size) logical height (https://www.w3.org/TR/css-writing-modes-4/#logical-height) so that its block-axis (https://www.w3.org/TR/css-writing-modes-4/#block-axis) outer size (https://www.w3.org/TR/css-sizing-3/#outer-size) fills the line box . (The sizes and positions of its in-flow (https://www.w3.org/TR/css-display-3/#in-flow) contents are not affected.) Note: The height (https://www.w3.org/TR/css-sizing-3/#propdef-height) property does not apply to inline boxes (https://www.w3.org/TR/css-display-3/#inline-box) . Note: The line-height has no impact on the size of an inline box (https://www.w3.org/TR/css-display-3/#inline-box) , it only affects its contribution to the logical height (https://www.w3.org/TR/css-writing-modes-4/#logical-height) of its line box .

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

