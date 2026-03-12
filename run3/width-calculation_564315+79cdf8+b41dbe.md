# Spec Paragraph Review: Width Calculation — group 3/47

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Width Calculation** (id: `width-calculation`): Computing widths for different box types

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)
- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `width-calculation:564315`)

**Source**: 10.2 Content width : the (from `css22-visudet.html`)
**Matched keywords**: width, margin-left, margin-right, auto, constraint equation

> p { width: 100px } 10.3 Calculating widths and margins The values of an element's 'width' , 'margin-left' , 'margin-right' , 'left' and 'right' properties as used for layout depend on the type of box generated and on each other. (The value used for layout is sometimes referred to as the used value .) In principle, the values used are the same as the computed values, with 'auto' replaced by some suitable value, and percentages calculated based on the containing block, but there are exceptions. The following situations need to be distinguished: inline, non-replaced elements inline, replaced elements block-level, non-replaced elements in normal flow block-level, replaced elements in normal flow floating, non-replaced elements floating, replaced elements absolutely positioned, non-replaced elements absolutely positioned, replaced elements 'inline-block', non-replaced elements in normal flow 'inline-block', replaced elements in normal flow For Points 1-6 and 9-10, the values of 'left' and 'right' in the case of relatively positioned elements are determined by the rules in section 9.4.3. Note. The used value of 'width' calculated below is a tentative value, and may have to be calculated multiple times, depending on 'min-width' and 'max-width' , see the section Minimum and maximum widths below. 10.3.1 Inline, non-replaced elements The 'width' property does not apply. A computed value of 'auto' for 'margin-left' or 'margin-right' becomes a used value of '0'. 10.3.2 Inline, replaced elements A computed value of 'auto' for 'margin-left' or 'margin-right' becomes a used value of '0'. If 'height' and 'width' both have computed values of 'auto' and the element also has an intrinsic width, then that intrinsic width is the used value of 'width' . If 'height' and 'width' both have computed values of 'auto' and the element has no intrinsic width, but does have an intrinsic height and intrinsic ratio; or if 'width' has a computed value of 'auto', 'height' has some other computed value, and the element does have an intrinsic ratio; then the used value of 'width' is: (used height) * (intrinsic ratio) If 'height' and 'width' both have computed values of 'auto' and the element has an intrinsic ratio but no intrinsic height or width, then the used value of 'width' is undefined in CSS 2.2. However, it is suggested that, if the containing block's width does not itself depend on the replaced element's width, then the used value of 'width' is calculated from the constraint equation used for

## Spec Paragraph 2 (tag: `width-calculation:79cdf8`)

**Source**: 10.3.1 Inline, non-replaced elements (from `css22-visudet.html`)
**Matched keywords**: width, margin-left, margin-right, auto

> The 'width' property does not apply. A computed value of 'auto' for 'margin-left' or 'margin-right' becomes a used value of '0'.

## Spec Paragraph 3 (tag: `width-calculation:b41dbe`)

**Source**: 10.3.6 Floating, replaced elements (from `css22-visudet.html`)
**Matched keywords**: width, margin-left, margin-right, auto

> If 'margin-left' or 'margin-right' are computed as 'auto', their used value is '0'. The used value of 'width' is determined as for inline replaced elements .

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

