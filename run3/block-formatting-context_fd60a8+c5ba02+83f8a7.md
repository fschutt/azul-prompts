# Spec Paragraph Review: Block Formatting Context — group 7/69

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Block Formatting Context** (id: `block-formatting-context`): BFC establishment and block layout

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `block-formatting-context:fd60a8`)

**Source**: 7.7. Initial Letter Wrapping: the initial-letter-wrap property (from `css-inline-3.html`)
**Section ID**: `initial-letter-wrapping`
**Matched keywords**: block formatting context, vertical

> h1 + p:first-letter { initial-letter: 3; /* 3-line drop-cap */ initial-letter-wrap: first; margin-right: 0.1em; } @supports (not (initial-letter-wrap: first)) { /* Classes auto-generated on paragraphs to match first letter. */ p.A:first-letter { initial-letter-wrap: -40%; /* Start of glyph outline, assuming correct font. */ } } These values and related annoyance is likely unnecessary if someone submits a patch to Blink to support first . Edit figure to show how auto behaves in varying contexts p::first-letter { initial-letter: 3; initial-letter-wrap: none; } Ordinary initial letter with no wrapping. p::first-letter { initial-letter: 3; initial-letter-wrap: all; } Text follows shape of initial letter. Each line box should just touch the ink of the letter, with some offset (represented by the shaded box). p::first-letter { initial-letter: 3; initial-letter-wrap: first; } Only the first line is moved up against the ink of the initial letter. p::first-letter { initial-letter: 3; initial-letter-wrap: all; } 7.8. Line Layout An initial letter box is considered in-flow (https://www.w3.org/TR/css-display-3/#in-flow) in its block formatting context (https://www.w3.org/TR/css-display-3/#block-formatting-context) , and is part of the contents of the line box in which it originates (its originating line box ). Aside from the vertical axis (see § 7.6.1 Block-axis Positioning ), its interaction with the rest of the contents of the line is as normal for inline-level content (https://www.w3.org/TR/css-display-3/#inline-level) , except in a few specific details… 7.8.1. Inline Flow Layout: Alignment, Justification, and White Space An initial letter box is handled similar to any other inline-level (https://www.w3.org/TR/css-display-3/#inline-level) content participating in its originating line box , including participation in alignment, justification, and white space processing. However, to ensure consistent alignment of all the impacted lines, collapsible white space (https://www.w3.org/TR/css-text-4/#collapsible-white-space) between a sunken initial and subsequent content on its originating line is collapsed away,

## Spec Paragraph 2 (tag: `block-formatting-context:c5ba02`)

**Source**: 7.7. Initial Letter Wrapping: the initial-letter-wrap property (from `css-inline-3.html`)
**Section ID**: `initial-letter-wrapping`
**Matched keywords**: block formatting context, vertical

> p::first-letter { initial-letter: 3; initial-letter-wrap: all; } 7.8. Line Layout An initial letter box is considered in-flow (https://www.w3.org/TR/css-display-3/#in-flow) in its block formatting context (https://www.w3.org/TR/css-display-3/#block-formatting-context) , and is part of the contents of the line box in which it originates (its originating line box ). Aside from the vertical axis (see § 7.6.1 Block-axis Positioning ), its interaction with the rest of the contents of the line is as normal for inline-level content (https://www.w3.org/TR/css-display-3/#inline-level) , except in a few specific details… 7.8.1. Inline Flow Layout: Alignment, Justification, and White Space An initial letter box is handled similar to any other inline-level (https://www.w3.org/TR/css-display-3/#inline-level) content participating in its originating line box , including participation in alignment, justification, and white space processing. However, to ensure consistent alignment of all the impacted lines, collapsible white space (https://www.w3.org/TR/css-text-4/#collapsible-white-space) between a sunken initial and subsequent content on its originating line is collapsed away, and any letter-spacing (https://www.w3.org/TR/CSS21/text.html#propdef-letter-spacing) or justification opportunity (https://www.w3.org/TR/css-text-4/#justification-opportunity) that would normally be introduced by the juxtaposition of the contents of a sunken initial and the subsequent contents of the line is suppressed. (Note that this does not affect word-spacing (https://www.w3.org/TR/CSS21/text.html#propdef-word-spacing) or the justification opportunity introduced by a word separator (https://www.w3.org/TR/css-text-4/#word-separator) because that space is provided by the typographic character unit (https://www.w3.org/TR/css-text-4/#typographic-character-unit) alone and not by its juxtaposition with an adjacent character.) 7.8.2. Edge Effects: Indentation and Hanging Punctuation text-indent (https://www.w3.org/TR/CSS21/text.html#propdef-text-indent) and hanging-punctuation (https://www.w3.org/TR/css-text-4/#propdef-hanging-punctuation) apply to an initial letter ’s originating line box as usual,

## Spec Paragraph 3 (tag: `block-formatting-context:83f8a7`)

**Source**: 7.7. Initial Letter Wrapping: the initial-letter-wrap property (from `css-inline-3.html`)
**Section ID**: `initial-letter-wrapping`
**Matched keywords**: block formatting context, vertical

> p::first-letter { initial-letter: 3; initial-letter-wrap: none; } Ordinary initial letter with no wrapping. p::first-letter { initial-letter: 3; initial-letter-wrap: all; } Text follows shape of initial letter. Each line box should just touch the ink of the letter, with some offset (represented by the shaded box). p::first-letter { initial-letter: 3; initial-letter-wrap: first; } Only the first line is moved up against the ink of the initial letter. p::first-letter { initial-letter: 3; initial-letter-wrap: all; } 7.8. Line Layout An initial letter box is considered in-flow (https://www.w3.org/TR/css-display-3/#in-flow) in its block formatting context (https://www.w3.org/TR/css-display-3/#block-formatting-context) , and is part of the contents of the line box in which it originates (its originating line box ). Aside from the vertical axis (see § 7.6.1 Block-axis Positioning ), its interaction with the rest of the contents of the line is as normal for inline-level content (https://www.w3.org/TR/css-display-3/#inline-level) , except in a few specific details… 7.8.1. Inline Flow Layout: Alignment, Justification, and White Space An initial letter box is handled similar to any other inline-level (https://www.w3.org/TR/css-display-3/#inline-level) content participating in its originating line box , including participation in alignment, justification, and white space processing. However, to ensure consistent alignment of all the impacted lines, collapsible white space (https://www.w3.org/TR/css-text-4/#collapsible-white-space) between a sunken initial and subsequent content on its originating line is collapsed away, and any letter-spacing (https://www.w3.org/TR/CSS21/text.html#propdef-letter-spacing) or justification opportunity (https://www.w3.org/TR/css-text-4/#justification-opportunity) that would normally be introduced by the juxtaposition of the contents of a sunken initial and the subsequent contents of the line is suppressed. (Note that this does not affect word-spacing (https://www.w3.org/TR/CSS21/text.html#propdef-word-spacing) or the justification opportunity introduced by a word separator (https://www.w3.org/TR/css-text-4/#word-separator) because that space is provided by the typographic character unit (https://www.w3.org/TR/css-text-4/#typographic-character-unit) alone

**Full spec**: https://www.w3.org/TR/CSS22/visuren.html#block-formatting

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

