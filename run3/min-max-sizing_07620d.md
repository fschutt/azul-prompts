# Spec Paragraph Review: Min/Max Width & Height — group 3/14

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Min/Max Width & Height** (id: `min-max-sizing`): min-width, max-width, min-height, max-height constraints

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)

## Spec Paragraph 1 (tag: `min-max-sizing:07620d`)

**Source**: 10.4 Minimum and maximum widths : (from `css22-visudet.html`)
**Matched keywords**: min-width, max-width, min-height, max-height, constraint

> Select from the table the resolved height and width values for the appropriate constraint violation. Take the max-width and max-height as max(min, max) so that min &#8804; max holds true. In this table w and h stand for the results of the width and height computations ignoring the 'min-width' , 'min-height' , 'max-width' and 'max-height' properties. Normally these are the intrinsic width and height, but they may not be in the case of replaced elements with intrinsic ratios. Note: In cases where an explicit width or height is set and the other dimension is auto, applying a minimum or maximum constraint on the auto side can cause an over-constrained situation. The spec is clear in the behavior but it might not be what the author expects. The CSS3 object-fit property can be used to obtain different results in this situation. Constraint Violation Resolved Width Resolved Height none w h w max-width max-width max(max-width * h/w, min-height) w < min-width min-width min(min-width * h/w, max-height) h max-height max(max-height * w/h, min-width) max-height h < min-height min(min-height * w/h, max-width) min-height ( w max-width ) and ( h max-height ), where ( max-width/w &#8804; max-height/h ) max-width max(min-height, max-width * h/w) ( w max-width ) and ( h max-height ), where ( max-width/w max-height/h ) max(min-width, max-height * w/h) max-height ( w < min-width ) and ( h < min-height ), where ( min-width/w &#8804; min-height/h ) min(max-width, min-height * w/h) min-height ( w < min-width ) and ( h < min-height ), where ( min-width/w min-height/h ) min-width min(max-height, min-width * h/w) ( w < min-width ) and ( h max-height ) min-width max-height ( w max-width ) and ( h < min-height ) max-width min-height Then apply the rules under "Calculating widths and margins" above, as if 'width' were computed as this value. 10.5 Content height : the 'height' property Name: height Value: <length> | <percentage> | auto | inherit Initial: auto Applies to: all elements but non-replaced inline elements, table columns, and column groups Inherited: no Percentages: see prose Media: visual Computed value: the percentage or 'auto' (as specified) or the absolute length This property specifies the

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

