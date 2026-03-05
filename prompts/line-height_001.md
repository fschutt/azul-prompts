# Spec Paragraph Review: Line Height & Vertical Align — paragraph 1/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Line Height & Vertical Align** (id: `line-height`): Leading, half-leading, and vertical alignment

## Source Files to Read

- `layout/src/text3/glyphs.rs` (569 lines)

## Spec Paragraph to Verify

**Source**: 10.7 Minimum and maximum heights : (from `css22-visudet.html`)
**Matched keywords**: line-height, vertical-align, leading, half-leading, baseline, strut, line box height

> In CSS 2.2, the effect of 'min-height' and 'max-height' on tables, inline tables, table cells, table rows, and row groups is undefined. The following algorithm describes how the two properties influence the used value of the 'height' property: The tentative used height is calculated (without 'min-height' and 'max-height' ) following the rules under "Calculating heights and margins" above. If this tentative height is greater than 'max-height' , the rules above are applied again, but this time using the value of 'max-height' as the computed value for 'height' . If the resulting height is smaller than 'min-height' , the rules above are applied again, but this time using the value of 'min-height' as the computed value for 'height' . These steps do not affect the real computed value of 'height' . Consequently, for example, they do not affect margin collapsing, which depends on the computed value. However, for replaced elements with both 'width' and 'height' computed as 'auto', use the algorithm under Minimum and maximum widths above to find the used width and height. Then apply the rules under "Computing heights and margins" above, using the resulting width and height as if they were the computed values. 10.8 Line height calculations : the 'line-height' and 'vertical-align' properties As described in the section on inline formatting contexts , user agents flow inline-level boxes into a vertical stack of line boxes . The height of a line box is determined as follows: The height of each inline-level box in the line box is calculated. For replaced elements, inline-block elements, and inline-table elements, this is the height of their margin box; for inline boxes, this is their 'line-height'. (See "Calculating heights and margins" and the height of inline boxes in "Leading and half-leading" .) The inline-level boxes are aligned vertically according to their 'vertical-align' property. In case they are aligned 'top' or 'bottom', they must be aligned so as to minimize the line box height. If such boxes are tall enough, there are multiple solutions and CSS 2.2 does not define the position of the line box's baseline (i.e., the position of the strut, see below ). The line box height is the distance between the uppermost box top and the lowermost box bottom. (This includes the strut, as explained under 'line-height' below.) Empty inline elements generate empty inline boxes, but these boxes still have margins, padding, borders and a line height, and thus influence these calculations just like elements with content. 10.8.1 Leading and half-leading CSS assumes that every font has font metrics that specify a characteristic height above the baseline and a depth below it. In this section we use A to mean that height (for a given font at a

**Full spec**: https://www.w3.org/TR/CSS22/visudet.html#line-height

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

