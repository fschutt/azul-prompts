# Spec Paragraph Review: Font Metrics — group 10/46

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Font Metrics** (id: `font-metrics`): Ascender, descender, cap-height, x-height for baseline calculations

## Source Files to Read

- `layout/src/text3/cache.rs` (8678 lines)
- `layout/src/text3/glyphs.rs` (668 lines)

## Spec Paragraph 1 (tag: `font-metrics:6476dd`)

**Source**: A.2: Synthesizing Baselines (and Other Font Metrics) for Text (from `css-inline-3.html`)
**Section ID**: `baseline-synthesis-fonts`
**Matched keywords**: cap-height, x-height, baseline

> The following fallback values are suggested: x-height: .5em; cap-height: .66em; hanging baseline: .6em; A.3: Synthesizing Baselines for Atomic Inlines If an atomic inline (https://www.w3.org/TR/css-display-3/#atomic-inline) (such as an inline-block, inline-table, or replaced element (https://www.w3.org/TR/css-display-3/#replaced-element) ) does not have a content-derived baseline set in the inline axis (https://www.w3.org/TR/css-writing-modes-4/#inline-axis) of the inline formatting context in which it participates, then the UA must synthesize its baselines as follows in order to align it. These baselines are assumed to be at its line-under (https://www.w3.org/TR/css-writing-modes-4/#line-under) margin edge (https://www.w3.org/TR/css-box-3/#margin-edge) : text-under baseline ideographic-under baseline ideographic-ink-under baseline alphabetic baseline These baselines are assumed to be halfway between its line-under (https://www.w3.org/TR/css-writing-modes-4/#line-under) and line-over (https://www.w3.org/TR/css-writing-modes-4/#line-over) margin edges (https://www.w3.org/TR/css-box-3/#margin-edge) : central baseline math baseline x-middle baseline These baselines are assumed to be at its line-over (https://www.w3.org/TR/css-writing-modes-4/#line-over) margin edge (https://www.w3.org/TR/css-box-3/#margin-edge) : text-over baseline ideographic-over baseline ideographic-ink-over baseline cap-height baseline hanging baseline x-height baseline Note: Authors can use margins (positive or negative) to adjust the alignment of replaced content within a line. In this example, the author is using a set of images to display characters that don’t exist. img[src^="/text/"] { height: 1em; /* Size to match adjacent text */ margin-bottom: -0.2em; /* Baseline at 20% above bottom */ } ... <p This is some text with words written in an unencoded script: <img src="/text/ch3439.png" alt="..." <img src="/text/ch3440.png" alt="..." <img src="/text/ch3442.png" alt="..."

## Spec Paragraph 2 (tag: `font-metrics:a78e80`)

**Source**: 3.2. Baselines and Metrics (from `css-inline-3.html`)
**Section ID**: `baseline-types`
**Matched keywords**: cap-height, x-height, baseline

> Used in writing Latin, Cyrillic, Greek, and many other scripts, corresponds to the bottom of most, but not all, their characters, (such as “m”, “Ш”, “Δ”). Often represented as zero in font design coordinate systems; assigned to romn in OpenType and to bsln value zero in TrueType AAT. cap-height Corresponds to the top of capital letters (such as “T”, “Б”, “Σ”) in Latin, Cyrillic, Greek, etc. Calculated using sCapHeight in OpenType. x-height Corresponds to the top of short lowercase letters (such as “m”, “л”, “α”) in Latin, Cyrillic, Greek, etc. Calculated using sxHeight in OpenType. x-middle Corresponds to halfway between the alphabetic and x-height baselines. ideographic-over Corresponds to the line-over (https://www.w3.org/TR/css-writing-modes-4/#line-over) design edge of CJK (Han/Hangul/Kana) text. Assigned to idtp in OpenType. ideographic-under Corresponds to the line-under (https://www.w3.org/TR/css-writing-modes-4/#line-under) design edge of CJK (Han/Hangul/Kana) text. Assigned to ideo in OpenType. central Corresponds to the ideographic central baseline, halfway between the ideographic-under and ideographic-over baselines. Assigned to bsln value 1 in TrueType AAT. ideographic-ink-over Corresponds to the line-over (https://www.w3.org/TR/css-writing-modes-4/#line-over) ink edge of CJK (Han/Hangul/Kana) text. Assigned to icft in OpenType. ideographic-ink-under Corresponds to the line-under ink edge of CJK (Han/Hangul/Kana) text. Assigned icfb in OpenType. hanging Corresponds to hanging baseline from which characters in Tibetan and similar unicameral scripts with a strong but not absolute top edge seem to “hang”. Assigned to hang in OpenType and to bsln value 3 in TrueType AAT. math Corresponds to center baseline around which mathematical characters are designed. Assigned to math in OpenType and bsln value 4 in TrueType AAT. text-over Corresponds to the metric used as the line-over (https://www.w3.org/TR/css-writing-modes-4/#line-over) edge of an inline (https://www.w3.org/TR/css-display-3/#inline-box) ’s content box (https://www.w3.org/TR/CSS21/box.html#x10) per [CSS2] .

## Spec Paragraph 3 (tag: `font-metrics:059b48`)

**Source**: A.2: Synthesizing Baselines (and Other Font Metrics) for Text (from `css-inline-3.html`)
**Section ID**: `baseline-synthesis-fonts`
**Matched keywords**: cap-height, x-height, baseline

> Metrics may be derived from the glyph shapes. For example, The center of the minus sign (U+2212) can be taken as the mathematical baseline. The amount by which the lowercase “o” descends below the alphabetic baseline can be subtracted from its highest point to measure the x-height . Measuring the x height. The amount by which the uppercase “O” descends below the alphabetic baseline can be subtracted from its highest point to measure the cap-height. The bounding box of 永 (U+6C38) can be used to find the ideographic character face edges. The top edge of the center of the Hebrew He (U+05D4 “ה”) can be taken as the Hebrew hanging baseline. The top edge of the center of the letter Ka can be taken as the hanging baseline. Which Ka is used should depend on the content language (https://www.w3.org/TR/css-text-4/#content-language) : Language Script Letter Devanagari क U+0915 KA Bengali ক U+0995 Gurmukhi ਕ U+0A15 Tibetan ཀ U+0F40 Pick a default. The hanging baseline is at the top edge of the character ink. Issue: Add more notes here? Somebody sanity-check these heuristics please. Use fallback values The following fallback values are suggested: x-height: .5em; cap-height: .66em; hanging baseline: .6em; A.3: Synthesizing Baselines for Atomic Inlines If an atomic inline (https://www.w3.org/TR/css-display-3/#atomic-inline) (such as an inline-block, inline-table, or replaced element (https://www.w3.org/TR/css-display-3/#replaced-element) ) does not have a content-derived baseline set in the inline axis (https://www.w3.org/TR/css-writing-modes-4/#inline-axis) of the inline formatting context in which it participates, then the UA must synthesize its baselines as follows in order to align it. These baselines are assumed to be at its line-under (https://www.w3.org/TR/css-writing-modes-4/#line-under) margin edge (https://www.w3.org/TR/css-box-3/#margin-edge) : text-under baseline ideographic-under baseline ideographic-ink-under baseline alphabetic baseline These baselines are assumed to be halfway between its line-under (https://www.w3.org/TR/css-writing-modes-4/#line-under) and line-over (https://www.w3.org/TR/css-writing-modes-4/#line-over) margin edges (https://www.w3.org/TR/css-box-3/#margin-edge) :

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

