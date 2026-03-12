# Spec Paragraph Review: Width Calculation — group 1/47

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Width Calculation** (id: `width-calculation`): Computing widths for different box types

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)
- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `width-calculation:c01de8`)

**Source**: 10.3.8 Absolutely positioned, replaced elements (from `css22-visudet.html`)
**Matched keywords**: width, margin-left, margin-right, auto, shrink-to-fit, constraint equation

> In this case, section 10.3.7 applies up through and including the constraint equation, but the rest of section 10.3.7 is replaced by the following rules: The used value of 'width' is determined as for inline replaced elements . If 'margin-left' or 'margin-right' is specified as 'auto' its used value is determined by the rules below. If both 'left' and 'right' have the value 'auto', then if the 'direction' property of the element establishing the static-position containing block is 'ltr', set 'left' to the static position; else if 'direction' is 'rtl', set 'right' to the static position. If 'left' or 'right' are 'auto', replace any 'auto' on 'margin-left' or 'margin-right' with '0'. If at this point both 'margin-left' and 'margin-right' are still 'auto', solve the equation under the extra constraint that the two margins must get equal values, unless this would make them negative, in which case when the direction of the containing block is 'ltr' ('rtl'), set 'margin-left' ( 'margin-right' ) to zero and solve for 'margin-right' ( 'margin-left' ). If at this point there is an 'auto' left, solve the equation for that value. If at this point the values are over-constrained, ignore the value for either 'left' (in case the 'direction' property of the containing block is 'rtl') or 'right' (in case 'direction' is 'ltr') and solve for that value. 10.3.9 'Inline-block', non-replaced elements in normal flow If 'width' is 'auto', the used value is the shrink-to-fit width as for floating elements. A computed value of 'auto' for 'margin-left' or 'margin-right' becomes a used value of '0'. 10.3.10 'Inline-block', replaced elements in normal flow Exactly as inline replaced elements. 10.4 Minimum and maximum widths : 'min-width' and 'max-width' Name: min-width Value: <length> | <percentage> | inherit

## Spec Paragraph 2 (tag: `width-calculation:1661b4`)

**Source**: 10.3.7 Absolutely positioned, non-replaced elements (from `css22-visudet.html`)
**Matched keywords**: width, margin-left, margin-right, auto, shrink-to-fit, constraint equation

> For the purposes of calculating the static position, the containing block of fixed positioned elements is the initial containing block instead of the viewport, and all scrollable boxes should be assumed to be scrolled to their origin. The constraint that determines the used values for these elements is: 'left' + 'margin-left' + 'border-left-width' + 'padding-left' + 'width' + 'padding-right' + 'border-right-width' + 'margin-right' + 'right' = width of containing block If all three of 'left', 'width', and 'right' are 'auto': First set any 'auto' values for 'margin-left' and 'margin-right' to 0. Then, if the 'direction' property of the element establishing the static-position containing block is 'ltr' set 'left' to the static position and apply rule number three below; otherwise, set 'right' to the static position and apply rule number one below. If none of the three is 'auto': If both 'margin-left' and 'margin-right' are 'auto', solve the equation under the extra constraint that the two margins get equal values, unless this would make them negative, in which case when direction of the containing block is 'ltr' ('rtl'), set 'margin-left' ('margin-right') to zero and solve for 'margin-right' ('margin-left'). If one of 'margin-left' or 'margin-right' is 'auto', solve the equation for that value. If the values are over-constrained, ignore the value for 'left' (in case the 'direction' property of the containing block is 'rtl') or 'right' (in case 'direction' is 'ltr') and solve for that value. Otherwise, set 'auto' values for 'margin-left' and 'margin-right' to 0, and pick the one of the following six rules that applies. 'left' and 'width' are 'auto' and 'right' is not 'auto', then the width is shrink-to-fit. Then solve for 'left' 'left' and 'right' are 'auto' and 'width' is not 'auto', then if the 'direction' property of the element establishing the static-position containing block is 'ltr' set 'left' to the static position , otherwise set 'right' to the static position . Then solve for 'left' (if 'direction is 'rtl') or 'right' (if 'direction' is 'ltr'). 'width' and 'right' are 'auto' and 'left' is not 'auto', then the width is shrink-to-fit . Then solve for 'right' 'left' is 'auto', 'width' and 'right' are not 'auto', then solve for 'left' 'width' is 'auto', 'left' and 'right' are not 'auto', then solve for 'width' 'right' is 'auto', 'left' and 'width' are not 'auto', then solve for 'right' Calculation of the shrink-to-fit width is similar to calculating the width of a table cell using the automatic table layout algorithm. Roughly: calculate the preferred width by formatting the content without breaking lines other than where explicit line breaks occur, and also calculate the preferred minimum width, e.g., by trying all possible line breaks. CSS 2.2 does not define the exact algorithm. Thirdly, calculate the available width : this is found by solving for 'width' after setting 'left' (in case 1) or 'right' (in case 3) to 0. Then the shrink-to-fit width is: min(max(preferred minimum width, available width), preferred width). 10.3.8 Absolutely positioned, replaced elements In this case, section 10.3.7 applies up through and including the constraint equation, but the rest of section 10.3.7 is replaced by the following rules: The used value of 'width' is determined as for inline replaced elements . If 'margin-left' or 'margin-right' is specified as 'auto' its used value is determined by the rules below. If both 'left' and 'right' have the value 'auto', then if the 'direction' property of the element establishing the static-position containing block is 'ltr', set 'left' to the static position; else if 'direction' is 'rtl', set 'right' to the static position. If 'left' or

## Spec Paragraph 3 (tag: `width-calculation:0bb038`)

**Source**: 10.3.5 Floating, non-replaced elements (from `css22-visudet.html`)
**Matched keywords**: width, margin-left, margin-right, auto, shrink-to-fit

> Calculation of the shrink-to-fit width is similar to calculating the width of a table cell using the automatic table layout algorithm. Roughly: calculate the preferred width by formatting the content without breaking lines other than where explicit line breaks occur, and also calculate the preferred minimum width, e.g., by trying all possible line breaks. CSS 2.2 does not define the exact algorithm. Thirdly, find the available width : in this case, this is the width of the containing block minus the used values of 'margin-left', 'border-left-width', 'padding-left', 'padding-right', 'border-right-width', 'margin-right', and the widths of any relevant scroll bars.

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

