# Spec Paragraph Review: Block Formatting Context — paragraph 43/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Block Formatting Context** (id: `block-formatting-context`): BFC establishment and block layout

## Source Files to Read

- `layout/src/solver3/fc.rs` (7279 lines)

## Spec Paragraph to Verify

**Source**: 9.5 Floats (from `css22-visuren.html`)
**Matched keywords**: vertical, normal flow

> <BODY> <P>Some sample text <IMG src=img.png alt="This image will illustrate floats"> that has no other... </BODY> because the content to the left of the float is displaced by the float and reflowed down its right side. As stated in section 8.3.1 , the margins of floating boxes never collapse with margins of adjacent boxes. Thus, in the previous example, vertical margins do not collapse between the P box and the floated IMG box. The contents of floats are stacked as if floats generated new stacking contexts, except that any positioned elements and elements that actually create new stacking contexts take part in the float's parent stacking context. A float can overlap other boxes in the normal flow (e.g., when a normal flow box next to a float has negative margins). When this happens, floats are rendered in front of non-positioned in-flow blocks, but behind in-flow inlines. Example(s): Here is another illustration, showing what happens when a float overlaps borders of elements in the normal flow. [D] A floating image obscures borders of block boxes it overlaps. The following example illustrates the use of the 'clear' property to prevent content from flowing next to a float. Example(s): Assuming a rule such as this: p { clear: left } formatting might look like this: [D] Both paragraphs have set 'clear: left', which causes the second paragraph to be "pushed down" to a position below the float &mdash; "clearance" is added above its top margin to accomplish this (see the 'clear' property). 9.5.1 Positioning the float: the 'float' property Name: float Value: left | right | none | inherit Initial: none Applies to: all, but see 9.7 Inherited: no Percentages: N/A Media: visual Computed value: as specified This property specifies whether a box should float to the left, right, or not at all. It may be set for any element, but only applies to elements that generate boxes that are not absolutely positioned . The values of this property have the following meanings: left The element generates a block box that is floated to the left. Content flows on the right side of the box, starting at the top (subject to the 'clear' property). right Similar to 'left', except the box is floated to the right, and content flows on the left side of the box, starting at the top. none The box is not floated. User agents may treat float as 'none' on the root element. Here are the precise rules that govern the behavior of floats: The left outer edge of a left-floating box may not be to the left of the left edge of its containing block . An analogous rule holds for right-floating elements.

**Full spec**: https://www.w3.org/TR/CSS22/visuren.html#block-formatting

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

