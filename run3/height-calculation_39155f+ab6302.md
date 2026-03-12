# Spec Paragraph Review: Height Calculation — group 28/30

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Height Calculation** (id: `height-calculation`): Computing heights for different box types

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)
- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `height-calculation:39155f`)

**Source**: 3.2. Baselines and Metrics (from `css-inline-3.html`)
**Section ID**: `baseline-types`
**Matched keywords**: height

> Corresponds to halfway between the alphabetic and x-height baselines. ideographic-over Corresponds to the line-over (https://www.w3.org/TR/css-writing-modes-4/#line-over) design edge of CJK (Han/Hangul/Kana) text. Assigned to idtp in OpenType. ideographic-under Corresponds to the line-under (https://www.w3.org/TR/css-writing-modes-4/#line-under) design edge of CJK (Han/Hangul/Kana) text. Assigned to ideo in OpenType. central Corresponds to the ideographic central baseline, halfway between the ideographic-under and ideographic-over baselines. Assigned to bsln value 1 in TrueType AAT. ideographic-ink-over Corresponds to the line-over (https://www.w3.org/TR/css-writing-modes-4/#line-over) ink edge of CJK (Han/Hangul/Kana) text. Assigned to icft in OpenType. ideographic-ink-under Corresponds to the line-under ink edge of CJK (Han/Hangul/Kana) text. Assigned icfb in OpenType. hanging Corresponds to hanging baseline from which characters in Tibetan and similar unicameral scripts with a strong but not absolute top edge seem to “hang”. Assigned to hang in OpenType and to bsln value 3 in TrueType AAT. math Corresponds to center baseline around which mathematical characters are designed. Assigned to math in OpenType and bsln value 4 in TrueType AAT. text-over Corresponds to the metric used as the line-over (https://www.w3.org/TR/css-writing-modes-4/#line-over) edge of an inline (https://www.w3.org/TR/css-display-3/#inline-box) ’s content box (https://www.w3.org/TR/CSS21/box.html#x10) per [CSS2] . text-under Corresponds to the metric used as the line-under (https://www.w3.org/TR/css-writing-modes-4/#line-under) edge of an inline (https://www.w3.org/TR/css-display-3/#inline-box) ’s content box (https://www.w3.org/TR/CSS21/box.html#x10) per [CSS2] . em-over Corresponds to a conceptual ascent normalized to ensure 1em between em-over and em-under .

## Spec Paragraph 2 (tag: `height-calculation:ab6302`)

**Source**: 3.2. Baselines and Metrics (from `css-inline-3.html`)
**Section ID**: `baseline-types`
**Matched keywords**: height

> Corresponds to the top of capital letters (such as “T”, “Б”, “Σ”) in Latin, Cyrillic, Greek, etc. Calculated using sCapHeight in OpenType. x-height Corresponds to the top of short lowercase letters (such as “m”, “л”, “α”) in Latin, Cyrillic, Greek, etc. Calculated using sxHeight in OpenType. x-middle Corresponds to halfway between the alphabetic and x-height baselines. ideographic-over Corresponds to the line-over (https://www.w3.org/TR/css-writing-modes-4/#line-over) design edge of CJK (Han/Hangul/Kana) text. Assigned to idtp in OpenType. ideographic-under Corresponds to the line-under (https://www.w3.org/TR/css-writing-modes-4/#line-under) design edge of CJK (Han/Hangul/Kana) text. Assigned to ideo in OpenType. central Corresponds to the ideographic central baseline, halfway between the ideographic-under and ideographic-over baselines. Assigned to bsln value 1 in TrueType AAT. ideographic-ink-over Corresponds to the line-over (https://www.w3.org/TR/css-writing-modes-4/#line-over) ink edge of CJK (Han/Hangul/Kana) text. Assigned to icft in OpenType. ideographic-ink-under Corresponds to the line-under ink edge of CJK (Han/Hangul/Kana) text. Assigned icfb in OpenType. hanging Corresponds to hanging baseline from which characters in Tibetan and similar unicameral scripts with a strong but not absolute top edge seem to “hang”. Assigned to hang in OpenType and to bsln value 3 in TrueType AAT. math Corresponds to center baseline around which mathematical characters are designed. Assigned to math in OpenType and bsln value 4 in TrueType AAT. text-over Corresponds to the metric used as the line-over (https://www.w3.org/TR/css-writing-modes-4/#line-over) edge of an inline (https://www.w3.org/TR/css-display-3/#inline-box) ’s content box (https://www.w3.org/TR/CSS21/box.html#x10) per [CSS2] . text-under Corresponds to the metric used as the line-under (https://www.w3.org/TR/css-writing-modes-4/#line-under) edge of an inline (https://www.w3.org/TR/css-display-3/#inline-box) ’s content box (https://www.w3.org/TR/CSS21/box.html#x10) per [CSS2] .

**Full spec**: https://www.w3.org/TR/CSS22/visudet.html#Computing_heights_and_margins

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

