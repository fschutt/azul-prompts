# Spec Paragraph Review: White Space Processing — paragraph 7/50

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
**Matched keywords**: white-space, collapsible, phase I, phase II, trimming

> Every collapsible tab is converted to a collapsible space (U+0020). Any collapsible space immediately following another collapsible space —​even one outside the boundary of the inline containing that space , provided both spaces are within the same inline formatting context—​is collapsed to have zero advance width. (It is invisible, but retains its soft wrap opportunity , if any.) If white-space is set to pre , pre-wrap , or break-spaces , any sequence of spaces is treated as a sequence of non-breaking spaces. However, for pre-wrap , a soft wrap opportunity exists at the end of a sequence of spaces and/or tabs , while for break-spaces , a soft wrap opportunity exists after every space and every tab . The following example illustrates the interaction of white-space collapsing and bidirectionality. Consider the following markup fragment, taking special note of spaces (with varied backgrounds and borders for emphasis and identification): <ltr A <rtl B </rtl C</ltr where the <ltr element represents a left-to-right embedding and the <rtl element represents a right-to-left embedding. If the white-space property is set to normal , the white-space processing model will result in the following: The space before the B ( ) will collapse with the space after the A ( ). The space before the C ( ) will collapse with the space after the B ( ). This will leave two spaces , one after the A in the left-to-right embedding level, and one after the B in the right-to-left embedding level. The text will then be ordered according to the Unicode bidirectional algorithm, with the end result being: A BC Note that there will be two spaces between A and B, and none between B and C. This is best avoided by putting spaces outside the element instead of just inside the opening and closing tags and, where practical, by relying on implicit bidirectionality instead of explicit embedding levels. 4.1.2. Phase II: Trimming and Positioning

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

