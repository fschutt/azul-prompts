# Spec Paragraph Review: Font Metrics — group 4/46

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Font Metrics** (id: `font-metrics`): Ascender, descender, cap-height, x-height for baseline calculations

## Source Files to Read

- `layout/src/text3/cache.rs` (8678 lines)
- `layout/src/text3/glyphs.rs` (668 lines)

## Spec Paragraph 1 (tag: `font-metrics:506abb`)

**Source**: 5.3. Calculating the Logical Height Contributions (“Layout Bounds”) of Inline Boxes (from `css-inline-3.html`)
**Section ID**: `inline-height`
**Matched keywords**: ascent, descent, baseline, strut, half-leading

> For each glyph (including the “strut”), A represents its ascent above the baseline ; D represents its descent below. Unless line-fit-edge specifies a different metric to use, A refers to the ascent metric (for the given font at its given size) and D to the descent metric , each adjusted to account for the dominant baseline ’s offset from zero. If line-height computes to normal and either line-fit-edge is leading or this is the root inline box , the font’s line gap metric may also be incorporated into A and D by adding half to each side as half-leading .

## Spec Paragraph 2 (tag: `font-metrics:3aa518`)

**Source**: 7.4. Alignment of Initial Letters: the initial-letter-align property (from `css-inline-3.html`)
**Section ID**: `aligning-initial-letter`
**Matched keywords**: ascent, descent, cap-height, baseline, half-leading

> Use the cap-height and alphabetic baselines of the surrounding text to align the initial letter . ideographic Use the ideographic-ink-over and ideographic-ink-under baselines of the surrounding text to align the initial letter . hanging Use the hanging and alphabetic baselines of the surrounding text to align the initial letter . leading Use the over/under half-leading edges (i.e. ascent / descent + half-leading ) of the surrounding text to align the initial letter . Note: This will essentially match the edges of the initial letter to middle of the line gap above/below the first/last impacted lines, which is an effect sometimes used in certain types of Indic typesetting (https://www.w3.org/TR/ilreq/#h_scripts_without_hanging_baseline) [ILREQ] . border-box Use the initial letter box ’s line-under (https://www.w3.org/TR/css-writing-modes-4/#line-under) and line-over (https://www.w3.org/TR/css-writing-modes-4/#line-over) border edges (https://www.w3.org/TR/css-box-3/#border-edge) as the over (https://www.w3.org/TR/css-writing-modes-4/#over) and under (https://www.w3.org/TR/css-writing-modes-4/#under) alignment points, respectively. The vertical writing mode example earlier (in § 7.1 An Introduction to Initial Letters ) could be coded as: span.initial { initial-letter: 2; initial-letter-align: ideographic; } Except when border-box is specified, the alignment points of the initial letter are automatically determined from its contents: If the initial letter is an atomic inline, use its over (https://www.w3.org/TR/css-writing-modes-4/#over) and under (https://www.w3.org/TR/css-writing-modes-4/#under) content-box edges. Else if the initial letter contains any character having the Han, Hangul, Kana, or Yi Unicode script property,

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

