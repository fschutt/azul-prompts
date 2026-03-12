# Spec Paragraph Review: Font Metrics — group 46/46

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Font Metrics** (id: `font-metrics`): Ascender, descender, cap-height, x-height for baseline calculations

## Source Files to Read

- `layout/src/text3/cache.rs` (8678 lines)
- `layout/src/text3/glyphs.rs` (668 lines)

## Spec Paragraph 1 (tag: `font-metrics:e480da`)

**Source**: 5.1. Line Spacing: the line-height property (from `css-inline-3.html`)
**Section ID**: `line-height-property`
**Matched keywords**: font metric

> Determine the preferred line height automatically based on font metrics. <length [0,∞] (https://www.w3.org/TR/css-values-4/#length-value) The specified length is used as the preferred line height (https://www.w3.org/TR/css-values-4/#length-value) . Negative values are illegal. <number [0,∞] (https://www.w3.org/TR/css-values-4/#number-value) The preferred line height (https://www.w3.org/TR/css-values-4/#number-value) is this number multiplied by the element’s computed font-size (https://www.w3.org/TR/CSS21/fonts.html#propdef-font-size) . Negative values are illegal. The computed value (https://www.w3.org/TR/CSS21/cascade.html#computed-value) is the same as the specified value (https://www.w3.org/TR/CSS21/cascade.html#specified-value) . <percentage [0,∞] (https://www.w3.org/TR/css-values-4/#percentage-value) The preferred line height (https://www.w3.org/TR/css-values-4/#percentage-value) and computed value (https://www.w3.org/TR/CSS21/cascade.html#computed-value) of the property is this percentage of the element’s computed font-size (https://www.w3.org/TR/CSS21/fonts.html#propdef-font-size) . Negative values are illegal. Note: Metrics from fonts other than the first available font (https://www.w3.org/TR/css-fonts-4/#first-available-font) only impact the layout bounds of an inline box (https://www.w3.org/TR/css-display-3/#inline-box) with line-height: normal . The three rules in the example below have the same used line height: div { line-height : 1.2 ; font-size : 10 pt } /* number */ div { line-height : 1.2 em ; font-size : 10 pt } /* length */ div { line-height : 120 % ; font-size : 10 pt } /* percentage */ However, they inherit differently: the first one inherits as a number, which will lead to different line heights if descendants have different font sizes; the last two as inherit as absolute lengths, which will not be influenced by the font size on descendants. The fact that percentages compute to lengths is annoying. See also Issue 3118 and Issue 2165 . Note: When line-fit-edge is leading , the margins, borders, and padding of inline boxes (https://www.w3.org/TR/css-display-3/#inline-box) do not affect the line box’s height calculation.

**Full spec**: https://www.w3.org/TR/css-inline-3/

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

