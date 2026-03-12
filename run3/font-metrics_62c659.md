# Spec Paragraph Review: Font Metrics — group 7/46

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Font Metrics** (id: `font-metrics`): Ascender, descender, cap-height, x-height for baseline calculations

## Source Files to Read

- `layout/src/text3/cache.rs` (8678 lines)
- `layout/src/text3/glyphs.rs` (668 lines)

## Spec Paragraph 1 (tag: `font-metrics:62c659`)

**Source**: 10.8.1 Leading and half-leading (from `css22-visudet.html`)
**Matched keywords**: ascent, descent, baseline, strut

> Note. It is recommended that implementations that use OpenType or TrueType fonts use the metrics "sTypoAscender" and "sTypoDescender" from the font's OS/2 table for A and D (after scaling to the current element's font size). In the absence of these metrics, the "Ascent" and "Descent" metrics from the HHEA table should be used. Name: line-height Value: normal | <number> | <length> | <percentage> | inherit Initial: normal Applies to: all elements Inherited: yes Percentages: refer to the font size of the element itself Media: visual Computed value: for <length> and <percentage> the absolute value; otherwise as specified On a block container element whose content is composed of inline-level elements, 'line-height' specifies the minimal height of line boxes within the element. The minimum height consists of a minimum height above the baseline and a minimum depth below it, exactly as if each line box starts with a zero-width inline box with the element's font and line height properties. We call that imaginary box a "strut." (The name is inspired by TeX.). The height and depth of the font above and below the baseline are assumed to be metrics that are contained in the font. (For more details, see CSS level 3.) On a non-replaced inline element, 'line-height' specifies the height that is used in the calculation of the line box height. Values for this property have the following meanings: normal Tells user agents to set the used value to a "reasonable" value based on the font of the element. The value has the same meaning as <number> . We recommend a used value for 'normal' between 1.0 to 1.2. The computed value is 'normal'. <length> The specified length is used in the calculation of the line box height. Negative values are illegal. <number> The used value of the property is this number multiplied by the element's font size. Negative values are illegal. The computed value is the same as the specified value. <percentage> The computed value of the property is this percentage multiplied by the element's computed font size. Negative values are illegal. Example(s): The three rules in the example below have the same resultant line height: div { line-height: 1.2; font-size: 10pt } /* number */ div { line-height: 1.2em; font-size: 10pt } /* length */ div { line-height: 120%; font-size: 10pt } /* percentage */ When an element contains text that is rendered in more than one font, user agents may determine the 'normal' 'line-height' value according to the largest font size. Note. When there is only one value of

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

