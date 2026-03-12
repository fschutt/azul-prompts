# Spec Paragraph Review: Font Metrics — group 28/46

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Font Metrics** (id: `font-metrics`): Ascender, descender, cap-height, x-height for baseline calculations

## Source Files to Read

- `layout/src/text3/cache.rs` (8678 lines)
- `layout/src/text3/glyphs.rs` (668 lines)

## Spec Paragraph 1 (tag: `font-metrics:f2cd75`)

**Source**: A.1: Calculating Em-over and Em-under (from `css-inline-3.html`)
**Section ID**: `baseline-synthesis-em`
**Matched keywords**: baseline

> Note: The em-over and em-under baselines are not used by CSS. Their definitions are included in this module for consistency with the other metrics used by Canvas TextMetrics API .

## Spec Paragraph 2 (tag: `font-metrics:e61649`)

**Source**: 7.1.2. Sunken Initial Letters (from `css-inline-3.html`)
**Section ID**: `sunk-initial`
**Matched keywords**: baseline

> Some styles of drop initials do not align with the first line of text. A sunken initial (or “sunken cap”) both sinks below the first baseline, and extends above the first line of text.

## Spec Paragraph 3 (tag: `font-metrics:95152b`)

**Source**: 4. Baseline Alignment (from `css-inline-3.html`)
**Section ID**: `alignment`
**Matched keywords**: baseline

> The baseline sets of the parent ( .outer ) and the child ( .inner ) will not match up due to the font size difference. The child box is aligned to its parent by matching up their alphabetic baselines .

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

