# Spec Paragraph Review: Positioning — group 101/137

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Positioning** (id: `positioning`): Relative, absolute, fixed positioning

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)
- `layout/src/solver3/mod.rs` (816 lines)

## Spec Paragraph 1 (tag: `positioning:5c81da`)

**Source**: 7.7. Initial Letter Wrapping: the initial-letter-wrap property (from `css-inline-3.html`)
**Section ID**: `initial-letter-wrapping`
**Matched keywords**: position, offset

> p::first-letter { initial-letter: 3; initial-letter-wrap: all; } Text follows shape of initial letter. Each line box should just touch the ink of the letter, with some offset (represented by the shaded box). p::first-letter { initial-letter: 3; initial-letter-wrap: first; } Only the first line is moved up against the ink of the initial letter. p::first-letter { initial-letter: 3; initial-letter-wrap: all; } 7.8. Line Layout An initial letter box is considered in-flow (https://www.w3.org/TR/css-display-3/#in-flow) in its block formatting context (https://www.w3.org/TR/css-display-3/#block-formatting-context) , and is part of the contents of the line box in which it originates (its originating line box ). Aside from the vertical axis (see § 7.6.1 Block-axis Positioning ), its interaction with the rest of the contents of the line is as normal for inline-level content (https://www.w3.org/TR/css-display-3/#inline-level) , except in a few specific details… 7.8.1. Inline Flow Layout: Alignment, Justification, and White Space An initial letter box is handled similar to any other inline-level (https://www.w3.org/TR/css-display-3/#inline-level) content participating in its originating line box , including participation in alignment, justification, and white space processing. However, to ensure consistent alignment of all the impacted lines, collapsible white space (https://www.w3.org/TR/css-text-4/#collapsible-white-space) between a sunken initial and subsequent content on its originating line is collapsed away, and any letter-spacing (https://www.w3.org/TR/CSS21/text.html#propdef-letter-spacing) or justification opportunity (https://www.w3.org/TR/css-text-4/#justification-opportunity) that would normally be introduced by the juxtaposition of the contents of a sunken initial and the subsequent contents of the line is suppressed. (Note that this does not affect word-spacing (https://www.w3.org/TR/CSS21/text.html#propdef-word-spacing) or the justification opportunity introduced by a word separator (https://www.w3.org/TR/css-text-4/#word-separator) because that space is provided by the typographic character unit (https://www.w3.org/TR/css-text-4/#typographic-character-unit) alone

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

