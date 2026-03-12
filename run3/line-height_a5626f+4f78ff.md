# Spec Paragraph Review: Line Height & Vertical Align — group 8/9

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Line Height & Vertical Align** (id: `line-height`): Leading, half-leading, and vertical alignment

## Source Files to Read

- `layout/src/text3/glyphs.rs` (668 lines)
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

## Spec Paragraph 1 (tag: `line-height:a5626f`)

**Source**: 5.2. Text Edge Metrics: the line-fit-edge property (from `css-inline-3.html`)
**Section ID**: `text-edges`
**Matched keywords**: leading, half-leading

> Note: Although only leading applies positive half-leading , in order to allow text to be set tightly, all values apply negative half-leading , see § 5.3 Calculating the Logical Height Contributions (“Layout Bounds”) of Inline Boxes . Half-leading is applied equally to both sides of the text; for more precise overlap control authors can use line-fit-edge: text together with negative margins (https://www.w3.org/TR/css-box-4/#margin) on the affected text.

## Spec Paragraph 2 (tag: `line-height:4f78ff`)

**Source**: 6.2. Trimming Over/Under Text: the text-box-trim property (from `css-inline-3.html`)
**Section ID**: `text-box-trim`
**Matched keywords**: leading, half-leading

> On block containers (https://www.w3.org/TR/css-display-3/#block-container) , as well as on each column of a multi-column container (https://www.w3.org/TR/css-multicol-1/#multi-column-container) , specifies whether to trim half-leading at the start/end of the box’s content to better match its content edge (https://www.w3.org/TR/css-box-3/#content-edge) to its text content. The trimming edge in this case is specified by the start/end text-box-edge value of the affected line box ’s containing block (https://www.w3.org/TR/css-display-3/#containing-block) .

**Full spec**: https://www.w3.org/TR/CSS22/visudet.html#line-height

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

