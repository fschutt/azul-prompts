# Spec Paragraph Review: Writing Modes — group 44/69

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

## Spec Paragraph 1 (tag: `writing-modes:451a3e`)

**Source**: 3.2. Baselines and Metrics (from `css-inline-3.html`)
**Section ID**: `baseline-types`
**Matched keywords**: writing-mode, block axis

> Corresponds to a conceptual descent normalized to ensure 1em between em-over and em-under . See A.1: Calculating Em-over and Em-under . Note: These metrics are optical design metrics, and therefore do not necessarily correspond exactly to actual glyph outlines. In general, these metrics are taken from the appropriate font, but if they are missing or need to be derived from a box rather than text, they must be synthesized, see § 3.3 Baselines of Glyphs and Boxes and Appendix A: Synthesizing Alignment Metrics . 3.2.1. Ascent and Descent Metrics CSS assumes that every font has font metrics that specify a characteristic height above the baseline—​called the ascent metric —​and a characteristic depth below it—​called the descent metric —​which CSS uses for laying out text and boxes in an inline formatting context . Note that these are metrics of the font as a whole and need not correspond to the ascender and descender of any individual glyph. Note: It is recommended that implementations that use OpenType or TrueType fonts use the metrics sTypoAscender and sTypoDescender from the font’s OS/2 table (after scaling to the current element’s font size) to find the ascent metric and descent metric for CSS layout. In the absence of these metrics, the "Ascent" and "Descent" metrics from the HHEA table should be used. 3.2.2. Line Gap Metrics Font formats can allow for a font-recommended “line gap” or “external leading” metric. This metric is referred to as the line gap metric , and may be incorporated into the line box logical height (https://www.w3.org/TR/css-writing-modes-4/#logical-height) calculations when line-height is normal as described in § 5.3 Calculating the Logical Height Contributions (“Layout Bounds”) of Inline Boxes . Note: In OpenType, the line gap metric can be found as sTypoLineGap or hhea.lineGap . UAs must floor the line gap metric at zero. 3.3. Baselines of Glyphs and Boxes Each font, glyph, and inline-level box (https://www.w3.org/TR/css-display-3/#inline-level-box) is assumed to have a baseline coordinate for each baseline type indicating that baseline ’s position on its block axis (https://www.w3.org/TR/css-writing-modes-4/#block-axis) . The set of such baselines is called its baseline set .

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

