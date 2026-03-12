# Spec Paragraph Review: Overflow — group 12/144

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Overflow** (id: `overflow`): Overflow clipping, scrolling, and BFC establishment

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)
- `layout/src/solver3/getters.rs` (4632 lines)
- `css/src/props/layout/overflow.rs` (345 lines)

## Relevant Types

- `css/src/props/layout/overflow.rs:13` — enum LayoutOverflow
- `css/src/props/layout/overflow.rs:149` — enum StyleScrollbarGutter
- `css/src/props/layout/overflow.rs:236` — struct StyleOverflowClipMargin

## Spec Paragraph 1 (tag: `overflow:342f47`)

**Source**: 3.2. (from `css-overflow-3.html`)
**Section ID**: `overflow-clip-margin`
**Matched keywords**: overflow, visible, hidden, scroll, clip

> Specifies the box edge to use as the overflow clip edge origin, i.e. when the specified offset is zero. If omitted, defaults to padding-box . <length [0,∞] (https://www.w3.org/TR/css-values-4/#length-value) The specified offset dictates how much the overflow clip edge (https://www.w3.org/TR/css-values-4/#length-value) is expanded from the specified box edge Negative values are invalid. Defaults to zero if omitted. The overflow clip edge is shaped in the corners exactly the same way as an outer box-shadow (https://www.w3.org/TR/css-backgrounds-3/#box-shadow-outer-box-shadow) with a spread radius of the same cumulative offset from the box’s border edge (https://www.w3.org/TR/css-box-4/#border-edge) . See CSS Backgrounds 3 § 4.2 Corner Shaping (https://www.w3.org/TR/css-backgrounds-3/#corner-shaping) and CSS Backgrounds 3 § 6.1.1 Shadow Shape, Spread, and Knockout (https://www.w3.org/TR/css-backgrounds-3/#shadow-shape) , noting in particular the formula for outsets beyond the border edge . Note: This property has no effect on boxes with overflow: hidden or overflow: scroll , which are not defined to use the overflow clip edge . 3.3. Overflow Viewport Propagation UAs must apply the overflow-* values set on the root element to the viewport (https://www.w3.org/TR/CSS2/visuren.html#x1) when the root element’s display (https://www.w3.org/TR/css-display-3/#propdef-display) value is not none (https://www.w3.org/TR/css-display-4/#valdef-display-none) . However, when the root element is an [HTML] html element (including XML syntax for HTML ) whose overflow value is visible (in both axes), and that element has as a child a body element whose display value is also not none , user agents must instead apply the overflow-* values of the first such child element to the viewport. The element from which the value is propagated must then have a used overflow value of visible . Note: Using containment (https://www.w3.org/TR/css-contain-2/#containment) on the HTML html or body elements disables

## Spec Paragraph 2 (tag: `overflow:38af76`)

**Source**: text-overflow examples (from `css-overflow-3.html`)
**Section ID**: `text-overflow-examples`
**Matched keywords**: overflow, hidden, scroll, clip, scrollbar

> div { font-family : Helvetica , sans-serif ; line-height : 1.1 ; width : 3.1 em ; padding : .2 em ; border : solid .1 em black ; margin : 1 em 0 ; } sample HTML fragments, renderings, and your browser: HTML sample rendering your browser < div CSS IS AWESOME, YES </ div First, a box with text drawing outside of it. CSS IS AWESOME, YES < div style = " text-overflow:clip; overflow:hidden" CSS IS AWESOME, YES </ div Second, a similar box with the text clipped outside the box. CSS IS AWESOME, YES < div style = " text-overflow:ellipsis; overflow:hidden" CSS IS AWESOME, YES </ div Third, a similar box with an ellipsis representing the clipped text. CSS IS AWESOME, YES < div style = " text-overflow:ellipsis; overflow:hidden" NESTED < p PARAGRAPH </ p WON’T ELLIPSE. </ div Fourth, a box with a nested paragraph demonstrating anonymous block boxes equivalency and non-inheritance into a nested element. NESTED PARAGRAPH WON’T ELLIPSE. Note: the side of the line that the ellipsis is placed depends on the direction (https://www.w3.org/TR/css-writing-modes-3/#propdef-direction) of the block. E.g. an overflow hidden right-to-left ( direction : rtl ) block clips inline content on the left (https://www.w3.org/TR/css-writing-modes-3/#physical-left) side, thus would place a text-overflow ellipsis on the left to represent that clipped content. ellipsis interaction with scrolling interfaces This section applies to elements with text-overflow other than text-overflow:clip (non-clip text-overflow) and overflow:scroll. When an element with non-clip text-overflow has overflow of scroll in the inline progression dimension of the text, and the browser provides a mechanism for scrolling (e.g. a scrollbar on the element, or a touch interface to swipe-scroll, etc.), there are additional implementation details that provide a better user experience: When an element is scrolled (e.g. by the user, DOM manipulation), more of the element’s content is shown. The value of text-overflow should not affect whether more of the element’s content is shown or not.

## Spec Paragraph 3 (tag: `overflow:fe839e`)

**Source**: text-overflow examples (from `css-overflow-3.html`)
**Section ID**: `text-overflow-examples`
**Matched keywords**: overflow, hidden, scroll, clip, scrollbar

> < div CSS IS AWESOME, YES </ div First, a box with text drawing outside of it. CSS IS AWESOME, YES < div style = " text-overflow:clip; overflow:hidden" CSS IS AWESOME, YES </ div Second, a similar box with the text clipped outside the box. CSS IS AWESOME, YES < div style = " text-overflow:ellipsis; overflow:hidden" CSS IS AWESOME, YES </ div Third, a similar box with an ellipsis representing the clipped text. CSS IS AWESOME, YES < div style = " text-overflow:ellipsis; overflow:hidden" NESTED < p PARAGRAPH </ p WON’T ELLIPSE. </ div Fourth, a box with a nested paragraph demonstrating anonymous block boxes equivalency and non-inheritance into a nested element. NESTED PARAGRAPH WON’T ELLIPSE. Note: the side of the line that the ellipsis is placed depends on the direction (https://www.w3.org/TR/css-writing-modes-3/#propdef-direction) of the block. E.g. an overflow hidden right-to-left ( direction : rtl ) block clips inline content on the left (https://www.w3.org/TR/css-writing-modes-3/#physical-left) side, thus would place a text-overflow ellipsis on the left to represent that clipped content. ellipsis interaction with scrolling interfaces This section applies to elements with text-overflow other than text-overflow:clip (non-clip text-overflow) and overflow:scroll. When an element with non-clip text-overflow has overflow of scroll in the inline progression dimension of the text, and the browser provides a mechanism for scrolling (e.g. a scrollbar on the element, or a touch interface to swipe-scroll, etc.), there are additional implementation details that provide a better user experience: When an element is scrolled (e.g. by the user, DOM manipulation), more of the element’s content is shown. The value of text-overflow should not affect whether more of the element’s content is shown or not. If a non-clip text-overflow is set, then as more content is scrolled into view, implementations should show whatever additional content fits, only truncating content which would otherwise be clipped (or is necessary to make room for the ellipsis/string), until the element is scrolled far enough to display the edge of the content at which point that content should be displayed rather than an ellipsis/string. This example uses text-overflow on an element with overflow scroll to demonstrate the above described behavior. sample CSS: div.crawlbar {

**Full spec**: https://www.w3.org/TR/CSS22/visufx.html, https://www.w3.org/TR/css-overflow-3/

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

