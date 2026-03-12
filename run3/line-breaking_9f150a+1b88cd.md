# Spec Paragraph Review: Line Breaking — group 15/33

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Line Breaking** (id: `line-breaking`): Soft wrap opportunities and line break rules

## Source Files to Read

- `layout/src/text3/knuth_plass.rs` (612 lines)
- `css/src/props/style/text.rs` (2952 lines)

## Relevant Types

- `css/src/props/style/text.rs:28` — struct StyleTextColor
- `css/src/props/style/text.rs:57` — enum StyleTextAlign
- `css/src/props/style/text.rs:91` — struct StyleLetterSpacing
- `css/src/props/style/text.rs:124` — struct StyleWordSpacing
- `css/src/props/style/text.rs:157` — struct StyleLineHeight
- `css/src/props/style/text.rs:179` — struct StyleTabSize
- `css/src/props/style/text.rs:214` — enum StyleWhiteSpace
- `css/src/props/style/text.rs:256` — enum StyleHyphens
- `css/src/props/style/text.rs:294` — enum StyleLineBreak
- `css/src/props/style/text.rs:337` — enum StyleWordBreak
- `css/src/props/style/text.rs:373` — enum StyleOverflowWrap
- `css/src/props/style/text.rs:411` — enum StyleTextAlignLast
- `css/src/props/style/text.rs:456` — enum StyleDirection
- `css/src/props/style/text.rs:485` — enum StyleUserSelect
- `css/src/props/style/text.rs:521` — enum StyleTextDecoration
- `css/src/props/style/text.rs:557` — enum StyleVerticalAlign
- `css/src/props/style/text.rs:794` — struct StyleTextIndent
- `css/src/props/style/text.rs:962` — struct StyleInitialLetter
- `css/src/props/style/text.rs:1093` — struct StyleLineClamp
- `css/src/props/style/text.rs:1184` — struct StyleHangingPunctuation
- `css/src/props/style/text.rs:1277` — enum StyleTextCombineUpright
- `css/src/props/style/text.rs:2097` — struct CaretColor
- `css/src/props/style/text.rs:2133` — struct CaretAnimationDuration
- `css/src/props/style/text.rs:2175` — struct CaretWidth
- `css/src/props/style/text.rs:2339` — enum StyleUnicodeBidi
- `css/src/props/style/text.rs:2429` — enum StyleTextBoxTrim
- `css/src/props/style/text.rs:2514` — enum StyleTextBoxEdge
- `css/src/props/style/text.rs:2598` — enum StyleDominantBaseline
- `css/src/props/style/text.rs:2697` — enum StyleAlignmentBaseline
- `css/src/props/style/text.rs:2793` — enum StyleInitialLetterAlign
- `css/src/props/style/text.rs:2877` — enum StyleInitialLetterWrap

## Spec Paragraph 1 (tag: `line-breaking:9f150a`)

**Source**: Changes since the May (from `css-writing-modes-4.html`)
**Section ID**: `changes-201805`
**Matched keywords**: line break, forced line break

> When combining text as for text-combine-upright: all , the glyphs of the combined text are bidi-isolated and composed horizontally (ignoring letter-spacing (https://www.w3.org/TR/css-text-3/#propdef-letter-spacing) and any forced line breaks, but using the specified font settings), similar to the contents of an inline-block (https://www.w3.org/TR/css-display-3/#valdef-display-inline-block) box with a horizontal writing mode and a line-height (https://www.w3.org/TR/CSS21/visudet.html#propdef-line-height) of 1em . Any document white space (https://www.w3.org/TR/css-text-3/#white-space) included at the start/end of the combined text is processed (https://www.w3.org/TR/css-text-3/#white-space-processing) [CSS-TEXT-3] as at the start/end of such an inline block.

## Spec Paragraph 2 (tag: `line-breaking:1b88cd`)

**Source**: 9.1.2. Layout Rules (from `css-writing-modes-4.html`)
**Section ID**: `text-combine-layout`
**Matched keywords**: line break, forced line break

> When combining text as for text-combine-upright: all , the glyphs of the combined text are bidi-isolated and composed horizontally (ignoring letter-spacing (https://www.w3.org/TR/css-text-3/#propdef-letter-spacing) and any forced line breaks, but using the specified font settings), similar to the contents of an inline-block (https://www.w3.org/TR/css-display-3/#valdef-display-inline-block) box with a horizontal writing mode and a line-height (https://www.w3.org/TR/CSS21/visudet.html#propdef-line-height) of 1em . Any document white space (https://www.w3.org/TR/css-text-3/#white-space) included at the start/end of the combined text is processed (https://www.w3.org/TR/css-text-3/#white-space-processing) [CSS-TEXT-3] as at the start/end of such an inline block. The effective size of the composition is assumed to be 1em square; anything outside the square is not measured for layout purposes. The UA should center the glyphs horizontally and vertically within the measured 1em square.

**Full spec**: https://www.w3.org/TR/css-text-3/#line-breaking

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

