# Spec Paragraph Review: Inline-Block — paragraph 20/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Inline-Block** (id: `inline-block`): Inline-block box generation and layout

## Source Files to Read

- `layout/src/solver3/fc.rs` (7279 lines)
- `layout/src/solver3/layout_tree.rs` (2423 lines)

## Spec Paragraph to Verify

**Source**: 5.2. Sizing Grid Containers (from `css-grid-1.html`)
**Section ID**: `intrinsic-sizes`
**Matched keywords**: inline-block, atomic inline

> As a block-level box in a block formatting context , it is sized like a block box that establishes a formatting context, with an auto inline size calculated as for non-replaced block boxes. As an inline-level box in an inline formatting context , it is sized as an atomic inline-level box (such as an inline-block). In both inline and block formatting contexts, the grid container ’s auto block size is its max-content size. The block layout spec should probably define this, but it isn’t written yet. The max-content size ( min-content size ) of a grid container is the sum of the grid container’s track sizes (including gutters) in the appropriate axis, when the grid is sized under a max-content constraint ( min-content constraint ). 5.3. Scrollable Grid Overflow The overflow property applies to grid containers . Just as it is included in intrinsic sizing (see § 5.2 Sizing Grid Containers ), the grid is also included in a grid container ’s scrollable overflow region . Note: Beware the interaction with padding when the grid container is a scroll container : additional padding is defined to be added to the scrollable overflow rectangle as needed to enable place-content: end alignment of scrollable content. See CSS Overflow 3 § 2.2 Scrollable Overflow 5.4. Limiting Large Grids Since memory is limited, UAs may clamp the possible size of the implicit grid to be within a UA-defined limit (which should accommodate lines in the range [-10000, 10000]), dropping all lines outside that limit. If a grid item is placed outside this limit, its grid area must be clamped to within this limited grid.

**Full spec**: https://www.w3.org/TR/CSS22/visuren.html#inline-boxes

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

