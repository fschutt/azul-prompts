# Spec Paragraph Review: Font Metrics — group 15/46

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Font Metrics** (id: `font-metrics`): Ascender, descender, cap-height, x-height for baseline calculations

## Source Files to Read

- `layout/src/text3/cache.rs` (8678 lines)
- `layout/src/text3/glyphs.rs` (668 lines)

## Spec Paragraph 1 (tag: `font-metrics:af3b19`)

**Source**: 4.2.1. Alignment Baseline Source: the baseline-source longhand (from `css-inline-3.html`)
**Section ID**: `baseline-source`
**Matched keywords**: x-height, baseline

> Specifies last-baseline alignment (https://www.w3.org/TR/css-align-3/#last-baseline-alignment) . See CSS Box Alignment 3 § 9.1 Determining the Baselines of a Box (https://www.w3.org/TR/css-align-3/#baseline-export) for how to find the baselines of boxes other than inline boxes (https://www.w3.org/TR/css-display-3/#inline-box) . 4.2.2. Alignment Baseline Type: the alignment-baseline longhand Name: alignment-baseline Value: (https://www.w3.org/TR/css-values/#value-defs) baseline | (https://www.w3.org/TR/css-values-4/#comb-one) text-bottom | alphabetic | ideographic | middle | central | mathematical | text-top Initial: (https://www.w3.org/TR/css-cascade/#initial-values) baseline Applies to: (https://www.w3.org/TR/css-cascade/#applies-to) inline-level boxes, flex items, grid items, table cells, and SVG text content elements (https://www.w3.org/TR/SVG2/text.html#TermTextContentElement) Inherited: (https://www.w3.org/TR/css-cascade/#inherited-property) no Percentages: (https://www.w3.org/TR/css-values/#percentages) N/A Computed value: (https://www.w3.org/TR/css-cascade/#computed) specified keyword Canonical order: (https://www.w3.org/TR/cssom/#serializing-css-values) per grammar Animation type: (https://www.w3.org/TR/web-animations/#animation-type) discrete This property specifies the box’s alignment baseline : the baseline used to align the box prior to applying its post-alignment shift (if applicable). Values are defined as follows: baseline Use the dominant baseline choice of the parent. text-bottom Use the text-under baseline . alphabetic Use the alphabetic baseline . ideographic Use the ideographic-under baseline . middle In general, use the x-middle baselines ; except under text-orientation: upright (https://www.w3.org/TR/css-writing-modes-4/#propdef-text-orientation) (where the alphabetic and x-height baselines are essentially meaningless)

## Spec Paragraph 2 (tag: `font-metrics:345b6d`)

**Source**: 3.2. Baselines and Metrics (from `css-inline-3.html`)
**Section ID**: `baseline-types`
**Matched keywords**: x-height, baseline

> Corresponds to the top of short lowercase letters (such as “m”, “л”, “α”) in Latin, Cyrillic, Greek, etc. Calculated using sxHeight in OpenType. x-middle Corresponds to halfway between the alphabetic and x-height baselines. ideographic-over Corresponds to the line-over (https://www.w3.org/TR/css-writing-modes-4/#line-over) design edge of CJK (Han/Hangul/Kana) text. Assigned to idtp in OpenType. ideographic-under Corresponds to the line-under (https://www.w3.org/TR/css-writing-modes-4/#line-under) design edge of CJK (Han/Hangul/Kana) text. Assigned to ideo in OpenType. central Corresponds to the ideographic central baseline, halfway between the ideographic-under and ideographic-over baselines. Assigned to bsln value 1 in TrueType AAT. ideographic-ink-over Corresponds to the line-over (https://www.w3.org/TR/css-writing-modes-4/#line-over) ink edge of CJK (Han/Hangul/Kana) text. Assigned to icft in OpenType. ideographic-ink-under Corresponds to the line-under ink edge of CJK (Han/Hangul/Kana) text. Assigned icfb in OpenType. hanging Corresponds to hanging baseline from which characters in Tibetan and similar unicameral scripts with a strong but not absolute top edge seem to “hang”. Assigned to hang in OpenType and to bsln value 3 in TrueType AAT. math Corresponds to center baseline around which mathematical characters are designed. Assigned to math in OpenType and bsln value 4 in TrueType AAT. text-over Corresponds to the metric used as the line-over (https://www.w3.org/TR/css-writing-modes-4/#line-over) edge of an inline (https://www.w3.org/TR/css-display-3/#inline-box) ’s content box (https://www.w3.org/TR/CSS21/box.html#x10) per [CSS2] . text-under Corresponds to the metric used as the line-under (https://www.w3.org/TR/css-writing-modes-4/#line-under) edge of an inline (https://www.w3.org/TR/css-display-3/#inline-box) ’s content box (https://www.w3.org/TR/CSS21/box.html#x10) per [CSS2] . em-over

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

