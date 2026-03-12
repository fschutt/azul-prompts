# Spec Paragraph Review: Font Metrics — group 2/46

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Font Metrics** (id: `font-metrics`): Ascender, descender, cap-height, x-height for baseline calculations

## Source Files to Read

- `layout/src/text3/cache.rs` (8678 lines)
- `layout/src/text3/glyphs.rs` (668 lines)

## Spec Paragraph 1 (tag: `font-metrics:3f5dc0`)

**Source**: 5.2. Text Edge Metrics: the line-fit-edge property (from `css-inline-3.html`)
**Section ID**: `text-edges`
**Matched keywords**: ascent, descent, cap-height, x-height, baseline, half-leading

> <text-edge = [ text | (https://www.w3.org/TR/css-values-4/#comb-one) ideographic | (https://www.w3.org/TR/css-values-4/#comb-one) ideographic-ink ] | (https://www.w3.org/TR/css-values-4/#comb-one) [ text | (https://www.w3.org/TR/css-values-4/#comb-one) ideographic | (https://www.w3.org/TR/css-values-4/#comb-one) ideographic-ink | (https://www.w3.org/TR/css-values-4/#comb-one) cap | (https://www.w3.org/TR/css-values-4/#comb-one) ex ] [ text | (https://www.w3.org/TR/css-values-4/#comb-one) ideographic | (https://www.w3.org/TR/css-values-4/#comb-one) ideographic-ink | (https://www.w3.org/TR/css-values-4/#comb-one) alphabetic ] The first value specifies the text over (https://www.w3.org/TR/css-writing-modes-4/#over) edge; the second value specifies the text under (https://www.w3.org/TR/css-writing-modes-4/#under) edge. If only one value is specified, both edges are assigned that same keyword if possible; else text is assumed as the missing value. Do we need longhands (https://www.w3.org/TR/css-cascade-5/#longhand) or is this shorthand enough? [Issue #5236] Values have the following meanings: " data-dfn-type="value" data-export id="valdef-line-fit-edge-leading" leading Use the ascent / descent plus any positive half-leading . Margin/padding/border is ignored for the purpose of sizing the line box . " data-dfn-type="value" data-export id="valdef-line-fit-edge-text" text Use the text-over baseline / text-under baseline as the over (https://www.w3.org/TR/css-writing-modes-4/#over) / under (https://www.w3.org/TR/css-writing-modes-4/#under) edge. " data-dfn-type="value" data-export id="valdef-line-fit-edge-cap" cap Use the cap-height baseline as the over (https://www.w3.org/TR/css-writing-modes-4/#over) edge. " data-dfn-type="value" data-export id="valdef-line-fit-edge-ex" ex Use the x-height baseline as the over (https://www.w3.org/TR/css-writing-modes-4/#over) edge. " data-dfn-type="value" data-export id="valdef-line-fit-edge-ideographic" ideographic Use the ideographic-over baseline / ideographic-under baseline as the over (https://www.w3.org/TR/css-writing-modes-4/#over) / under (https://www.w3.org/TR/css-writing-modes-4/#under) edge.

## Spec Paragraph 2 (tag: `font-metrics:7671a7`)

**Source**: A.2: Synthesizing Baselines (and Other Font Metrics) for Text (from `css-inline-3.html`)
**Section ID**: `baseline-synthesis-fonts`
**Matched keywords**: ascent, descent, cap-height, x-height, baseline, font metric

> Certain metrics are typically related, and this relationship can be used to at least heuristically derive the missing metric. If the font format itself does not define any specific calculations, the following rules may be used: The central baseline is defined to be halfway between the ideographic-over and ideographic-under baselines, so any two of these determines the third. The ideographic-over and ideographic-under baselines are typically 1em apart, so if only one of the ideographic-over / ideographic-under / central baselines are provided, this relation can be used to calculate the other two. In CJK fonts the ascent and descent typically match the ideographic-over and ideographic-under baselines, so can be used as a fallback when both are missing. Measure the font Metrics may be derived from the glyph shapes. For example, The center of the minus sign (U+2212) can be taken as the mathematical baseline. The amount by which the lowercase “o” descends below the alphabetic baseline can be subtracted from its highest point to measure the x-height . Measuring the x height. The amount by which the uppercase “O” descends below the alphabetic baseline can be subtracted from its highest point to measure the cap-height. The bounding box of 永 (U+6C38) can be used to find the ideographic character face edges. The top edge of the center of the Hebrew He (U+05D4 “ה”) can be taken as the Hebrew hanging baseline. The top edge of the center of the letter Ka can be taken as the hanging baseline. Which Ka is used should depend on the content language (https://www.w3.org/TR/css-text-4/#content-language) : Language Script Letter Devanagari क U+0915 KA Bengali ক U+0995 Gurmukhi ਕ U+0A15 Tibetan ཀ U+0F40 Pick a default. The hanging baseline is at the top edge of the character ink. Issue: Add more notes here? Somebody sanity-check these heuristics please. Use fallback values The following fallback values are suggested: x-height: .5em; cap-height: .66em; hanging baseline: .6em; A.3: Synthesizing Baselines for Atomic Inlines If an atomic inline (https://www.w3.org/TR/css-display-3/#atomic-inline) (such as an inline-block, inline-table, or replaced element (https://www.w3.org/TR/css-display-3/#replaced-element) )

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

