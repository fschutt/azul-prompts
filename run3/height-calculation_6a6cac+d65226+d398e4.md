# Spec Paragraph Review: Height Calculation — group 1/30

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Height Calculation** (id: `height-calculation`): Computing heights for different box types

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)
- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `height-calculation:6a6cac`)

**Source**: 10.4 Minimum and maximum widths : (from `css22-visudet.html`)
**Matched keywords**: height, margin-top, margin-bottom, content height

> Then apply the rules under "Calculating widths and margins" above, as if 'width' were computed as this value. 10.5 Content height : the 'height' property Name: height Value: <length> | <percentage> | auto | inherit Initial: auto Applies to: all elements but non-replaced inline elements, table columns, and column groups Inherited: no Percentages: see prose Media: visual Computed value: the percentage or 'auto' (as specified) or the absolute length This property specifies the content height of boxes. This property does not apply to non-replaced inline elements. See the section on computing heights and margins for non-replaced inline elements for the rules used instead. Values have the following meanings: <length> Specifies the height of the content area using a length value. <percentage> Specifies a percentage height. The percentage is calculated with respect to the height of the generated box's containing block . If the height of the containing block is not specified explicitly (i.e., it depends on content height), and this element is not absolutely positioned, the used height is calculated as if 'auto' was specified. A percentage height on the root element is relative to the initial containing block . Note: For absolutely positioned elements whose containing block is based on a block-level element, the percentage is calculated with respect to the height of the padding box of that element. This is a change from CSS1, where the percentage was always calculated with respect to the content box of the parent element. auto The height depends on the values of other properties. See the prose below. Note that the height of the containing block of an absolutely positioned element is independent of the size of the element itself, and thus a percentage height on such an element can always be resolved. However, it may be that the height is not known until elements that come later in the document have been processed. Negative values for 'height' are illegal. Example(s): For example, the following rule sets the content height of paragraphs to 100 pixels: p { height: 100px } Paragraphs of which the height of the contents exceeds 100 pixels will overflow according to the 'overflow' property. 10.6 Calculating heights and margins For calculating the values of 'top' , 'margin-top' , 'height' , 'margin-bottom' , and 'bottom' a distinction must be made between various kinds of boxes: inline, non-replaced elements

## Spec Paragraph 2 (tag: `height-calculation:d65226`)

**Source**: 10.6.6 Complicated cases (from `css22-visudet.html`)
**Matched keywords**: height, margin-top, margin-bottom, content height

> If 'margin-top' , or 'margin-bottom' are 'auto', their used value is 0. If 'height' is 'auto', the height depends on the element's descendants per 10.6.7 . For 'inline-block' elements, the margin box is used when calculating the height of the line box. 10.6.7 'Auto' heights for block formatting context roots In certain cases (see, e.g., sections 10.6.4 and 10.6.6 above), the height of an element that establishes a block formatting context is computed as follows: If it only has inline-level children, the height is the distance between the top of the topmost line box and the bottom of the bottommost line box. If it has block-level children, the height is the distance between the top margin-edge of the topmost block-level child box and the bottom margin-edge of the bottommost block-level child box. Absolutely positioned children are ignored, and relatively positioned boxes are considered without their offset. Note that the child box may be an anonymous block box. In addition, if the element has any floating descendants whose bottom margin edge is below the element's bottom content edge, then the height is increased to include those edges. Only floats that participate in this block formatting context are taken into account, e.g., floats inside absolutely positioned descendants or other floats are not. 10.7 Minimum and maximum heights : 'min-height' and 'max-height' It is sometimes useful to constrain the height of elements to a certain range. Two properties offer this functionality: Name: min-height Value: <length> | <percentage> | inherit Initial: 0 Applies to: all elements but non-replaced inline elements, table columns, and column groups Inherited: no Percentages: see prose Media: visual Computed value: the percentage as specified or the absolute length Name: max-height Value: <length> | <percentage> | none | inherit Initial: none Applies to: all elements but non-replaced inline elements, table columns, and column groups Inherited: no Percentages: see prose Media: visual Computed value: the percentage as specified or the absolute length or 'none' These two properties allow authors to constrain box heights to a certain range. Values have the following meanings: <length> Specifies a fixed minimum or maximum computed height. <percentage> Specifies a percentage for determining the used value. The percentage is calculated with respect to the height of the generated box's containing block . If the height of the containing block is not specified explicitly (i.e., it depends on content height), and this

## Spec Paragraph 3 (tag: `height-calculation:d398e4`)

**Source**: 10.5 Content height : the (from `css22-visudet.html`)
**Matched keywords**: height, margin-top, margin-bottom, content height

> This property specifies the content height of boxes. This property does not apply to non-replaced inline elements. See the section on computing heights and margins for non-replaced inline elements for the rules used instead. Values have the following meanings: <length> Specifies the height of the content area using a length value. <percentage> Specifies a percentage height. The percentage is calculated with respect to the height of the generated box's containing block . If the height of the containing block is not specified explicitly (i.e., it depends on content height), and this element is not absolutely positioned, the used height is calculated as if 'auto' was specified. A percentage height on the root element is relative to the initial containing block . Note: For absolutely positioned elements whose containing block is based on a block-level element, the percentage is calculated with respect to the height of the padding box of that element. This is a change from CSS1, where the percentage was always calculated with respect to the content box of the parent element. auto The height depends on the values of other properties. See the prose below. Note that the height of the containing block of an absolutely positioned element is independent of the size of the element itself, and thus a percentage height on such an element can always be resolved. However, it may be that the height is not known until elements that come later in the document have been processed. Negative values for 'height' are illegal. Example(s): For example, the following rule sets the content height of paragraphs to 100 pixels: p { height: 100px } Paragraphs of which the height of the contents exceeds 100 pixels will overflow according to the 'overflow' property. 10.6 Calculating heights and margins For calculating the values of 'top' , 'margin-top' , 'height' , 'margin-bottom' , and 'bottom' a distinction must be made between various kinds of boxes: inline, non-replaced elements inline, replaced elements block-level, non-replaced elements in normal flow block-level, replaced elements in normal flow floating, non-replaced elements floating, replaced elements absolutely positioned, non-replaced elements absolutely positioned, replaced elements 'inline-block', non-replaced elements in normal flow 'inline-block', replaced elements in normal flow For Points 1-6 and 9-10, the used values of 'top' and 'bottom' are determined by the rules in section 9.4.3. Note: these rules apply to the root element just as to any other element. Note. The used value of 'height' calculated below is a tentative value, and may have to be calculated multiple times, depending on 'min-height' and 'max-height' , see the section Minimum and maximum heights below. 10.6.1 Inline, non-replaced elements The 'height' property does not

**Full spec**: https://www.w3.org/TR/CSS22/visudet.html#Computing_heights_and_margins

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

