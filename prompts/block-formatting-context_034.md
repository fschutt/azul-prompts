# Spec Paragraph Review: Block Formatting Context — paragraph 34/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Block Formatting Context** (id: `block-formatting-context`): BFC establishment and block layout

## Source Files to Read

- `layout/src/solver3/fc.rs` (7279 lines)

## Spec Paragraph to Verify

**Source**: 6. Grid Items (from `css-grid-1.html`)
**Section ID**: `grid-items`
**Matched keywords**: block formatting context, block-level boxes

> < div style = "display: grid" <!-- grid item: block child -- < div id = "item1" block </ div <!-- grid item: floated element; floating is ignored -- < div id = "item2" style = "float: left;" float </ div <!-- grid item: anonymous block box around inline content -- anonymous item 3 <!-- grid item: inline child -- < span item 4 <!-- grid items do not split around blocks -- < q style = "display: block" id = not-an-item item 4 </ q item 4 </ span </ div grid items determined from above code block grid item containing block . grid item containing float . (Anonymous, unstyleable) grid item containing anonymous item 3 . grid item containing three blocks in succession: Anonymous block containing item 4 . <q element block containing item 4 . Anonymous block containing item 4 . Note: inter-element white space disappears: it does not become its own grid item, even though inter-element text does get wrapped in an anonymous grid item. Note: The box of a anonymous item is unstyleable, since there is no element to assign style rules to. Its contents will however inherit styles (such as font settings) from the grid container. 6.1. Grid Item Display A grid item establishes an independent formatting context for its contents. However, grid items are grid-level boxes, not block-level boxes: they participate in their container’s grid formatting context , not in a block formatting context. If the computed display value of an element’s nearest ancestor element (skipping display:contents ancestors) is grid or inline-grid , the element’s own display value is blockified . (See CSS2.1§9.7 [CSS2] and CSS Display 3 § 2.7 Automatic Box Type Transformations for details on this type of display value conversion.) Note: Blockification still occurs even when the grid or inline-grid element does not end up generating a grid container box,

**Full spec**: https://www.w3.org/TR/CSS22/visuren.html#block-formatting

## Instructions

1. Read the source files above
2. Find the code that implements (or should implement) what this paragraph describes
3. Check:
   - Is the requirement from this paragraph implemented at all?
   - If yes, does the implementation match the spec exactly?
   - Are edge cases from the paragraph handled?
   - Are there TODO/FIXME/HACK comments near the relevant code?

## Response Format

**IMPLEMENTED**: yes | partially | no

**LOCATION**: file:line where this is (or should be) implemented

**VERDICT**: `PASS` | `MINOR_ISSUES` | `NEEDS_CHANGES` | `NOT_IMPLEMENTED`

**DETAILS**: Explain what the code does vs what the paragraph requires.
Quote specific lines. If there are issues, describe the fix.

