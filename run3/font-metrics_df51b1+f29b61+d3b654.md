# Spec Paragraph Review: Font Metrics — group 23/46

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Font Metrics** (id: `font-metrics`): Ascender, descender, cap-height, x-height for baseline calculations

## Source Files to Read

- `layout/src/text3/cache.rs` (8678 lines)
- `layout/src/text3/glyphs.rs` (668 lines)

## Spec Paragraph 1 (tag: `font-metrics:df51b1`)

**Source**: 3.2. Baselines and Metrics (from `css-inline-3.html`)
**Section ID**: `baseline-types`
**Matched keywords**: baseline

> CSS uses the following text-based metrics as baselines for inline layout functions such as alignment, box sizing, and initial letter layout.

## Spec Paragraph 2 (tag: `font-metrics:f29b61`)

**Source**: 4. Baseline Alignment (from `css-inline-3.html`)
**Section ID**: `alignment`
**Matched keywords**: baseline

> Note: Baseline alignment always matches corresponding baselines: alphabetic to alphabetic, hanging to hanging, mathematical to mathematical, etc.

## Spec Paragraph 3 (tag: `font-metrics:d3b654`)

**Source**: 6. Trimming Leading Over/Under Text (from `css-inline-3.html`)
**Section ID**: `leading-trim`
**Matched keywords**: baseline

> To center the text visually, it’s necessary to assume the cap height and alphabetic baseline as the top and bottom edges of the text, respectively.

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

