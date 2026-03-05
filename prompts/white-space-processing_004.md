# Spec Paragraph Review: White Space Processing — paragraph 4/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**White Space Processing** (id: `white-space-processing`): Collapsing, trimming, and segment break handling

## Source Files to Read

- `layout/src/solver3/fc.rs` (7279 lines)
- `layout/src/text3/default.rs` (850 lines)

## Spec Paragraph to Verify

**Source**: 4.1.1. Phase I: Collapsing and Transformation (from `css-text-3.html`)
**Section ID**: `white-space-phase-1`
**Matched keywords**: white-space, collapsible, phase I, phase II, trimming, preserved

> <ltr A <rtl B </rtl C</ltr where the <ltr element represents a left-to-right embedding and the <rtl element represents a right-to-left embedding. If the white-space property is set to normal , the white-space processing model will result in the following: The space before the B ( ) will collapse with the space after the A ( ). The space before the C ( ) will collapse with the space after the B ( ). This will leave two spaces , one after the A in the left-to-right embedding level, and one after the B in the right-to-left embedding level. The text will then be ordered according to the Unicode bidirectional algorithm, with the end result being: A BC Note that there will be two spaces between A and B, and none between B and C. This is best avoided by putting spaces outside the element instead of just inside the opening and closing tags and, where practical, by relying on implicit bidirectionality instead of explicit embedding levels. 4.1.2. Phase II: Trimming and Positioning Then, the entire block is rendered. Inlines are laid out, taking bidi reordering into account, and wrapping as specified by the white-space property. As each line is laid out, A sequence of collapsible spaces at the beginning of a line is removed. If the tab size is zero, preserved tabs are not rendered. Otherwise, each preserved tab is rendered as a horizontal shift that lines up the start edge of the next glyph with the next tab stop . If this distance is less than 0.5ch , then the subsequent tab stop is used instead. Tab stops occur at points that are multiples of the tab size from the starting content edge of the preserved tab ’s nearest block container ancestor. The tab size is given by the tab-size property. Note: See the Unicode rules on how tabulation (U+0009) interacts with bidi . [UAX9] A sequence of collapsible spaces at the end of a line is removed,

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

