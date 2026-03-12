# Spec Paragraph Review: Containing Block — group 12/80

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Containing Block** (id: `containing-block`): Containing block establishment and resolution

## Source Files to Read

- `layout/src/solver3/mod.rs` (816 lines)

## Spec Paragraph 1 (tag: `containing-block:9d73a7`)

**Source**: 3.2. (from `css-overflow-3.html`)
**Section ID**: `overflow-clip-margin`
**Matched keywords**: containing block, initial containing block, viewport

> The specified offset dictates how much the overflow clip edge is expanded from the specified box edge Negative values are invalid. Defaults to zero if omitted. The overflow clip edge is shaped in the corners exactly the same way as an outer box-shadow (https://www.w3.org/TR/css-backgrounds-3/#box-shadow-outer-box-shadow) with a spread radius of the same cumulative offset from the box’s border edge (https://www.w3.org/TR/css-box-4/#border-edge) . See CSS Backgrounds 3 § 4.2 Corner Shaping (https://www.w3.org/TR/css-backgrounds-3/#corner-shaping) and CSS Backgrounds 3 § 6.1.1 Shadow Shape, Spread, and Knockout (https://www.w3.org/TR/css-backgrounds-3/#shadow-shape) , noting in particular the formula for outsets beyond the border edge . Note: This property has no effect on boxes with overflow: hidden or overflow: scroll , which are not defined to use the overflow clip edge . 3.3. Overflow Viewport Propagation UAs must apply the overflow-* values set on the root element to the viewport (https://www.w3.org/TR/CSS2/visuren.html#x1) when the root element’s display (https://www.w3.org/TR/css-display-3/#propdef-display) value is not none (https://www.w3.org/TR/css-display-4/#valdef-display-none) . However, when the root element is an [HTML] html element (including XML syntax for HTML ) whose overflow value is visible (in both axes), and that element has as a child a body element whose display value is also not none , user agents must instead apply the overflow-* values of the first such child element to the viewport. The element from which the value is propagated must then have a used overflow value of visible . Note: Using containment (https://www.w3.org/TR/css-contain-2/#containment) on the HTML html or body elements disables this special handling of the HTML body element. See the CSS Containment 1 § 2 Strong Containment: the contain property (https://www.w3.org/TR/css-contain-1/#contain-property) for details. Note: overflow: hidden on the root element might not clip everything outside the Initial Containing Block (https://www.w3.org/TR/css-display-4/#initial-containing-block)

**Full spec**: https://www.w3.org/TR/CSS22/visudet.html#containing-block-details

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

