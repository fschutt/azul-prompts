# Spec Paragraph Review: Positioning — group 133/137

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Positioning** (id: `positioning`): Relative, absolute, fixed positioning

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)
- `layout/src/solver3/mod.rs` (816 lines)

## Spec Paragraph 1 (tag: `positioning:6feb32`)

**Source**: 3.1. (from `css-overflow-3.html`)
**Section ID**: `overflow-control`
**Matched keywords**: position

> There is no special handling of overflow, that is, the box’s content is rendered outside the box if positioned there. The box is not a scroll container . hidden This value indicates that the box’s content is clipped to its padding box (https://www.w3.org/TR/css-box-4/#padding-box) and that the UA must not provide any scrolling user interface to view the content outside the clipping region, nor allow scrolling by direct intervention of the user, such as dragging on a touch screen or using the scrolling wheel on a mouse. However, the content must still be scrollable programmatically, for example using the mechanisms defined in [CSSOM-VIEW] , and the box is therefore still a scroll container . clip This value indicates that the box’s content is clipped to its overflow clip edge and that no scrolling user interface should be provided by the UA to view the content outside the clipping region. In addition, unlike overflow: hidden which still allows programmatic scrolling, overflow: clip forbids scrolling entirely, through any mechanism, and therefore the box is not a scroll container . Unlike hidden , this value does not cause the element to establish a new formatting context. Note: Authors who also want the box to establish a formatting context may use display: flow-root (https://www.w3.org/TR/css-display-3/#propdef-display) together with overflow: clip . scroll This value indicates that the content is clipped to the padding box (https://www.w3.org/TR/css-box-4/#padding-box) , but can be scrolled into view (and therefore the box is a scroll container ). Furthermore, if the user agent uses a scrolling mechanism that is visible on the screen (such as a scroll bar or a panner), that mechanism should be displayed whether or not any of its content is clipped. This avoids any problem with scrollbars appearing and disappearing in a dynamic environment. When the target medium is print , overflowing content may be printed; it is not defined where it may be printed. auto Like scroll when the box has scrollable overflow ; like hidden otherwise. Thus, if the user agent uses a scrolling mechanism that is visible on the screen (such as a scroll bar or a panner), that mechanism will only be displayed if there is overflow. The scroll , auto , and hidden values are known as the scrollable values of overflow .

**Full spec**: https://www.w3.org/TR/CSS22/visuren.html#positioning-scheme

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

