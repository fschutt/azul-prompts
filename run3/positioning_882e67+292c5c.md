# Spec Paragraph Review: Positioning — group 12/137

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Positioning** (id: `positioning`): Relative, absolute, fixed positioning

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)
- `layout/src/solver3/mod.rs` (816 lines)

## Spec Paragraph 1 (tag: `positioning:882e67`)

**Source**: 9.8.3 Floating a box (from `css22-visuren.html`)
**Matched keywords**: position, relative, absolute, positioned ancestor, offset

> #inner { float: right; width: 130px; color: blue } #sibling { color: red } cause the inner box to float to the right as before and the document's remaining text to flow into the vacated space: [D] However, if the 'clear' property on the sibling element is set to 'right' (i.e., the generated sibling box will not accept a position next to floating boxes to its right), the sibling content begins to flow below the float: #inner { float: right; width: 130px; color: blue } #sibling { clear: right; color: red } [D] 9.8.4 Absolute positioning Finally, we consider the effect of absolute positioning . Consider the following CSS declarations for outer and inner : #outer { position: absolute; top: 200px; left: 200px; width: 200px; color: red; } #inner { color: blue } which cause the top of the outer box to be positioned with respect to its containing block. The containing block for a positioned box is established by the nearest positioned ancestor (or, if none exists, the initial containing block , as in our example). The top side of the outer box is '200px' below the top of the containing block and the left side is '200px' from the left side. The child box of outer is flowed normally with respect to its parent. [D] The following example shows an absolutely positioned box that is a child of a relatively positioned box. Although the parent outer box is not actually offset, setting its 'position' property to 'relative' means that its box may serve as the containing block for positioned descendants. Since the outer box is an inline box that is split across several lines, the first inline box's top and left edges (depicted by thick dashed lines in the illustration below) serve as references for 'top' and 'left' offsets. #outer { position: relative; color: red } #inner { position: absolute; top: 200px; left: -100px; height: 130px; width: 130px; color: blue; } This results in something like the following: [D] If we do not position the outer box: #outer { color: red } #inner { position: absolute; top: 200px; left: -100px; height: 130px; width: 130px; color: blue; } the containing block for inner becomes the initial containing block (in our example). The following illustration shows where the inner box would end up in this case.

## Spec Paragraph 2 (tag: `positioning:292c5c`)

**Source**: 9.8.3 Floating a box (from `css22-visuren.html`)
**Matched keywords**: position, relative, absolute, positioned ancestor, offset

> #inner { float: right; width: 130px; color: blue } #sibling { clear: right; color: red } [D] 9.8.4 Absolute positioning Finally, we consider the effect of absolute positioning . Consider the following CSS declarations for outer and inner : #outer { position: absolute; top: 200px; left: 200px; width: 200px; color: red; } #inner { color: blue } which cause the top of the outer box to be positioned with respect to its containing block. The containing block for a positioned box is established by the nearest positioned ancestor (or, if none exists, the initial containing block , as in our example). The top side of the outer box is '200px' below the top of the containing block and the left side is '200px' from the left side. The child box of outer is flowed normally with respect to its parent. [D] The following example shows an absolutely positioned box that is a child of a relatively positioned box. Although the parent outer box is not actually offset, setting its 'position' property to 'relative' means that its box may serve as the containing block for positioned descendants. Since the outer box is an inline box that is split across several lines, the first inline box's top and left edges (depicted by thick dashed lines in the illustration below) serve as references for 'top' and 'left' offsets. #outer { position: relative; color: red } #inner { position: absolute; top: 200px; left: -100px; height: 130px; width: 130px; color: blue; } This results in something like the following: [D] If we do not position the outer box: #outer { color: red } #inner { position: absolute; top: 200px; left: -100px; height: 130px; width: 130px; color: blue; } the containing block for inner becomes the initial containing block (in our example). The following illustration shows where the inner box would end up in this case. [D] Relative and absolute positioning may be used to implement change bars, as shown in the following example. The following fragment: <P style="position: relative; margin-right: 10px; left: 10px;"> I used two red hyphens to serve as a change bar. They will "float" to the left of the line containing THIS <SPAN style="position: absolute; top: auto; left: -1em; color: red;">--</SPAN> word.</P> might result in something like: [D]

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

