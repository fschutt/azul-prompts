# Spec Paragraph Review: Height Calculation — group 2/30

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Height Calculation** (id: `height-calculation`): Computing heights for different box types

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)
- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `height-calculation:753d8d`)

**Source**: 10.5 Content height : the (from `css22-visudet.html`)
**Matched keywords**: height, margin-top, margin-bottom, content height

> p { height: 100px } Paragraphs of which the height of the contents exceeds 100 pixels will overflow according to the 'overflow' property. 10.6 Calculating heights and margins For calculating the values of 'top' , 'margin-top' , 'height' , 'margin-bottom' , and 'bottom' a distinction must be made between various kinds of boxes: inline, non-replaced elements inline, replaced elements block-level, non-replaced elements in normal flow block-level, replaced elements in normal flow floating, non-replaced elements floating, replaced elements absolutely positioned, non-replaced elements absolutely positioned, replaced elements 'inline-block', non-replaced elements in normal flow 'inline-block', replaced elements in normal flow For Points 1-6 and 9-10, the used values of 'top' and 'bottom' are determined by the rules in section 9.4.3. Note: these rules apply to the root element just as to any other element. Note. The used value of 'height' calculated below is a tentative value, and may have to be calculated multiple times, depending on 'min-height' and 'max-height' , see the section Minimum and maximum heights below. 10.6.1 Inline, non-replaced elements The 'height' property does not apply. The height of the content area should be based on the font, but this specification does not specify how. A UA may, e.g., use the em-box or the maximum ascender and descender of the font. (The latter would ensure that glyphs with parts above or below the em-box still fall within the content area, but leads to differently sized boxes for different fonts; the former would ensure authors can control background styling relative to the 'line-height', but leads to glyphs painting outside their content area.) Note: level 3 of CSS will probably include a property to select which measure of the font is used for the content height. The vertical padding, border and margin of an inline, non-replaced box start at the top and bottom of the content area, and has nothing to do with the 'line-height' . But only the 'line-height' is used when calculating the height of the line box. If more than one font is used (this could happen when glyphs are found in different fonts), the height of the content area is not defined by this specification. However, we suggest that the height is chosen such that the content area is just high enough for either (1) the em-boxes, or (2) the maximum ascenders and descenders, of all the fonts in the element. Note that this may be larger than any of the font sizes involved, depending on the baseline alignment of the fonts. 10.6.2 Inline replaced elements , block-level replaced elements in normal flow, 'inline-block' replaced elements in normal flow and floating replaced elements If 'margin-top' , or 'margin-bottom' are 'auto', their used value is 0. If 'height' and 'width' both have computed values of 'auto' and the element also has an intrinsic height, then that intrinsic height is the used value of

## Spec Paragraph 2 (tag: `height-calculation:7880e3`)

**Source**: 10.6 Calculating heights and (from `css22-visudet.html`)
**Matched keywords**: height, margin-top, margin-bottom

> For calculating the values of 'top' , 'margin-top' , 'height' , 'margin-bottom' , and 'bottom' a distinction must be made between various kinds of boxes:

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

