# Spec Paragraph Review: White Space Processing — paragraph 36/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**White Space Processing** (id: `white-space-processing`): Collapsing, trimming, and segment break handling

## Source Files to Read

- `layout/src/solver3/fc.rs` (7279 lines)
- `layout/src/text3/default.rs` (850 lines)

## Spec Paragraph to Verify

**Source**: 4.1.2. Phase II: Trimming and Positioning (from `css-text-3.html`)
**Section ID**: `white-space-phase-2`
**Matched keywords**: white-space, preserved

> p { white-space : pre-wrap ; width : 5 ch ; border : solid 1 px ; font-family : monospace ; text-align : center ; } < p 0 </ p The sample above would be rendered as follows: 0 Since the final space is before a forced line break and does not overflow, it does not hang, and centering works as expected. This example illustrates the difference between hanging spaces at the end of lines without forced breaks, and conditionally hanging them at the end of lines with forced breaks. An underline is added to help visualize the spaces . p { white-space : pre-wrap ; width : 3 ch ; border : solid 1 px ; font-family : monospace ; } < p 0 0 0 0 </ p The sample above would be rendered as follows: 0 0 0 0 If p { text-align : right ; } was added, the result would be as follows: 0 0 0 0 As the preserved spaces at the end of lines without a forced break must hang , they are not considered when placing the rest of the line during text alignment. When aligning towards the end, this means any such spaces will overflow, and will not prevent the rest of the line’s content from being flush with the edge of the line. On the other hand, preserved spaces at the end of a line with a forced break conditionally hang . Since the space at the end of the last line would not overflow in this example, it does not hang and therefore is considered during text alignment. In the following example, there is not enough room on any line to fit the end-of-line spaces, so they hang on all lines: the one on the line without a forced break because it must, as well as the one on the line with a forced break, because it conditionally hangs and overflows. An underline is added to help visualize the spaces. p { white-space : pre-wrap ; width : 3 ch ; border : solid 1 px ; font-family : monospace ; } < p 0 0 0 0 </ p 0 0 0 0

**Full spec**: https://www.w3.org/TR/css-text-3/#white-space-processing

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

