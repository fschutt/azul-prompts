# Spec Paragraph Review: Box Sizing — group 3/6

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Box Sizing** (id: `box-sizing`): box-sizing: border-box vs content-box width/height interpretation

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)
- `layout/src/solver3/getters.rs` (4632 lines)
- `css/src/props/layout/dimensions.rs` (763 lines)

## Relevant Types

- `css/src/props/layout/dimensions.rs:36` — enum CalcAstItem
- `css/src/props/layout/dimensions.rs:222` — enum LayoutWidth
- `css/src/props/layout/dimensions.rs:294` — enum LayoutHeight
- `css/src/props/layout/dimensions.rs:379` — enum LayoutBoxSizing

## Spec Paragraph 1 (tag: `box-sizing:8a61b3`)

**Source**: 7.4. Alignment of Initial Letters: the initial-letter-align property (from `css-inline-3.html`)
**Section ID**: `aligning-initial-letter`
**Matched keywords**: border-box, content-box

> span.initial { initial-letter: 2; initial-letter-align: ideographic; } Except when border-box is specified, the alignment points of the initial letter are automatically determined from its contents: If the initial letter is an atomic inline, use its over (https://www.w3.org/TR/css-writing-modes-4/#over) and under (https://www.w3.org/TR/css-writing-modes-4/#under) content-box edges. Else if the initial letter contains any character having the Han, Hangul, Kana, or Yi Unicode script property, use the ideographic-ink-over and ideographic-ink-under baselines. Else if the initial letter contains any character having the Han, Hangul, Kana, or Yi Unicode script property, use the hanging and alphabetic baselines. Else use the cap-height and alphabetic baselines. Correct alignment of initial letter in scripts such as Hebrew and Thai is currently not possible because OpenType lacks corresponding metrics. ( Issue 5244 ) Note: The ordering of keywords in this property is fixed in case border-box is expanded to [ border-box | alphabetic | ideographic | hanging ] to allow explicitly specifying the initial letter ’s alignment points. 7.4.1. UA Default Stylesheet for initial-letter-align In order to provide the better behavior by default, UAs must include in their default UA style sheet the following rules: [lang]:lang(zh, ja, ko, ii) { initial-letter-align: ideographic; } [lang]:lang(hi, mr, ne, pi, kok, brx, mai, sd, sa) { initial-letter-align: hanging; } /* Script tags override language tags */ [lang]:lang('*-Latn', '*-Cyrl') { initial-letter-align: alphabetic; } [lang]:lang('*-Hani', '*-Hant', '*-Hans') { initial-letter-align: ideographic; } This only covers the most common cross-linguistic transcription systems. Should we include any other / all script tags in the UA style sheet? 7.5. Initial Letter Layout There are two types of initial letter boxes : those that arise from non-replaced inline boxes (https://www.w3.org/TR/css-display-3/#inline-box) and those that arise from atomic inlines (https://www.w3.org/TR/css-display-3/#atomic-inline) . For the non-atomic inline initial letter ,

**Full spec**: https://www.w3.org/TR/css-sizing-3/#box-sizing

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

