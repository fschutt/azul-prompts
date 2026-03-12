# Spec Paragraph Review: Font Metrics — group 5/46

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Font Metrics** (id: `font-metrics`): Ascender, descender, cap-height, x-height for baseline calculations

## Source Files to Read

- `layout/src/text3/cache.rs` (8678 lines)
- `layout/src/text3/glyphs.rs` (668 lines)

## Spec Paragraph 1 (tag: `font-metrics:618776`)

**Source**: 5.2. Text Edge Metrics: the line-fit-edge property (from `css-inline-3.html`)
**Section ID**: `text-edges`
**Matched keywords**: ascent, descent, cap-height, x-height, baseline

> Use the text-over baseline / text-under baseline as the over (https://www.w3.org/TR/css-writing-modes-4/#over) / under (https://www.w3.org/TR/css-writing-modes-4/#under) edge. " data-dfn-type="value" data-export id="valdef-line-fit-edge-cap" cap Use the cap-height baseline as the over (https://www.w3.org/TR/css-writing-modes-4/#over) edge. " data-dfn-type="value" data-export id="valdef-line-fit-edge-ex" ex Use the x-height baseline as the over (https://www.w3.org/TR/css-writing-modes-4/#over) edge. " data-dfn-type="value" data-export id="valdef-line-fit-edge-ideographic" ideographic Use the ideographic-over baseline / ideographic-under baseline as the over (https://www.w3.org/TR/css-writing-modes-4/#over) / under (https://www.w3.org/TR/css-writing-modes-4/#under) edge. " data-dfn-type="value" data-export id="valdef-line-fit-edge-ideographic-ink" ideographic-ink Use the ideographic-ink-over baseline / ideographic-ink-under baseline as the over (https://www.w3.org/TR/css-writing-modes-4/#over) / under (https://www.w3.org/TR/css-writing-modes-4/#under) edge. " data-dfn-type="value" data-export id="valdef-line-fit-edge-alphabetic" alphabetic Use the alphabetic baseline as the under (https://www.w3.org/TR/css-writing-modes-4/#under) edge. Is text a reasonable name for the ascent/descent metrics, or can we think of something better? Ditto leading as a keyword. [Issue #8067] Unless line-fit-edge is leading —​in which case the box’s own line-height is used to add spacing—​the box’s margin, padding, and border also contribute to the layout bounds . Note: The leading and text values rely on the font ascent and descent to make sure the text fits. Other values are more likely to result in overlap or overflow caused by ascents above the specified metrics (such as for diacritics), so authors using these values need to be careful

## Spec Paragraph 2 (tag: `font-metrics:9c2ca5`)

**Source**: 3.2.1. Ascent and Descent Metrics (from `css-inline-3.html`)
**Section ID**: `ascent-descent`
**Matched keywords**: ascent, descent, baseline, font metric

> CSS assumes that every font has font metrics that specify a characteristic height above the baseline—​called the ascent metric —​and a characteristic depth below it—​called the descent metric —​which CSS uses for laying out text and boxes in an inline formatting context . Note that these are metrics of the font as a whole and need not correspond to the ascender and descender of any individual glyph.

## Spec Paragraph 3 (tag: `font-metrics:790fd2`)

**Source**: 5.3. Calculating the Logical Height Contributions (“Layout Bounds”) of Inline Boxes (from `css-inline-3.html`)
**Section ID**: `inline-height`
**Matched keywords**: ascent, descent, baseline, half-leading

> When its computed line-height is not normal , its layout bounds are derived solely from metrics of its first available font (https://www.w3.org/TR/css-fonts-4/#first-available-font) (ignoring glyphs from other fonts), and leading is used to adjust the effective A and D to add up to the used line-height . Calculate the leading L as L = line-height - ( A + D ). Half the leading (its half-leading ) is added above A of the first available font, and the other half below D of the first available font, giving an effective ascent above the baseline of A′ = A + L /2, and an effective descent of D′ = D + L /2. However, if line-fit-edge is not leading and this is not the root inline box , if the half-leading is positive, treat it as zero. The layout bounds exactly encloses this effective A′ and D′ .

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

