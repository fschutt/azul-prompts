# Spec Paragraph Review: Width Calculation — group 19/47

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Width Calculation** (id: `width-calculation`): Computing widths for different box types

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)
- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `width-calculation:bf1aa6`)

**Source**: 7.4. (from `css-position-3.html`)
**Section ID**: `comp-abspos`
**Matched keywords**: width, margin-right, auto

> #outer { position : relative ; color : red } #inner { position : absolute ; top : 200 px ; left : -100 px ; height : 130 px ; width : 130 px ; color : blue ; } This results in something like the following: The "inner" text is positioned in an independent box, relative to the top-left corner of the start of the "outer" text. If we do not position the outer box: #outer { color : red } #inner { position : absolute ; top : 200 px ; left : -100 px ; height : 130 px ; width : 130 px ; color : blue ; } the containing block (https://www.w3.org/TR/css-display-4/#containing-block) for inner becomes the initial containing block (in our example). The following illustration shows where the inner box would end up in this case. Same as before, except now the "inner text" is positioned relative to the top-left corner of the page itself. Relative and absolute positioning may be used to implement change bars, as shown in the following example. The following fragment: < p style = "position: relative; margin-right: 10px; left: 10px;" I used two red hyphens to serve as a change bar. They will "float" to the left of the line containing THIS < span style = "position: absolute; top: auto; left: -1em; color: red;" -- </ span word. </ p might result in something like: The two red hyphens, indicating a change, sit in the left margin of the page on the line containing the word "THIS", regardless of what line that ends up being. First, the paragraph (whose containing block (https://www.w3.org/TR/css-display-4/#containing-block) sides are shown in the illustration) is flowed normally. Then it is offset 10px from the left edge of the containing block (thus, a right margin of 10px has been reserved in anticipation of the offset). The two hyphens acting as change bars are taken out of the flow and positioned at the current line (due to 'top: auto'), -1em from the left edge of its containing block (established by the P in its final position). The result is that the change bars seem to "float" to the left of the current line. 8. Acknowledgments This module would not have been possible without input and support from many helpful people. Thanks to Rossen Atanassov, Bert Bos, Oriol Brufau, Tantek Çelik, Arron Eicholz Sylvain Galineau, John Jansen, Chris Jones, Ian Kilpatrick, Anton Prowse. Changes

**Full spec**: https://www.w3.org/TR/CSS22/visudet.html#Computing_widths_and_margins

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

