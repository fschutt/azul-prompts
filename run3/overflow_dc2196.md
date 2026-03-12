# Spec Paragraph Review: Overflow — group 55/144

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Overflow** (id: `overflow`): Overflow clipping, scrolling, and BFC establishment

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)
- `layout/src/solver3/getters.rs` (4632 lines)
- `css/src/props/layout/overflow.rs` (345 lines)

## Relevant Types

- `css/src/props/layout/overflow.rs:13` — enum LayoutOverflow
- `css/src/props/layout/overflow.rs:149` — enum StyleScrollbarGutter
- `css/src/props/layout/overflow.rs:236` — struct StyleOverflowClipMargin

## Spec Paragraph 1 (tag: `overflow:dc2196`)

**Source**: 6.2. Trimming Over/Under Text: the text-box-trim property (from `css-inline-3.html`)
**Section ID**: `text-box-trim`
**Matched keywords**: overflow, auto, clip

> Specifies the behavior of trim-start and trim-end simultaneously. Note: Like ::first-line (https://www.w3.org/TR/css-pseudo-4/#selectordef-first-line) , this property does not apply to, or propagate through, flex, grid, or table formatting contexts (https://www.w3.org/TR/css-display-3/#formatting-context) . Note: The block-end (https://www.w3.org/TR/css-writing-modes-4/#block-end) side does not coincide with the line-under (https://www.w3.org/TR/css-writing-modes-4/#line-under) side when writing-mode (https://www.w3.org/TR/css-writing-modes-4/#propdef-writing-mode) is vertical-lr (https://www.w3.org/TR/css-writing-modes-4/#valdef-writing-mode-vertical-lr) . If multiple ancestors specify trimming on the same line box , the metric used is that of the innermost block container (https://www.w3.org/TR/css-display-3/#block-container) that requests trimming on that side of the line box . Note: Content and ink overflowing a box due to non-initial values of text-box-trim is handled the same as content that would overflow the box or line box otherwise. Unlike ::first-line (https://www.w3.org/TR/css-pseudo-4/#selectordef-first-line) , when applying to the first (or last) formatted line of a multi-column container (https://www.w3.org/TR/css-multicol-1/#multi-column-container) , this property applies to the first (or last) formatted lines of every column in the multi-column container . What happens if the column is split by a spanner? [Issue #11363] When the box to which text-box-trim has been applied is split by fragmentation (https://www.w3.org/TR/css-break-4/#fragmentation) [CSS-BREAK-3] , whether trimming is applied per fragment or only to the start/end edges of its first/last fragments is determined by box-decoration-break (https://www.w3.org/TR/css-break-4/#propdef-box-decoration-break) . If, when printing, trimming a line box would cause its content to be clipped, the UA may ignore text-box-trim on that edge of that line box . 6.3. Text Trimming Metrics: the text-box-edge property Name: text-box-edge Value: (https://www.w3.org/TR/css-values/#value-defs) auto | (https://www.w3.org/TR/css-values-4/#comb-one) <text-edge

**Full spec**: https://www.w3.org/TR/CSS22/visufx.html, https://www.w3.org/TR/css-overflow-3/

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

