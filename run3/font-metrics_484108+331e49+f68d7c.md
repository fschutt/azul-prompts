# Spec Paragraph Review: Font Metrics — group 14/46

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Font Metrics** (id: `font-metrics`): Ascender, descender, cap-height, x-height for baseline calculations

## Source Files to Read

- `layout/src/text3/cache.rs` (8678 lines)
- `layout/src/text3/glyphs.rs` (668 lines)

## Spec Paragraph 1 (tag: `font-metrics:484108`)

**Source**: 4.1. Dominant Baselines: the dominant-baseline property (from `css-inline-3.html`)
**Section ID**: `dominant-baseline-property`
**Matched keywords**: x-height, baseline

> Use the text-under baselines . alphabetic Use the alphabetic baselines . ideographic Use the ideographic-under baselines . middle Use the x-middle baselines ; except under text-orientation: upright (https://www.w3.org/TR/css-writing-modes-4/#propdef-text-orientation) (where the alphabetic and x-height baselines are essentially meaningless) use the central baseline . central Use the central baselines . mathematical Use the math baselines . hanging Use the hanging baselines . text-top Use the text-over baselines . See [CSS-WRITING-MODES-3] for an introduction to dominant baselines. Define behavior for mixed vertical orientations that isn’t nonsensical when specified baseline isn’t central . 4.2. Transverse Box Alignment: the vertical-align property Name: vertical-align Value: (https://www.w3.org/TR/css-values/#value-defs) [ first | (https://www.w3.org/TR/css-values-4/#comb-one) last] || (https://www.w3.org/TR/css-values-4/#comb-any) <'alignment-baseline' || <'baseline-shift' Initial: (https://www.w3.org/TR/css-cascade/#initial-values) baseline Applies to: (https://www.w3.org/TR/css-cascade/#applies-to) see individual properties Inherited: (https://www.w3.org/TR/css-cascade/#inherited-property) no Percentages: (https://www.w3.org/TR/css-values/#percentages) N/A

## Spec Paragraph 2 (tag: `font-metrics:331e49`)

**Source**: 4.1. Dominant Baselines: the dominant-baseline property (from `css-inline-3.html`)
**Section ID**: `dominant-baseline-property`
**Matched keywords**: x-height, baseline

> Equivalent to alphabetic in horizontal writing modes (https://www.w3.org/TR/css-writing-modes-4/#horizontal-writing-mode) and in vertical writing modes (https://www.w3.org/TR/css-writing-modes-4/#vertical-writing-mode) when text-orientation (https://www.w3.org/TR/css-writing-modes-4/#propdef-text-orientation) is sideways (https://www.w3.org/TR/css-writing-modes-4/#valdef-text-orientation-sideways) . Equivalent to central in vertical writing modes when text-orientation is mixed (https://www.w3.org/TR/css-writing-modes-4/#valdef-text-orientation-mixed) or upright (https://www.w3.org/TR/css-writing-modes-4/#valdef-text-orientation-upright) . However, in SVG text, the origin point of glyphs (used for coordinate-based glyph positioning) is always handled as for central in vertical writing modes (https://www.w3.org/TR/css-writing-modes-4/#vertical-writing-mode) . text-bottom Use the text-under baselines . alphabetic Use the alphabetic baselines . ideographic Use the ideographic-under baselines . middle Use the x-middle baselines ; except under text-orientation: upright (https://www.w3.org/TR/css-writing-modes-4/#propdef-text-orientation) (where the alphabetic and x-height baselines are essentially meaningless) use the central baseline . central Use the central baselines . mathematical Use the math baselines . hanging Use the hanging baselines . text-top Use the text-over baselines . See [CSS-WRITING-MODES-3] for an introduction to dominant baselines.

## Spec Paragraph 3 (tag: `font-metrics:f68d7c`)

**Source**: 4.1. Dominant Baselines: the dominant-baseline property (from `css-inline-3.html`)
**Section ID**: `dominant-baseline-property`
**Matched keywords**: x-height, baseline

> Use the x-middle baselines ; except under text-orientation: upright (https://www.w3.org/TR/css-writing-modes-4/#propdef-text-orientation) (where the alphabetic and x-height baselines are essentially meaningless) use the central baseline . central Use the central baselines . mathematical Use the math baselines . hanging Use the hanging baselines . text-top Use the text-over baselines . See [CSS-WRITING-MODES-3] for an introduction to dominant baselines. Define behavior for mixed vertical orientations that isn’t nonsensical when specified baseline isn’t central . 4.2. Transverse Box Alignment: the vertical-align property Name: vertical-align Value: (https://www.w3.org/TR/css-values/#value-defs) [ first | (https://www.w3.org/TR/css-values-4/#comb-one) last] || (https://www.w3.org/TR/css-values-4/#comb-any) <'alignment-baseline' || <'baseline-shift' Initial: (https://www.w3.org/TR/css-cascade/#initial-values) baseline Applies to: (https://www.w3.org/TR/css-cascade/#applies-to) see individual properties Inherited: (https://www.w3.org/TR/css-cascade/#inherited-property) no Percentages: (https://www.w3.org/TR/css-values/#percentages) N/A Computed value: (https://www.w3.org/TR/css-cascade/#computed) see individual properties Animation type: (https://www.w3.org/TR/web-animations/#animation-type) see individual properties Canonical order: (https://www.w3.org/TR/cssom/#serializing-css-values) per grammar This shorthand (https://www.w3.org/TR/css-cascade-5/#shorthand-property) property specifies how an inline-level box is aligned within the line by specifying its alignment baseline type ( alignment-baseline ), baseline alignment preference ( baseline-source ),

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

