# Spec Paragraph Review: Writing Modes — group 43/69

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Writing Modes** (id: `writing-modes`): Block/inline axis mapping, direction, writing-mode

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)
- `layout/src/solver3/geometry.rs` (491 lines)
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

## Spec Paragraph 1 (tag: `writing-modes:6f16cc`)

**Source**: 8.2.1. Hanging Punctuation: the hanging-punctuation property (from `css-text-3.html`)
**Section ID**: `hanging-punctuation-property`
**Matched keywords**: writing-mode, direction

> A closing bracket or quote at the end of the last formatted line of an element hangs . This applies to all characters in the Unicode categories Pe, Pf, Pi plus the ASCII quote marks U+0027 ' APOSTROPHE and U+0022 " QUOTATION MARK. force-end A stop or comma at the end of a line hangs . allow-end A stop or comma at the end of a line conditionally hangs . At most one punctuation character may hang at each edge of the line. Stops and commas allowed to hang include: U+002C , COMMA U+002E . FULL STOP U+060C ، ARABIC COMMA U+06D4 ۔ ARABIC FULL STOP U+3001 、 IDEOGRAPHIC COMMA U+3002 。 IDEOGRAPHIC FULL STOP U+FF0C ， FULLWIDTH COMMA U+FF0E ． FULLWIDTH FULL STOP U+FE50 ﹐ SMALL COMMA U+FE51 ﹑ SMALL IDEOGRAPHIC COMMA U+FE52 ﹒ SMALL FULL STOP U+FF61 ｡ HALFWIDTH IDEOGRAPHIC FULL STOP U+FF64 ､ HALFWIDTH IDEOGRAPHIC COMMA The UA may include other characters as appropriate. Note: The CSS Working Group would appreciate if UAs including other characters would inform the working group of such additions. The allow-end and force-end are two variations of hanging punctuation used in East Asia. p { text-align : justify ; hanging-punctuation : allow-end ; } p { text-align : justify ; hanging-punctuation : force-end ; } The punctuation at the end of the first line for allow-end does not hang, because it fits without hanging. However, if force-end is used, it is forced to hang. The justification measures the line without the hanging punctuation. Therefore when the line is expanded, the punctuation is pushed outside the line. 8.3. Bidirectionality and Line Boxes The start (https://www.w3.org/TR/css-writing-modes-4/#start) and end (https://www.w3.org/TR/css-writing-modes-4/#end) sides of a line box are determined by the inline base direction (https://www.w3.org/TR/css-writing-modes-4/#inline-base-direction) of the line box.

**Full spec**: https://www.w3.org/TR/css-writing-modes-4/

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

