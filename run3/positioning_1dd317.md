# Spec Paragraph Review: Positioning — group 60/137

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Positioning** (id: `positioning`): Relative, absolute, fixed positioning

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)
- `layout/src/solver3/mod.rs` (816 lines)

## Spec Paragraph 1 (tag: `positioning:1dd317`)

**Source**: 3. Display Order: the order property (from `css-display-3.html`)
**Section ID**: `order-property`
**Matched keywords**: position, relative, absolute

> article.sale-item { display : flex ; flex-flow : column ; } article.sale-item img { order : -1 ; /* Shift image before other content (in layout order) */ align-self: center ; } < article class = "sale-item" < h1 Computer Starter Kit </ h1 < p This is the best computer money can buy, if you don’t have much money. < ul < li Computer < li Monitor < li Keyboard < li Mouse </ ul < img src = "images/computer.jpg" alt = "You get: a white desktop computer with matching peripherals." </ article Computer Starter Kit This is the best computer money can buy, if you don’t have much money. Computer Monitor Keyboard Mouse An example rendering of the code above. Flex (https://www.w3.org/TR/css-flexbox-1/#flex-container) and grid containers (https://www.w3.org/TR/css-grid-2/#grid-container) lay out their contents in order-modified document order , starting from the lowest numbered ordinal group and going up. Items with the same ordinal group are laid out in the order they appear in the source document. This also affects the painting order (https://www.w3.org/TR/CSS2/zindex.html) [CSS2] , exactly as if the flex (https://www.w3.org/TR/css-flexbox-1/#flex-item) / grid items (https://www.w3.org/TR/css-grid-2/#grid-item) were reordered in the source document. Absolutely-positioned children of a flex / grid container are treated as having order: 0 for the purpose of determining their painting order relative to flex / grid items . Unless otherwise specified by a future specification, this property has no effect on boxes that are not flex items (https://www.w3.org/TR/css-flexbox-1/#flex-item) or grid items (https://www.w3.org/TR/css-grid-2/#grid-item) . 3.1. Reordering and Accessibility The order property does not affect ordering in non-visual media (such as speech (https://www.w3.org/TR/css-speech-1/) ). Likewise, order does not affect the default traversal order of sequential navigation modes (such as cycling through links, see e.g. tabindex [HTML] ). Authors must use order only for spatial, not logical, reordering of content. Style sheets that use order to perform logical reordering are non-conforming.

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

