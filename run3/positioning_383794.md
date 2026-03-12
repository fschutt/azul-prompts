# Spec Paragraph Review: Positioning — group 10/137

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Positioning** (id: `positioning`): Relative, absolute, fixed positioning

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)
- `layout/src/solver3/mod.rs` (816 lines)

## Spec Paragraph 1 (tag: `positioning:383794`)

**Source**: 7.4. (from `css-position-3.html`)
**Section ID**: `comp-abspos`
**Matched keywords**: position, relative, absolute, positioned ancestor, offset

> #outer { position : absolute ; top : 200 px ; left : 200 px ; width : 200 px ; color : red ; } #inner { color : blue } which cause the top of the outer box to be positioned with respect to its containing block (https://www.w3.org/TR/css-display-4/#containing-block) . The containing block for a positioned box is established by the nearest positioned ancestor (or, if none exists, the initial containing block , as in our example). The top side of the outer box is 200px below the top of the containing block and the left side is 200px from the left side. The child box of outer is flowed normally with respect to its parent. All of the text within #outer (the "outer" and "inner" text) moves down to an independent box in the lower right corner. The two halves of "body" text flow together. The following example shows an absolutely positioned box that is a child of a relatively positioned box. Although the parent outer box is not actually offset, setting its position property to relative means that its box may serve as the containing block for positioned descendants. Since the outer box is an inline box that is split across several lines, the first inline box’s top and left edges (depicted by thick dashed lines in the illustration below) serve as references for top and left offsets. #outer { position : relative ; color : red } #inner { position : absolute ; top : 200 px ; left : -100 px ; height : 130 px ; width : 130 px ; color : blue ; } This results in something like the following: The "inner" text is positioned in an independent box, relative to the top-left corner of the start of the "outer" text. If we do not position the outer box: #outer { color : red } #inner { position : absolute ; top : 200 px ; left : -100 px ; height : 130 px ; width : 130 px ; color : blue ; } the containing block (https://www.w3.org/TR/css-display-4/#containing-block) for inner becomes the initial containing block (in our example). The following illustration shows where the inner box would end up in this case. Same as before,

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

