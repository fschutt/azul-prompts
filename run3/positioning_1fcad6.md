# Spec Paragraph Review: Positioning — group 134/137

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Positioning** (id: `positioning`): Relative, absolute, fixed positioning

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)
- `layout/src/solver3/mod.rs` (816 lines)

## Spec Paragraph 1 (tag: `positioning:1fcad6`)

**Source**: 2.4.5.1. Conditions of Reordering-induced Box Fragmentation (from `css-writing-modes-4.html`)
**Section ID**: `bidi-fragmentation`
**Matched keywords**: position

> here is some DEXIM TXET. Rendering (visual order) in a narrow containing block, resulting in one fragment: here is some DEXIM TXET. 2.4.5.2. Box Model of Reordering-induced Box Fragments For each line box, UAs must take the fragments of each inline box and assign the margins, borders and padding in visual order (not logical order). The start -most fragment on the first line box in which the box appears has the start edge’s margin, border, and padding; and the end-most fragment on the last line box in which the box appears has the end edge’s margin, border, and padding. For example, in the horizontal-tb writing mode: When the parent’s direction property is ltr , the left-most box fragment on the first line box in which the box appears has the left margin, left border and left padding, and the right-most box fragment on the last line box in which the box appears has the right padding, right border and right margin. When the parent’s direction property is rtl , the right-most fragment of the first line box in which the box appears has the right padding, right border and right margin, and the left-most fragment of the last line box in which the box appears has the left margin, left border and left padding. Analogous rules hold for vertical writing modes. The box-decoration-break (https://www.w3.org/TR/css-break-4/#propdef-box-decoration-break) property can override this behavior to draw box decorations on both sides of each fragment. [CSS-BREAK-3] 3. Vertical Writing Modes In addition to extensions to CSS2.1’s support for bidirectional text, this module introduces the rules and properties needed to support vertical text layout in CSS. 3.1. Introduction to Vertical Writing This subsection is non-normative. Unlike languages that use the Latin script which are primarily laid out horizontally, Asian languages such as Chinese and Japanese can be laid out vertically. The Japanese example below shows the same text laid out horizontally and vertically. In the horizontal case, text is read from left to right, top to bottom. For the vertical case, the text is read top to bottom, right to left. Indentation from the left edge in the left-to-right horizontal case translates to indentation from the top edge in the top-to-bottom vertical case. Comparison of vertical and horizontal Japanese: iBunko application (iOS) For Chinese and Japanese lines are ordered either right to left or top to bottom, while for Mongolian and Manchu lines are ordered left to right. The change from horizontal to vertical writing can affect not just the layout, but also the typesetting. For example, the position of a punctuation

**Full spec**: https://www.w3.org/TR/CSS22/visuren.html#positioning-scheme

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

