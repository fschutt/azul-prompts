# Spec Paragraph Review: Font Metrics — group 6/46

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Font Metrics** (id: `font-metrics`): Ascender, descender, cap-height, x-height for baseline calculations

## Source Files to Read

- `layout/src/text3/cache.rs` (8678 lines)
- `layout/src/text3/glyphs.rs` (668 lines)

## Spec Paragraph 1 (tag: `font-metrics:207e6b`)

**Source**: 3.2. Baselines and Metrics (from `css-inline-3.html`)
**Section ID**: `baseline-types`
**Matched keywords**: ascent, descent, baseline, font metric

> Corresponds to the line-over (https://www.w3.org/TR/css-writing-modes-4/#line-over) ink edge of CJK (Han/Hangul/Kana) text. Assigned to icft in OpenType. ideographic-ink-under Corresponds to the line-under ink edge of CJK (Han/Hangul/Kana) text. Assigned icfb in OpenType. hanging Corresponds to hanging baseline from which characters in Tibetan and similar unicameral scripts with a strong but not absolute top edge seem to “hang”. Assigned to hang in OpenType and to bsln value 3 in TrueType AAT. math Corresponds to center baseline around which mathematical characters are designed. Assigned to math in OpenType and bsln value 4 in TrueType AAT. text-over Corresponds to the metric used as the line-over (https://www.w3.org/TR/css-writing-modes-4/#line-over) edge of an inline (https://www.w3.org/TR/css-display-3/#inline-box) ’s content box (https://www.w3.org/TR/CSS21/box.html#x10) per [CSS2] . text-under Corresponds to the metric used as the line-under (https://www.w3.org/TR/css-writing-modes-4/#line-under) edge of an inline (https://www.w3.org/TR/css-display-3/#inline-box) ’s content box (https://www.w3.org/TR/CSS21/box.html#x10) per [CSS2] . em-over Corresponds to a conceptual ascent normalized to ensure 1em between em-over and em-under . See A.1: Calculating Em-over and Em-under . em-under Corresponds to a conceptual descent normalized to ensure 1em between em-over and em-under . See A.1: Calculating Em-over and Em-under . Note: These metrics are optical design metrics, and therefore do not necessarily correspond exactly to actual glyph outlines. In general, these metrics are taken from the appropriate font, but if they are missing or need to be derived from a box rather than text, they must be synthesized, see § 3.3 Baselines of Glyphs and Boxes and Appendix A: Synthesizing Alignment Metrics . 3.2.1. Ascent and Descent Metrics CSS assumes that every font has font metrics that specify a characteristic height above the baseline—​called the ascent metric —​and a characteristic depth below it—​called the descent metric —​which CSS uses for laying out text and boxes

## Spec Paragraph 2 (tag: `font-metrics:5346d2`)

**Source**: 3.2. Baselines and Metrics (from `css-inline-3.html`)
**Section ID**: `baseline-types`
**Matched keywords**: ascent, descent, baseline, font metric

> Corresponds to the metric used as the line-over (https://www.w3.org/TR/css-writing-modes-4/#line-over) edge of an inline (https://www.w3.org/TR/css-display-3/#inline-box) ’s content box (https://www.w3.org/TR/CSS21/box.html#x10) per [CSS2] . text-under Corresponds to the metric used as the line-under (https://www.w3.org/TR/css-writing-modes-4/#line-under) edge of an inline (https://www.w3.org/TR/css-display-3/#inline-box) ’s content box (https://www.w3.org/TR/CSS21/box.html#x10) per [CSS2] . em-over Corresponds to a conceptual ascent normalized to ensure 1em between em-over and em-under . See A.1: Calculating Em-over and Em-under . em-under Corresponds to a conceptual descent normalized to ensure 1em between em-over and em-under . See A.1: Calculating Em-over and Em-under . Note: These metrics are optical design metrics, and therefore do not necessarily correspond exactly to actual glyph outlines. In general, these metrics are taken from the appropriate font, but if they are missing or need to be derived from a box rather than text, they must be synthesized, see § 3.3 Baselines of Glyphs and Boxes and Appendix A: Synthesizing Alignment Metrics . 3.2.1. Ascent and Descent Metrics CSS assumes that every font has font metrics that specify a characteristic height above the baseline—​called the ascent metric —​and a characteristic depth below it—​called the descent metric —​which CSS uses for laying out text and boxes in an inline formatting context . Note that these are metrics of the font as a whole and need not correspond to the ascender and descender of any individual glyph. Note: It is recommended that implementations that use OpenType or TrueType fonts use the metrics sTypoAscender and sTypoDescender from the font’s OS/2 table (after scaling to the current element’s font size) to find the ascent metric and descent metric for CSS layout. In the absence of these metrics, the "Ascent" and "Descent" metrics from the HHEA table should be used. 3.2.2. Line Gap Metrics Font formats can allow for a font-recommended “line gap” or “external leading” metric. This metric is referred to as the line gap metric ,

## Spec Paragraph 3 (tag: `font-metrics:e16941`)

**Source**: 3.2. Baselines and Metrics (from `css-inline-3.html`)
**Section ID**: `baseline-types`
**Matched keywords**: ascent, descent, baseline, font metric

> Corresponds to a conceptual ascent normalized to ensure 1em between em-over and em-under . See A.1: Calculating Em-over and Em-under . em-under Corresponds to a conceptual descent normalized to ensure 1em between em-over and em-under . See A.1: Calculating Em-over and Em-under . Note: These metrics are optical design metrics, and therefore do not necessarily correspond exactly to actual glyph outlines. In general, these metrics are taken from the appropriate font, but if they are missing or need to be derived from a box rather than text, they must be synthesized, see § 3.3 Baselines of Glyphs and Boxes and Appendix A: Synthesizing Alignment Metrics . 3.2.1. Ascent and Descent Metrics CSS assumes that every font has font metrics that specify a characteristic height above the baseline—​called the ascent metric —​and a characteristic depth below it—​called the descent metric —​which CSS uses for laying out text and boxes in an inline formatting context . Note that these are metrics of the font as a whole and need not correspond to the ascender and descender of any individual glyph. Note: It is recommended that implementations that use OpenType or TrueType fonts use the metrics sTypoAscender and sTypoDescender from the font’s OS/2 table (after scaling to the current element’s font size) to find the ascent metric and descent metric for CSS layout. In the absence of these metrics, the "Ascent" and "Descent" metrics from the HHEA table should be used. 3.2.2. Line Gap Metrics Font formats can allow for a font-recommended “line gap” or “external leading” metric. This metric is referred to as the line gap metric , and may be incorporated into the line box logical height (https://www.w3.org/TR/css-writing-modes-4/#logical-height) calculations when line-height is normal as described in § 5.3 Calculating the Logical Height Contributions (“Layout Bounds”) of Inline Boxes . Note: In OpenType, the line gap metric can be found as sTypoLineGap or hhea.lineGap . UAs must floor the line gap metric at zero. 3.3. Baselines of Glyphs and Boxes Each font, glyph, and inline-level box (https://www.w3.org/TR/css-display-3/#inline-level-box) is assumed to have a baseline coordinate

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

