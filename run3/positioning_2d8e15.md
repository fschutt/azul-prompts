# Spec Paragraph Review: Positioning — group 62/137

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Positioning** (id: `positioning`): Relative, absolute, fixed positioning

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)
- `layout/src/solver3/mod.rs` (816 lines)

## Spec Paragraph 1 (tag: `positioning:2d8e15`)

**Source**: 7.2. (from `css-position-3.html`)
**Section ID**: `comp-relpos`
**Matched keywords**: position, relative, offset

> #outer { position : relative ; top : -12 px ; color : red } #inner { position : relative ; top : 12 px ; color : blue } Text flows normally up to the outer element. The outer text is then flowed into its normal flow (https://www.w3.org/TR/CSS2/visuren.html#normal-flow) position and dimensions at the end of line 1. Then, the inline boxes containing the text (distributed over three lines) are shifted as a unit by -12px (upwards). The contents of inner , as a child of outer , would normally flow immediately after the words "of outer contents" (on line 1.5). However, the inner contents are themselves offset relative to the outer contents by 12px (downwards), back to their original position on line 2. Note that the content following outer is not affected by the relative positioning of outer . The result is identical to normal flow, except that the "outer" text is shifted 12px upward, without affecting the flow of the "body" or "inner" text. Note also that had the offset of outer been -24px , the text of outer and the body text would have overlapped. 7.3. Floating Example Now consider the effect of floating (https://www.w3.org/TR/CSS2/visuren.html#floats) the inner element’s text to the right by means of the following rules: #outer { color : red } #inner { float : right ; width : 130 px ; color : blue } Text flows normally up to the inner box, which is pulled out of the flow and floated (https://www.w3.org/TR/css-page-floats-3/#float) to the right margin (its width (https://www.w3.org/TR/css-sizing-3/#propdef-width) has been assigned explicitly). Line boxes to the left of the float are shortened, and the document’s remaining text flows into them. The "inner" text lays out in an independent box on the right, causing the remaining "body" and "outer" text to flow around it. To show the effect of the clear (https://www.w3.org/TR/CSS2/visuren.html#propdef-clear) property, we add a sibling element to the example: <!DOCTYPE html < html < head < title Comparison of positioning schemes II </ title < style # inner { float : right ; width : 130 px ; color : blue } # sibling { color : red } </ style </ head < body < p Beginning of p contents. < span id = "outer" Start of outer contents. < span id = "inner" Inner contents. </ span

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

