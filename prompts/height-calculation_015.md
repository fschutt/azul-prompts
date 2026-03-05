# Spec Paragraph Review: Height Calculation — paragraph 15/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Height Calculation** (id: `height-calculation`): Computing heights for different box types

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1730 lines)
- `layout/src/solver3/fc.rs` (7279 lines)

## Spec Paragraph to Verify

**Source**: 10.6.4 Absolutely positioned, non-replaced elements (from `css22-visudet.html`)
**Matched keywords**: height, margin-top, margin-bottom

> 'top' and 'height' are 'auto' and 'bottom' is not 'auto', then the height is based on the content per 10.6.7 , set 'auto' values for 'margin-top' and 'margin-bottom' to 0, and solve for 'top' 'top' and 'bottom' are 'auto' and 'height' is not 'auto', then set 'top' to the static position, set 'auto' values for 'margin-top' and 'margin-bottom' to 0, and solve for 'bottom' 'height' and 'bottom' are 'auto' and 'top' is not 'auto', then the height is based on the content per 10.6.7 , set 'auto' values for 'margin-top' and 'margin-bottom' to 0, and solve for 'bottom' 'top' is 'auto', 'height' and 'bottom' are not 'auto', then set 'auto' values for 'margin-top' and 'margin-bottom' to 0, and solve for 'top' 'height' is 'auto', 'top' and 'bottom' are not 'auto', then 'auto' values for 'margin-top' and 'margin-bottom' are set to 0 and solve for 'height' 'bottom' is 'auto', 'top' and 'height' are not 'auto', then set 'auto' values for 'margin-top' and 'margin-bottom' to 0 and solve for 'bottom' 10.6.5 Absolutely positioned, replaced elements This situation is similar to the previous one, except that the element has an intrinsic height. The sequence of substitutions is now: The used value of 'height' is determined as for inline replaced elements . If 'margin-top' or 'margin-bottom' is specified as 'auto' its used value is determined by the rules below. If both 'top' and 'bottom' have the value 'auto', replace 'top' with the element's static position . If 'bottom' is 'auto', replace any 'auto' on 'margin-top' or 'margin-bottom' with '0'. If at this point both 'margin-top' and 'margin-bottom' are still 'auto', solve the equation under the extra constraint that the two margins must get equal values. If at this point there is only one 'auto' left, solve the equation for that value. If at this point the values are over-constrained, ignore the value for 'bottom' and solve for that value. 10.6.6 Complicated cases This section applies to: Block-level, non-replaced elements in normal flow when 'overflow' does not compute to 'visible' (except if the 'overflow' property's value has been propagated to the viewport). 'Inline-block', non-replaced elements. Floating, non-replaced elements. If 'margin-top' , or 'margin-bottom' are 'auto', their used value is 0. If 'height' is 'auto', the height depends on the element's descendants per 10.6.7 . For 'inline-block' elements, the margin box is used when calculating the height of the line box. 10.6.7 'Auto' heights for block formatting context roots In certain cases (see, e.g., sections 10.6.4 and 10.6.6 above), the height of an element that establishes a block formatting context is computed as follows: If it only has inline-level children, the height is the distance between the top of the topmost line box and the bottom of the bottommost line box. If it has block-level children, the height is the distance between the top margin-edge of the topmost block-level child box and the bottom margin-edge of the bottommost block-level child box. Absolutely positioned children are ignored, and relatively positioned boxes are considered without their offset. Note that the child box may be an

**Full spec**: https://www.w3.org/TR/CSS22/visudet.html#Computing_heights_and_margins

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

