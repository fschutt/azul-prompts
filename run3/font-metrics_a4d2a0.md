# Spec Paragraph Review: Font Metrics — group 40/46

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Font Metrics** (id: `font-metrics`): Ascender, descender, cap-height, x-height for baseline calculations

## Source Files to Read

- `layout/src/text3/cache.rs` (8678 lines)
- `layout/src/text3/glyphs.rs` (668 lines)

## Spec Paragraph 1 (tag: `font-metrics:a4d2a0`)

**Source**: 3.5.1. (from `css-position-3.html`)
**Section ID**: `resolving-insets`
**Matched keywords**: baseline

> For the rules above, ignore overflow alignment (https://www.w3.org/TR/css-align-3/#overflow-alignment) , and treat normal (https://www.w3.org/TR/css-align-3/#valdef-align-self-normal) as start (https://www.w3.org/TR/css-align-3/#valdef-self-position-start) and any baseline (https://www.w3.org/TR/css-align-3/#baseline-alignment) or stretch (https://www.w3.org/TR/css-align-3/#valdef-align-self-stretch) alignment value as its fallback alignment.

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

