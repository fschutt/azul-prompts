# Spec Paragraph Review: Block Formatting Context — paragraph 30/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Block Formatting Context** (id: `block-formatting-context`): BFC establishment and block layout

## Source Files to Read

- `layout/src/solver3/fc.rs` (7279 lines)

## Spec Paragraph to Verify

**Source**: 5.1. Establishing Grid Containers: the grid and inline-grid display values (from `css-grid-1.html`)
**Section ID**: `grid-containers`
**Matched keywords**: block formatting context, vertical

> This value causes an element to generate a grid container box that is block-level when placed in flow layout . inline-grid This value causes an element to generate a grid container box that is inline-level when placed in flow layout . A grid container establishes an independent grid formatting context for its contents. This is the same as establishing an independent block formatting context , except that grid layout is used instead of block layout: floats do not intrude into the grid container, and the grid container’s margins do not collapse with the margins of its contents. The contents of a grid container are laid out into a grid , with grid lines forming the boundaries of each grid items ’ containing block. Grid containers are not block containers, and so some properties that were designed with the assumption of block layout don’t apply in the context of grid layout. In particular: float and clear have no effect on a grid item . However, the float property still affects the computed value of display on children of a grid container, as this occurs before grid items are determined. vertical-align has no effect on a grid item. the ::first-line and ::first-letter pseudo-elements do not apply to grid containers , and grid containers do not contribute a first formatted line or first letter to their ancestors. If an element’s specified display is inline-grid and the element is floated or absolutely positioned, the computed value of display is grid . The table in CSS 2.1 Chapter 9.7 is thus amended to contain an additional row, with inline-grid in the "Specified Value" column and grid in the "Computed Value" column.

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

