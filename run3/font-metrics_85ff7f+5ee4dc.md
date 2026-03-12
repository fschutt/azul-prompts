# Spec Paragraph Review: Font Metrics — group 21/46

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Font Metrics** (id: `font-metrics`): Ascender, descender, cap-height, x-height for baseline calculations

## Source Files to Read

- `layout/src/text3/cache.rs` (8678 lines)
- `layout/src/text3/glyphs.rs` (668 lines)

## Spec Paragraph 1 (tag: `font-metrics:85ff7f`)

**Source**: 4.2.3.1. Legacy Values for SVG (from `css-inline-3.html`)
**Section ID**: `baseline-shift-svg-legacy`
**Matched keywords**: baseline

> We would prefer to remove the baseline value, and are looking for feedback from SVG user agents as to whether it’s necessary.

## Spec Paragraph 2 (tag: `font-metrics:5ee4dc`)

**Source**: 7.1.1. Drop Initial (from `css-inline-3.html`)
**Section ID**: `drop-initial`
**Matched keywords**: baseline

> In certain Indic scripts, the top alignment point is the hanging baseline, and the bottom alignment point is the text-after-edge.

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

