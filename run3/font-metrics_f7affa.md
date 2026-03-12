# Spec Paragraph Review: Font Metrics — group 44/46

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Font Metrics** (id: `font-metrics`): Ascender, descender, cap-height, x-height for baseline calculations

## Source Files to Read

- `layout/src/text3/cache.rs` (8678 lines)
- `layout/src/text3/glyphs.rs` (668 lines)

## Spec Paragraph 1 (tag: `font-metrics:f7affa`)

**Source**: 4.1. Dominant Baselines: the dominant-baseline property (from `css-inline-3.html`)
**Section ID**: `dominant-baseline-property`
**Matched keywords**: baseline

> Use the hanging baselines . text-top Use the text-over baselines . See [CSS-WRITING-MODES-3] for an introduction to dominant baselines. Define behavior for mixed vertical orientations that isn’t nonsensical when specified baseline isn’t central . 4.2. Transverse Box Alignment: the vertical-align property Name: vertical-align Value: (https://www.w3.org/TR/css-values/#value-defs) [ first | (https://www.w3.org/TR/css-values-4/#comb-one) last] || (https://www.w3.org/TR/css-values-4/#comb-any) <'alignment-baseline' || <'baseline-shift' Initial: (https://www.w3.org/TR/css-cascade/#initial-values) baseline Applies to: (https://www.w3.org/TR/css-cascade/#applies-to) see individual properties Inherited: (https://www.w3.org/TR/css-cascade/#inherited-property) no Percentages: (https://www.w3.org/TR/css-values/#percentages) N/A Computed value: (https://www.w3.org/TR/css-cascade/#computed) see individual properties Animation type: (https://www.w3.org/TR/web-animations/#animation-type) see individual properties Canonical order: (https://www.w3.org/TR/cssom/#serializing-css-values) per grammar This shorthand (https://www.w3.org/TR/css-cascade-5/#shorthand-property) property specifies how an inline-level box is aligned within the line by specifying its alignment baseline type ( alignment-baseline ), baseline alignment preference ( baseline-source ), and post-alignment shift ( baseline-shift ) in a single declaration. If first or last is specified, it sets baseline-source (which is otherwise reset to auto ). Other values are as for the corresponding longhand properties, see below. Authors should use this shorthand ( vertical-align ) instead of its longhands,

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

