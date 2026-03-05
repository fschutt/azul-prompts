# Spec Paragraph Review: Width Calculation — paragraph 1/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Width Calculation** (id: `width-calculation`): Computing widths for different box types

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1730 lines)
- `layout/src/solver3/fc.rs` (7279 lines)

## Spec Paragraph to Verify

**Source**: 10.3.8 Absolutely positioned, replaced elements (from `css22-visudet.html`)
**Matched keywords**: width, margin-left, margin-right, auto, shrink-to-fit, constraint equation

> In this case, section 10.3.7 applies up through and including the constraint equation, but the rest of section 10.3.7 is replaced by the following rules: The used value of 'width' is determined as for inline replaced elements . If 'margin-left' or 'margin-right' is specified as 'auto' its used value is determined by the rules below. If both 'left' and 'right' have the value 'auto', then if the 'direction' property of the element establishing the static-position containing block is 'ltr', set 'left' to the static position; else if 'direction' is 'rtl', set 'right' to the static position. If 'left' or 'right' are 'auto', replace any 'auto' on 'margin-left' or 'margin-right' with '0'. If at this point both 'margin-left' and 'margin-right' are still 'auto', solve the equation under the extra constraint that the two margins must get equal values, unless this would make them negative, in which case when the direction of the containing block is 'ltr' ('rtl'), set 'margin-left' ( 'margin-right' ) to zero and solve for 'margin-right' ( 'margin-left' ). If at this point there is an 'auto' left, solve the equation for that value. If at this point the values are over-constrained, ignore the value for either 'left' (in case the 'direction' property of the containing block is 'rtl') or 'right' (in case 'direction' is 'ltr') and solve for that value. 10.3.9 'Inline-block', non-replaced elements in normal flow If 'width' is 'auto', the used value is the shrink-to-fit width as for floating elements. A computed value of 'auto' for 'margin-left' or 'margin-right' becomes a used value of '0'. 10.3.10 'Inline-block', replaced elements in normal flow Exactly as inline replaced elements. 10.4 Minimum and maximum widths : 'min-width' and 'max-width' Name: min-width Value: <length> | <percentage> | inherit

**Full spec**: https://www.w3.org/TR/CSS22/visudet.html#Computing_widths_and_margins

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

