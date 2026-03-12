# Spec Paragraph Review: Positioning — group 1/137

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Positioning** (id: `positioning`): Relative, absolute, fixed positioning

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)
- `layout/src/solver3/mod.rs` (816 lines)

## Spec Paragraph 1 (tag: `positioning:b22222`)

**Source**: 2. (from `css-position-3.html`)
**Section ID**: `position-property`
**Matched keywords**: position, relative, absolute, fixed, positioned element, offset, out-of-flow, out of flow

> The box is laid out as for static , then offset from the resulting position. This offsetting is a purely visual effect, and, unless otherwise specified, does not affect the size or position of any other non-descendant box except insofar as it increases the scrollable overflow area (https://www.w3.org/TR/css-overflow-3/#scrollable-overflow-region) of its ancestors. This positioning scheme is called relative positioning . sticky Identical to relative , except that its offsets are automatically adjusted in reference to the nearest ancestor scroll container’s (https://www.w3.org/TR/css-overflow-3/#scroll-container) scrollport (https://www.w3.org/TR/css-overflow-3/#scrollport) (as modified by the inset properties ) in whichever axes the inset properties are not both auto , to try to keep the box in view within its containing block (https://www.w3.org/TR/css-display-4/#containing-block) as the user scrolls. This positioning scheme is called sticky positioning . absolute The box is taken out of flow (https://www.w3.org/TR/css-display-4/#out-of-flow) such that it has no impact on the size or position of its siblings and ancestors, and does not participate in its parent’s formatting context (https://www.w3.org/TR/css-display-4/#formatting-context) . Instead, the box is positioned and sized solely in reference to its absolute positioning containing block , as modified by the box’s inset properties , see § 4 Absolute Positioning Layout Model . It can overlap in-flow (https://www.w3.org/TR/css-display-4/#in-flow) content or other absolutely positioned elements, and is included in the scrollable overflow area (https://www.w3.org/TR/css-overflow-3/#scrollable-overflow-region) of the box that generates is containing block (https://www.w3.org/TR/css-display-4/#containing-block) . This positioning scheme is called absolute positioning . fixed Same as absolute , except the box is positioned and sized relative to a fixed positioning containing block

## Spec Paragraph 2 (tag: `positioning:8bde1d`)

**Source**: 2. (from `css-position-3.html`)
**Section ID**: `position-property`
**Matched keywords**: position, relative, absolute, fixed, positioned element, offset, out-of-flow, out of flow

> Identical to relative , except that its offsets are automatically adjusted in reference to the nearest ancestor scroll container’s (https://www.w3.org/TR/css-overflow-3/#scroll-container) scrollport (https://www.w3.org/TR/css-overflow-3/#scrollport) (as modified by the inset properties ) in whichever axes the inset properties are not both auto , to try to keep the box in view within its containing block (https://www.w3.org/TR/css-display-4/#containing-block) as the user scrolls. This positioning scheme is called sticky positioning . absolute The box is taken out of flow (https://www.w3.org/TR/css-display-4/#out-of-flow) such that it has no impact on the size or position of its siblings and ancestors, and does not participate in its parent’s formatting context (https://www.w3.org/TR/css-display-4/#formatting-context) . Instead, the box is positioned and sized solely in reference to its absolute positioning containing block , as modified by the box’s inset properties , see § 4 Absolute Positioning Layout Model . It can overlap in-flow (https://www.w3.org/TR/css-display-4/#in-flow) content or other absolutely positioned elements, and is included in the scrollable overflow area (https://www.w3.org/TR/css-overflow-3/#scrollable-overflow-region) of the box that generates is containing block (https://www.w3.org/TR/css-display-4/#containing-block) . This positioning scheme is called absolute positioning . fixed Same as absolute , except the box is positioned and sized relative to a fixed positioning containing block (usually the viewport (https://www.w3.org/TR/CSS2/visuren.html#x1) in continuous media (https://www.w3.org/TR/mediaqueries-5/#continuous-media) , or the page area (https://www.w3.org/TR/css-page-3/#page-area) in paged media (https://www.w3.org/TR/mediaqueries-5/#paged-media) ). The box’s position is fixed with respect to this reference rectangle: when attached to the viewport it does not move when the document is scrolled, and when attached to the page area is replicated on every page when the document is paginated. This positioning scheme is called fixed positioning

## Spec Paragraph 3 (tag: `positioning:8fff44`)

**Source**: 2. (from `css-position-3.html`)
**Section ID**: `position-property`
**Matched keywords**: position, relative, absolute, fixed, positioned element, out-of-flow, out of flow

> The box is taken out of flow (https://www.w3.org/TR/css-display-4/#out-of-flow) such that it has no impact on the size or position of its siblings and ancestors, and does not participate in its parent’s formatting context (https://www.w3.org/TR/css-display-4/#formatting-context) . Instead, the box is positioned and sized solely in reference to its absolute positioning containing block , as modified by the box’s inset properties , see § 4 Absolute Positioning Layout Model . It can overlap in-flow (https://www.w3.org/TR/css-display-4/#in-flow) content or other absolutely positioned elements, and is included in the scrollable overflow area (https://www.w3.org/TR/css-overflow-3/#scrollable-overflow-region) of the box that generates is containing block (https://www.w3.org/TR/css-display-4/#containing-block) . This positioning scheme is called absolute positioning . fixed Same as absolute , except the box is positioned and sized relative to a fixed positioning containing block (usually the viewport (https://www.w3.org/TR/CSS2/visuren.html#x1) in continuous media (https://www.w3.org/TR/mediaqueries-5/#continuous-media) , or the page area (https://www.w3.org/TR/css-page-3/#page-area) in paged media (https://www.w3.org/TR/mediaqueries-5/#paged-media) ). The box’s position is fixed with respect to this reference rectangle: when attached to the viewport it does not move when the document is scrolled, and when attached to the page area is replicated on every page when the document is paginated. This positioning scheme is called fixed positioning and is considered a subset of absolute positioning . Authors may wish to specify fixed in a media-dependent way. For instance, an author may want a box to remain at the top of the viewport (https://www.w3.org/TR/CSS2/visuren.html#x1) on the screen, but not at the top of each printed page. The two specifications may be separated by using an '@media' (https://www.w3.org/TR/CSS2/media.html#at-media-rule) rule, as in: @media screen { h1#first { position : fixed } } @media print { h1#first { position : static } } A position value of absolute or fixed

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

