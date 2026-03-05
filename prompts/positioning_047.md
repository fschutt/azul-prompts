# Spec Paragraph Review: Positioning — paragraph 47/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Positioning** (id: `positioning`): Relative, absolute, fixed positioning

## Source Files to Read

- `layout/src/solver3/fc.rs` (7279 lines)
- `layout/src/solver3/mod.rs` (888 lines)

## Spec Paragraph to Verify

**Source**: 9.8.2 Relative positioning (from `css22-visuren.html`)
**Matched keywords**: position, relative, absolute, offset, top, right, left

> #outer { position: relative; top: -12px; color: red } #inner { position: relative; top: 12px; color: blue } Text flows normally up to the outer element. The outer text is then flowed into its normal flow position and dimensions at the end of line 1. Then, the inline boxes containing the text (distributed over three lines) are shifted as a unit by '-12px' (upwards). The contents of inner , as a child of outer , would normally flow immediately after the words "of outer contents" (on line 1.5). However, the inner contents are themselves offset relative to the outer contents by '12px' (downwards), back to their original position on line 2. Note that the content following outer is not affected by the relative positioning of outer . [D] Note also that had the offset of outer been '-24px', the text of outer and the body text would have overlapped. 9.8.3 Floating a box Now consider the effect of floating the inner element's text to the right by means of the following rules: #outer { color: red } #inner { float: right; width: 130px; color: blue } Text flows normally up to the inner box, which is pulled out of the flow and floated to the right margin (its 'width' has been assigned explicitly). Line boxes to the left of the float are shortened, and the document's remaining text flows into them. [D] To show the effect of the 'clear' property, we add a sibling element to the example: <!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN"> <HTML> <HEAD> <TITLE>Comparison of positioning schemes II</TITLE> </HEAD> <BODY> <P>Beginning of body contents. <SPAN id=outer> Start of outer contents. <SPAN id=inner> Inner contents.</SPAN> <SPAN id=sibling> Sibling contents.</SPAN> End of outer contents.</SPAN> End of body contents. </P> </BODY> </HTML> The following rules: #inner { float: right; width: 130px; color: blue } #sibling { color: red } cause the inner box to float to the right as before and the document's remaining text to flow into the vacated space: [D] However, if the 'clear' property on the sibling element is set to 'right' (i.e., the generated sibling box will not accept a position next to floating boxes to its right), the sibling content begins to flow below the float: #inner { float: right; width: 130px; color: blue } #sibling { clear: right; color: red } [D] 9.8.4 Absolute positioning Finally, we consider the effect of absolute positioning . Consider the following CSS declarations for outer and inner :

**Full spec**: https://www.w3.org/TR/CSS22/visuren.html#positioning-scheme

## Instructions

1. Read the source files above
2. Find the code that implements (or should implement) what this paragraph describes
3. Check:
   - Is the requirement from this paragraph implemented at all?
   - If yes, does the implementation match the spec exactly?
   - Are edge cases from the paragraph handled?
   - Are there TODO/FIXME/HACK comments near the relevant code?

## Response Format

**IMPLEMENTED**: yes | partially | no

**LOCATION**: file:line where this is (or should be) implemented

**VERDICT**: `PASS` | `MINOR_ISSUES` | `NEEDS_CHANGES` | `NOT_IMPLEMENTED`

**DETAILS**: Explain what the code does vs what the paragraph requires.
Quote specific lines. If there are issues, describe the fix.

