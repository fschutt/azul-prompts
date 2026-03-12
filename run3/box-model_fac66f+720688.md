# Spec Paragraph Review: Box Model — group 41/113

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

## Spec Paragraph 1 (tag: `box-model:fac66f`)

**Source**: 2.4.5.1. Conditions of Reordering-induced Box Fragmentation (from `css-writing-modes-4.html`)
**Section ID**: `bidi-fragmentation`
**Matched keywords**: margin, padding, border

> <p here is <em dir=rtl some MIXED</em TEXT.</p Rendering (visual order) in a wide containing block, resulting in one fragment: here is some DEXIM TXET. Rendering (visual order) in a narrow containing block, resulting in one fragment: here is some DEXIM TXET. 2.4.5.2. Box Model of Reordering-induced Box Fragments For each line box, UAs must take the fragments of each inline box and assign the margins, borders and padding in visual order (not logical order). The start -most fragment on the first line box in which the box appears has the start edge’s margin, border, and padding; and the end-most fragment on the last line box in which the box appears has the end edge’s margin, border, and padding. For example, in the horizontal-tb writing mode: When the parent’s direction property is ltr , the left-most box fragment on the first line box in which the box appears has the left margin, left border and left padding, and the right-most box fragment on the last line box in which the box appears has the right padding, right border and right margin. When the parent’s direction property is rtl , the right-most fragment of the first line box in which the box appears has the right padding, right border and right margin, and the left-most fragment of the last line box in which the box appears has the left margin, left border and left padding. Analogous rules hold for vertical writing modes. The box-decoration-break (https://www.w3.org/TR/css-break-4/#propdef-box-decoration-break) property can override this behavior to draw box decorations on both sides of each fragment. [CSS-BREAK-3] 3. Vertical Writing Modes In addition to extensions to CSS2.1’s support for bidirectional text, this module introduces the rules and properties needed to support vertical text layout in CSS. 3.1. Introduction to Vertical Writing This subsection is non-normative. Unlike languages that use the Latin script which are primarily laid out horizontally, Asian languages such as Chinese and Japanese can be laid out vertically. The Japanese example below shows the same text laid out horizontally and vertically. In the horizontal case, text is read from left to right, top to bottom. For the vertical case, the text is read top to bottom, right to left. Indentation from the left edge in the left-to-right horizontal case translates to indentation from the top edge in the top-to-bottom vertical case. Comparison of vertical and horizontal Japanese: iBunko application (iOS) For Chinese and Japanese lines are ordered either right to left or top to bottom, while for Mongolian and Manchu lines are ordered left to right.

## Spec Paragraph 2 (tag: `box-model:720688`)

**Source**: 2.4.5.1. Conditions of Reordering-induced Box Fragmentation (from `css-writing-modes-4.html`)
**Section ID**: `bidi-fragmentation`
**Matched keywords**: margin, padding, border

> <p here is <em some MIXED</em TEXT.</p Rendering (visual order) in a wide containing block, resulting in two inline box fragments separated by external content: here is some TXET DEXIM . Rendering (visual order) in a narrow containing block, resulting in two inline box fragments placed adjacent to each other: here is some DEXIM TXET. By contrast, in this example, where the mixed-direction phrase is kept together with an isolation, only one fragment is generated— the surrounding content will never split the <em ’s inline box (https://www.w3.org/TR/css-display-3/#inline-box) even inside an infinitely-long containing block: Source code (logical order): <p here is <em dir=rtl some MIXED</em TEXT.</p Rendering (visual order) in a wide containing block, resulting in one fragment: here is some DEXIM TXET. Rendering (visual order) in a narrow containing block, resulting in one fragment: here is some DEXIM TXET. 2.4.5.2. Box Model of Reordering-induced Box Fragments For each line box, UAs must take the fragments of each inline box and assign the margins, borders and padding in visual order (not logical order). The start -most fragment on the first line box in which the box appears has the start edge’s margin, border, and padding; and the end-most fragment on the last line box in which the box appears has the end edge’s margin, border, and padding. For example, in the horizontal-tb writing mode: When the parent’s direction property is ltr , the left-most box fragment on the first line box in which the box appears has the left margin, left border and left padding, and the right-most box fragment on the last line box in which the box appears has the right padding, right border and right margin. When the parent’s direction property is rtl , the right-most fragment of the first line box in which the box appears has the right padding, right border and right margin, and the left-most fragment of the last line box in which the box appears has the left margin, left border and left padding. Analogous rules hold for vertical writing modes. The box-decoration-break (https://www.w3.org/TR/css-break-4/#propdef-box-decoration-break) property can override this behavior to draw box decorations on both sides of each fragment. [CSS-BREAK-3] 3. Vertical Writing Modes In addition to extensions to CSS2.1’s support for bidirectional text, this module introduces the rules and properties needed to support vertical text layout in CSS. 3.1. Introduction to Vertical Writing This subsection is non-normative. Unlike languages that use the Latin script which are primarily laid out horizontally, Asian languages such as Chinese and Japanese can be laid out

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

