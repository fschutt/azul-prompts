# Spec Paragraph Review: Box Model — group 66/113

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

## Spec Paragraph 1 (tag: `box-model:7fc84b`)

**Source**: 7.7. Initial Letter Wrapping: the initial-letter-wrap property (from `css-inline-3.html`)
**Section ID**: `initial-letter-wrapping`
**Matched keywords**: margin edge, margin

> No contour-fitting is performed: each impacted line is aligned flush to the inline-end (https://www.w3.org/TR/css-writing-modes-4/#inline-end) margin edge (https://www.w3.org/TR/css-box-3/#margin-edge) of the initial letter . first Behaves as none if the first typographic character unit (https://www.w3.org/TR/css-text-4/#typographic-character-unit) after the initial letter belongs to Unicode General Category Zs. Otherwise behaves as for all on the first line of the block containing the initial letter and as none on the rest. This example shows why contour-fitting the first line is necessary, and why it is dropped when the initial letter is followed by a space: In the top paragraph, the initial letter "A" has a word space after it: the gap between the top of the "A" and the next letter provides the necessary word separation. In the next paragraph, the initial letter "A" is part of the first word, and leaving a gap between the top of the "A" and the next letter would create a jarring visual break within the word. In this case, the first line of text should be kerned into the initial letter’s area, as shown in the bottom paragraph. Do we need an unconditional first ? (I.e. Should we rename this value to auto and add a first value that does not check for spaces?) See GitHub issue 410 all For each line of text impacted by the initial letter , the line box adjacent to the initial letter starts at the start (https://www.w3.org/TR/css-writing-modes-4/#start) -most point that does not overlap the initial letter ’s glyph outline. If the value of shape-outside is not none (https://www.w3.org/TR/css-shapes-1/#valdef-shape-outside-none) , shape-outside is used instead of the glyph outline. In both cases, shape-margin (https://www.w3.org/TR/css-shapes-1/#propdef-shape-margin) is applied to expand the outline, and the resulting outline is clipped by the initial letter ’s margin edges (https://www.w3.org/TR/css-box-3/#margin-edge) . Note: This value is at-risk. grid This value is the same as none , except that the exclusion area of the impacted lines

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

