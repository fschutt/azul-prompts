# Spec Paragraph Review: Height Calculation — paragraph 4/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Height Calculation** (id: `height-calculation`): Computing heights for different box types

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1730 lines)
- `layout/src/solver3/fc.rs` (7279 lines)

## Spec Paragraph to Verify

**Source**: 10.5 Content height : the (from `css22-visudet.html`)
**Matched keywords**: height, margin-top, margin-bottom, content height

> This property specifies the content height of boxes. This property does not apply to non-replaced inline elements. See the section on computing heights and margins for non-replaced inline elements for the rules used instead. Values have the following meanings: <length> Specifies the height of the content area using a length value. <percentage> Specifies a percentage height. The percentage is calculated with respect to the height of the generated box's containing block . If the height of the containing block is not specified explicitly (i.e., it depends on content height), and this element is not absolutely positioned, the used height is calculated as if 'auto' was specified. A percentage height on the root element is relative to the initial containing block . Note: For absolutely positioned elements whose containing block is based on a block-level element, the percentage is calculated with respect to the height of the padding box of that element. This is a change from CSS1, where the percentage was always calculated with respect to the content box of the parent element. auto The height depends on the values of other properties. See the prose below. Note that the height of the containing block of an absolutely positioned element is independent of the size of the element itself, and thus a percentage height on such an element can always be resolved. However, it may be that the height is not known until elements that come later in the document have been processed. Negative values for 'height' are illegal. Example(s): For example, the following rule sets the content height of paragraphs to 100 pixels: p { height: 100px } Paragraphs of which the height of the contents exceeds 100 pixels will overflow according to the 'overflow' property. 10.6 Calculating heights and margins For calculating the values of 'top' , 'margin-top' , 'height' , 'margin-bottom' , and 'bottom' a distinction must be made between various kinds of boxes: inline, non-replaced elements inline, replaced elements block-level, non-replaced elements in normal flow block-level, replaced elements in normal flow floating, non-replaced elements floating, replaced elements absolutely positioned, non-replaced elements absolutely positioned, replaced elements 'inline-block', non-replaced elements in normal flow 'inline-block', replaced elements in normal flow For Points 1-6 and 9-10, the used values of 'top' and 'bottom' are determined by the rules in section 9.4.3. Note: these rules apply to the root element just as to any other element. Note. The used value of 'height' calculated below is a tentative value, and may have to be calculated multiple times, depending on 'min-height' and 'max-height' , see the section Minimum and maximum heights below. 10.6.1 Inline, non-replaced elements The 'height' property does not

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

