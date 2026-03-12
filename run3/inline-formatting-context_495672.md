# Spec Paragraph Review: Inline Formatting Context — group 14/52

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Inline Formatting Context** (id: `inline-formatting-context`): IFC establishment and inline layout

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `inline-formatting-context:495672`)

**Source**: 4.2.3. Post-Alignment Shift: the baseline-shift longhand (from `css-inline-3.html`)
**Section ID**: `baseline-shift-property`
**Matched keywords**: line box, vertical-align, baseline

> Align the line-over (https://www.w3.org/TR/css-writing-modes-4/#line-over) edge of the aligned subtree with the line-over edge of the line box . center Align the center of the aligned subtree with the center of the line box . bottom Align the line-under (https://www.w3.org/TR/css-writing-modes-4/#line-under) edge of the aligned subtree with the line-under edge of the line box . The aligned subtree of an inline box (https://www.w3.org/TR/css-display-3/#inline-box) contains the layout bounds of that box and the aligned subtrees of all child inline boxes whose computed alignment-baseline value is not itself a line-relative shift value . The line-over (https://www.w3.org/TR/css-writing-modes-4/#line-over) edge of the aligned subtree is the highest over (https://www.w3.org/TR/css-writing-modes-4/#over) edge of the layout bounds in the subtree, and the line-under (https://www.w3.org/TR/css-writing-modes-4/#line-under) edge is analogously the lowest. The line-relative shift values don’t fit perfectly in the dichotomy between alignment-baseline and baseline-shift . There’s decent arguments for either option. They’re currently drafted here, but if there’s a strong argument to move them, please file an issue for consideration. 4.2.3.1. Legacy Values for SVG User agents may additionally support the keyword baseline as computing to 0 if is necessary for them to support legacy SVG content. This value is not allowed in the vertical-align shorthand. We would prefer to remove the baseline value, and are looking for feedback from SVG user agents as to whether it’s necessary. 5. Logical Heights and Inter-line Spacing

**Full spec**: https://www.w3.org/TR/CSS22/visuren.html#inline-formatting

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

