# Spec Paragraph Review: Replaced Elements — group 5/9

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Replaced Elements** (id: `replaced-elements`): Intrinsic ratio sizing for images, video, canvas

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)
- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `replaced-elements:992ea5`)

**Source**: 10.3.4 Block-level, replaced elements in normal flow (from `css22-visudet.html`)
**Matched keywords**: replaced element, inline replaced

> The used value of 'width' is determined as for inline replaced elements . Then the rules for non-replaced block-level elements are applied to determine the margins.

## Spec Paragraph 2 (tag: `replaced-elements:43376b`)

**Source**: 10.3.2 Inline, replaced elements (from `css22-visudet.html`)
**Matched keywords**: replaced element, inline replaced

> Otherwise, if 'width' has a computed value of 'auto', but none of the conditions above are met, then the used value of 'width' becomes 300px. If 300px is too wide to fit the device, UAs should use the width of the largest rectangle that has a 2:1 ratio and fits the device instead. 10.3.3 Block-level, non-replaced elements in normal flow The following constraints must hold among the used values of the other properties: 'margin-left' + 'border-left-width' + 'padding-left' + 'width' + 'padding-right' + 'border-right-width' + 'margin-right' = width of containing block If 'width' is not 'auto' and 'border-left-width' + 'padding-left' + 'width' + 'padding-right' + 'border-right-width' (plus any of 'margin-left' or 'margin-right' that are not 'auto') is larger than the width of the containing block, then any 'auto' values for 'margin-left' or 'margin-right' are, for the following rules, treated as zero. If all of the above have a computed value other than 'auto', the values are said to be "over-constrained" and one of the used values will have to be different from its computed value. If the 'direction' property of the containing block has the value 'ltr', the specified value of 'margin-right' is ignored and the value is calculated so as to make the equality true. If the value of 'direction' is 'rtl', this happens to 'margin-left' instead. If there is exactly one value specified as 'auto', its used value follows from the equality. If 'width' is set to 'auto', any other 'auto' values become '0' and 'width' follows from the resulting equality. If both 'margin-left' and 'margin-right' are 'auto', their used values are equal. This horizontally centers the element with respect to the edges of the containing block. 10.3.4 Block-level, replaced elements in normal flow The used value of 'width' is determined as for inline replaced elements . Then the rules for non-replaced block-level elements are applied to determine the margins. 10.3.5 Floating, non-replaced elements If 'margin-left' , or 'margin-right' are computed as 'auto', their used value is '0'. If 'width' is computed as 'auto', the used value is the "shrink-to-fit" width. Calculation of the shrink-to-fit width is similar to calculating the width of a table cell using the automatic table layout algorithm. Roughly: calculate the preferred width by formatting the content without breaking lines other than where explicit line breaks occur, and also calculate the preferred minimum width, e.g., by trying all possible line breaks.

**Full spec**: https://www.w3.org/TR/CSS22/visudet.html#inline-replaced-width, https://www.w3.org/TR/CSS22/visudet.html#inline-replaced-height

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

