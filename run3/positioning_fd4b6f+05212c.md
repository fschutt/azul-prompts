# Spec Paragraph Review: Positioning — group 33/137

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Positioning** (id: `positioning`): Relative, absolute, fixed positioning

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)
- `layout/src/solver3/mod.rs` (816 lines)

## Spec Paragraph 1 (tag: `positioning:fd4b6f`)

**Source**: 3.5.2. (from `css-position-3.html`)
**Section ID**: `staticpos-rect`
**Matched keywords**: position, fixed, static position, positioned element

> By default, the static-position rectangle of the child of a grid container (https://www.w3.org/TR/css-grid-2/#grid-container) corresponds to the content edges (https://www.w3.org/TR/css-box-4/#content-edge) of the grid container . However, if that grid container also establishes the box’s actual containing block (https://www.w3.org/TR/css-display-4/#containing-block) , then the grid area (https://www.w3.org/TR/css-grid-2/#grid-area) specified by the grid-placement properties (https://www.w3.org/TR/css-grid-2/#grid-placement-property) establishes its static-position rectangle instead. See the static position of a grid container child (https://www.w3.org/TR/css-grid-1/#static-position) in [CSS-GRID-1] . Finding the static position and the static-position rectangle assumes that both float (https://www.w3.org/TR/CSS2/visuren.html#propdef-float) and clear (https://www.w3.org/TR/CSS2/visuren.html#propdef-clear) (as well as position ) have their initial values (https://www.w3.org/TR/css-cascade-5/#initial-value) , and can consequently require assuming a different hypothetical value for display (https://www.w3.org/TR/css-display-4/#propdef-display) as well. (The containing block (https://www.w3.org/TR/css-display-4/#containing-block) the element would have had under these conditions is the static-position containing block .) To the extent the box alignment properties (https://www.w3.org/TR/css-align-3/#box-alignment-properties) have an effect, they use the static-position containing block as the effective containing block , including using its writing mode (https://www.w3.org/TR/css-writing-modes-4/#writing-mode) for resolving alignment axes and directions. Additionally, the containing block of fixed positioned elements is assumed to be the initial containing block (https://www.w3.org/TR/css-display-4/#initial-containing-block) instead of the viewport (https://www.w3.org/TR/CSS2/visuren.html#x1) , and all scroll containers (https://www.w3.org/TR/css-overflow-3/#scroll-container) should be assumed to be scrolled to their initial scroll position (https://www.w3.org/TR/css-overflow-3/#initial-scroll-position) . Lastly, all auto margins on the box itself are treated as zero. Boxes in the top layer (https://www.w3.org/TR/css-position-4/#document-top-layer) always use the initial containing block (https://www.w3.org/TR/css-display-4/#initial-containing-block) as their static-position rectangle . 3.5.3.

## Spec Paragraph 2 (tag: `positioning:05212c`)

**Source**: 3.5.2. (from `css-position-3.html`)
**Section ID**: `staticpos-rect`
**Matched keywords**: position, fixed, static position, positioned element

> The static-position rectangle of the child of a flex container (https://www.w3.org/TR/css-flexbox-1/#flex-container) corresponds to the content edges (https://www.w3.org/TR/css-box-4/#content-edge) of the flex container in the cross axis (https://www.w3.org/TR/css-flexbox-1/#cross-axis) , and to the outer edges (https://www.w3.org/TR/css-box-4/#outer-edge) of its hypothetical position in the main axis (https://www.w3.org/TR/css-flexbox-1/#main-axis) . See static position of a flex container child (https://www.w3.org/TR/css-flexbox-1/#abspos-items) in [CSS-FLEXBOX-1] . Grid Layout By default, the static-position rectangle of the child of a grid container (https://www.w3.org/TR/css-grid-2/#grid-container) corresponds to the content edges (https://www.w3.org/TR/css-box-4/#content-edge) of the grid container . However, if that grid container also establishes the box’s actual containing block (https://www.w3.org/TR/css-display-4/#containing-block) , then the grid area (https://www.w3.org/TR/css-grid-2/#grid-area) specified by the grid-placement properties (https://www.w3.org/TR/css-grid-2/#grid-placement-property) establishes its static-position rectangle instead. See the static position of a grid container child (https://www.w3.org/TR/css-grid-1/#static-position) in [CSS-GRID-1] . Finding the static position and the static-position rectangle assumes that both float (https://www.w3.org/TR/CSS2/visuren.html#propdef-float) and clear (https://www.w3.org/TR/CSS2/visuren.html#propdef-clear) (as well as position ) have their initial values (https://www.w3.org/TR/css-cascade-5/#initial-value) , and can consequently require assuming a different hypothetical value for display (https://www.w3.org/TR/css-display-4/#propdef-display) as well. (The containing block (https://www.w3.org/TR/css-display-4/#containing-block) the element would have had under these conditions is the static-position containing block .) To the extent the box alignment properties (https://www.w3.org/TR/css-align-3/#box-alignment-properties) have an effect, they use the static-position containing block as the effective containing block , including using its writing mode (https://www.w3.org/TR/css-writing-modes-4/#writing-mode) for resolving alignment axes and directions. Additionally, the containing block of fixed positioned elements is assumed to be the initial containing block (https://www.w3.org/TR/css-display-4/#initial-containing-block) instead of the viewport (https://www.w3.org/TR/CSS2/visuren.html#x1) ,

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

