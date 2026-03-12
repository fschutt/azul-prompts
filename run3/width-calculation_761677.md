# Spec Paragraph Review: Width Calculation — group 39/47

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Width Calculation** (id: `width-calculation`): Computing widths for different box types

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)
- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `width-calculation:761677`)

**Source**: 9.5 Floats (from `css22-visuren.html`)
**Matched keywords**: width, margin-left

> img.icon { float: left; margin-left: 0; } Consider the following HTML source and style sheet: <!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN"> <HTML> <HEAD> <TITLE>Float example</TITLE> <STYLE type="text/css"> IMG { float: left } BODY, P, IMG { margin: 2em } </STYLE> </HEAD> <BODY> <P><IMG src=img.png alt="This image will illustrate floats"> Some sample text that has no other... </BODY> </HTML> The IMG box is floated to the left. The content that follows is formatted to the right of the float, starting on the same line as the float. The line boxes to the right of the float are shortened due to the float's presence, but resume their "normal" width (that of the containing block established by the P element) after the float. This document might be formatted as: [D] Formatting would have been exactly the same if the document had been: <BODY> <P>Some sample text <IMG src=img.png alt="This image will illustrate floats"> that has no other... </BODY> because the content to the left of the float is displaced by the float and reflowed down its right side. As stated in section 8.3.1 , the margins of floating boxes never collapse with margins of adjacent boxes. Thus, in the previous example, vertical margins do not collapse between the P box and the floated IMG box. The contents of floats are stacked as if floats generated new stacking contexts, except that any positioned elements and elements that actually create new stacking contexts take part in the float's parent stacking context. A float can overlap other boxes in the normal flow (e.g., when a normal flow box next to a float has negative margins). When this happens, floats are rendered in front of non-positioned in-flow blocks, but behind in-flow inlines. Example(s): Here is another illustration, showing what happens when a float overlaps borders of elements in the normal flow. [D] A floating image obscures borders of block boxes it overlaps. The following example illustrates the use of the 'clear' property to prevent content from flowing next to a float. Example(s): Assuming a rule such as this: p { clear: left } formatting might look like this: [D] Both paragraphs have set 'clear: left', which causes the second paragraph to be "pushed down" to a position below the float &mdash; "clearance" is added above its top margin to accomplish this (see the 'clear' property). 9.5.1 Positioning the float: the 'float' property Name: float Value: left | right | none | inherit Initial: none Applies to: all, but see 9.7 Inherited: no Percentages: N/A Media: visual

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

