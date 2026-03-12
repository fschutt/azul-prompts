# Spec Paragraph Review: Min/Max Width & Height — group 1/14

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Min/Max Width & Height** (id: `min-max-sizing`): min-width, max-width, min-height, max-height constraints

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)

## Spec Paragraph 1 (tag: `min-max-sizing:713560`)

**Source**: 10.4 Minimum and maximum widths : (from `css22-visudet.html`)
**Matched keywords**: min-width, max-width, min-height, max-height, constraint, percentage height

> Note: In cases where an explicit width or height is set and the other dimension is auto, applying a minimum or maximum constraint on the auto side can cause an over-constrained situation. The spec is clear in the behavior but it might not be what the author expects. The CSS3 object-fit property can be used to obtain different results in this situation. Constraint Violation Resolved Width Resolved Height none w h w max-width max-width max(max-width * h/w, min-height) w < min-width min-width min(min-width * h/w, max-height) h max-height max(max-height * w/h, min-width) max-height h < min-height min(min-height * w/h, max-width) min-height ( w max-width ) and ( h max-height ), where ( max-width/w &#8804; max-height/h ) max-width max(min-height, max-width * h/w) ( w max-width ) and ( h max-height ), where ( max-width/w max-height/h ) max(min-width, max-height * w/h) max-height ( w < min-width ) and ( h < min-height ), where ( min-width/w &#8804; min-height/h ) min(max-width, min-height * w/h) min-height ( w < min-width ) and ( h < min-height ), where ( min-width/w min-height/h ) min-width min(max-height, min-width * h/w) ( w < min-width ) and ( h max-height ) min-width max-height ( w max-width ) and ( h < min-height ) max-width min-height Then apply the rules under "Calculating widths and margins" above, as if 'width' were computed as this value. 10.5 Content height : the 'height' property Name: height Value: <length> | <percentage> | auto | inherit Initial: auto Applies to: all elements but non-replaced inline elements, table columns, and column groups Inherited: no Percentages: see prose Media: visual Computed value: the percentage or 'auto' (as specified) or the absolute length This property specifies the content height of boxes. This property does not apply to non-replaced inline elements. See the section on computing heights and margins for non-replaced inline elements for the rules used instead. Values have the following meanings: <length> Specifies the height of the content area using a length value. <percentage> Specifies a percentage height. The percentage is calculated with

## Spec Paragraph 2 (tag: `min-max-sizing:73f51a`)

**Source**: 10.4 Minimum and maximum widths : (from `css22-visudet.html`)
**Matched keywords**: min-width, max-width, min-height, max-height, constraint, tentative

> In CSS 2.2, the effect of 'min-width' and 'max-width' on tables, inline tables, table cells, table columns, and column groups is undefined. The following algorithm describes how the two properties influence the used value of the 'width' property: The tentative used width is calculated (without 'min-width' and 'max-width' ) following the rules under "Calculating widths and margins" above. If the tentative used width is greater than 'max-width' , the rules above are applied again, but this time using the computed value of 'max-width' as the computed value for 'width' . If the resulting width is smaller than 'min-width' , the rules above are applied again, but this time using the value of 'min-width' as the computed value for 'width' . These steps do not affect the real computed values of the above properties. However, for replaced elements with an intrinsic ratio and both 'width' and 'height' specified as 'auto', the algorithm is as follows: Select from the table the resolved height and width values for the appropriate constraint violation. Take the max-width and max-height as max(min, max) so that min &#8804; max holds true. In this table w and h stand for the results of the width and height computations ignoring the 'min-width' , 'min-height' , 'max-width' and 'max-height' properties. Normally these are the intrinsic width and height, but they may not be in the case of replaced elements with intrinsic ratios. Note: In cases where an explicit width or height is set and the other dimension is auto, applying a minimum or maximum constraint on the auto side can cause an over-constrained situation. The spec is clear in the behavior but it might not be what the author expects. The CSS3 object-fit property can be used to obtain different results in this situation. Constraint Violation Resolved Width Resolved Height none w h w max-width max-width max(max-width * h/w, min-height) w < min-width min-width min(min-width * h/w, max-height) h max-height max(max-height * w/h, min-width) max-height h < min-height min(min-height * w/h, max-width) min-height ( w max-width ) and ( h max-height ), where ( max-width/w &#8804; max-height/h ) max-width max(min-height, max-width * h/w) ( w max-width ) and ( h max-height ), where ( max-width/w max-height/h ) max(min-width, max-height * w/h) max-height ( w < min-width ) and ( h < min-height ), where ( min-width/w &#8804; min-height/h )

**Full spec**: https://www.w3.org/TR/CSS22/visudet.html#min-max-widths, https://www.w3.org/TR/CSS22/visudet.html#min-max-heights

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

