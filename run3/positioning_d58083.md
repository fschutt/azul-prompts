# Spec Paragraph Review: Positioning — group 132/137

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Positioning** (id: `positioning`): Relative, absolute, fixed positioning

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)
- `layout/src/solver3/mod.rs` (816 lines)

## Spec Paragraph 1 (tag: `positioning:d58083`)

**Source**: 7.4. Alignment of Initial Letters: the initial-letter-align property (from `css-inline-3.html`)
**Section ID**: `aligning-initial-letter`
**Matched keywords**: fixed

> Use the over/under half-leading edges (i.e. ascent / descent + half-leading ) of the surrounding text to align the initial letter . Note: This will essentially match the edges of the initial letter to middle of the line gap above/below the first/last impacted lines, which is an effect sometimes used in certain types of Indic typesetting (https://www.w3.org/TR/ilreq/#h_scripts_without_hanging_baseline) [ILREQ] . border-box Use the initial letter box ’s line-under (https://www.w3.org/TR/css-writing-modes-4/#line-under) and line-over (https://www.w3.org/TR/css-writing-modes-4/#line-over) border edges (https://www.w3.org/TR/css-box-3/#border-edge) as the over (https://www.w3.org/TR/css-writing-modes-4/#over) and under (https://www.w3.org/TR/css-writing-modes-4/#under) alignment points, respectively. The vertical writing mode example earlier (in § 7.1 An Introduction to Initial Letters ) could be coded as: span.initial { initial-letter: 2; initial-letter-align: ideographic; } Except when border-box is specified, the alignment points of the initial letter are automatically determined from its contents: If the initial letter is an atomic inline, use its over (https://www.w3.org/TR/css-writing-modes-4/#over) and under (https://www.w3.org/TR/css-writing-modes-4/#under) content-box edges. Else if the initial letter contains any character having the Han, Hangul, Kana, or Yi Unicode script property, use the ideographic-ink-over and ideographic-ink-under baselines. Else if the initial letter contains any character having the Han, Hangul, Kana, or Yi Unicode script property, use the hanging and alphabetic baselines. Else use the cap-height and alphabetic baselines. Correct alignment of initial letter in scripts such as Hebrew and Thai is currently not possible because OpenType lacks corresponding metrics. ( Issue 5244 ) Note: The ordering of keywords in this property is fixed in case border-box is expanded to [ border-box | alphabetic | ideographic | hanging ] to allow explicitly specifying the initial letter ’s alignment points.

**Full spec**: https://www.w3.org/TR/CSS22/visuren.html#positioning-scheme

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

