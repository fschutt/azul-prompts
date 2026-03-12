# Spec Paragraph Review: Overflow — group 2/144

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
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

## Spec Paragraph 1 (tag: `overflow:ffe6f7`)

**Source**: 11.1.1 Overflow : the (from `css22-visufx.html`)
**Matched keywords**: overflow, visible, hidden, scroll, auto, clip, scrollbar, clipping

> On a table element ('display: table'), 'overflow' applies to the table box (i.e., not the table wrapper box ) and all values other than 'hidden' are treated as 'visible'. UAs must apply the 'overflow' property set on the root element to the viewport. When the root element is an HTML "HTML" element or an XHTML "html" element, and that element has an HTML "BODY" element or an XHTML "body" element as a child, user agents must instead apply the 'overflow' property from the first such child element to the viewport, if the value on the root element is 'visible'. The 'visible' value when used for the viewport must be interpreted as 'auto'. The element from which the value is propagated must have a used value for 'overflow' of 'visible'. In the case of a scrollbar being placed on an edge of the element's box, it should be inserted between the inner border edge and the outer padding edge. Any space taken up by the scrollbars should be taken out of (subtracted from the dimensions of) the containing block formed by the element with the scrollbars. Example(s): Consider the following example of a block quotation ( <blockquote> ) that is too big for its containing block (established by a <div> ). Here is the source: <div> <blockquote> <p>I didn't like the play, but then I saw it under adverse conditions - the curtain was up.</p> <cite>- Groucho Marx</cite> </blockquote> </div> Here is the style sheet controlling the sizes and style of the generated boxes: div { width : 100px; height: 100px; border: thin solid red; } blockquote { width : 125px; height : 100px; margin-top: 50px; margin-left: 50px; border: thin dashed black } cite { display: block; text-align : right; border: none } The initial value of 'overflow' is 'visible', so the <blockquote> would be formatted without clipping, something like this: [D] Setting 'overflow' to 'hidden' for the <div> , on the other hand, causes the <blockquote> to be clipped by the containing <div> : [D] A value of 'scroll' would tell UAs that support a visible scrolling mechanism to display one so that users could access the clipped content. Finally, consider this case where an absolutely positioned element is mixed with an overflow parent. Style sheet: container { position: relative; border: solid; } scroller { overflow: scroll; height: 5em; margin: 5em; } satellite { position: absolute; top: 0; } body { height: 10em; } Document fragment: <container> <scroller> <satellite/> <body/> </scroller> </container> In this example, the "scroller" element will not scroll the "satellite" element, because the latter's containing block is outside the element whose overflow is being clipped and scrolled. 11.1.2 Clipping : the 'clip' property A clipping region defines what portion of an element's border box is visible. By default, the element is not clipped. However, the clipping region may be explicitly set with the 'clip' property. Name: clip Value: <shape> | auto | inherit

## Spec Paragraph 2 (tag: `overflow:717de1`)

**Source**:  (from `css22-visufx.html`)
**Matched keywords**: overflow, visible, hidden, scroll, auto, clip, scrollbar, clipping

> previous next contents properties index 11 Visual effects Contents 11.1 Overflow and clipping 11.1.1 Overflow: the 'overflow' property 11.1.2 Clipping: the 'clip' property 11.2 Visibility: the 'visibility' property 11.1 Overflow and clipping Generally, the content of a block box is confined to the content edges of the box. In certain cases, a box may overflow , meaning its content lies partly or entirely outside of the box, e.g.: A line cannot be broken, causing the line box to be wider than the block box. A block-level box is too wide for the containing block. This may happen when an element's 'width' property has a value that causes the generated block box to spill over sides of the containing block. An element's height exceeds an explicit height assigned to the containing block (i.e., the containing block's height is determined by the 'height' property, not by content height). A descendant box is positioned absolutely , partly outside the box. Such boxes are not always clipped by the overflow property on their ancestors; specifically, they are not clipped by the overflow of any ancestor between themselves and their containing block A descendant box has negative margins , causing it to be positioned partly outside the box. The 'text-indent' property causes an inline box to hang off either the left or right edge of the block box. Whenever overflow occurs, the 'overflow' property specifies whether a box is clipped to its padding edge, and if so, whether a scrolling mechanism is provided to access any clipped out content. 11.1.1 Overflow : the 'overflow' property Name: overflow Value: visible | hidden | scroll | auto | inherit Initial: visible Applies to: block containers and boxes that establish a formatting context Inherited: no Percentages: N/A Media: visual Computed value: as specified This property specifies whether content of a block container element is clipped when it overflows the element's box. It affects the clipping of all of the element's content except any descendant elements (and their respective content and descendants) whose containing block is the viewport or an ancestor of the element. Values have the following meanings: visible This value indicates that content is not clipped, i.e., it may be rendered outside the block box. hidden This value indicates that the content is clipped and that no scrolling user interface should be provided to view the content outside the clipping region. scroll This value indicates that the content is clipped and that if the user agent uses a scrolling mechanism that is visible on the screen (such as a scroll bar or a panner), that mechanism should be displayed for a box whether or not any of its content is clipped. This avoids any problem with scrollbars appearing and disappearing in a dynamic environment. When this value is specified and the target medium is 'print', overflowing content may be printed. When used on table boxes, this value has the same meaning as 'visible'. auto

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

