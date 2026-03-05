# Spec Paragraph Review: Margin Collapsing — paragraph 50/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Margin Collapsing** (id: `margin-collapsing`): Vertical margin collapse rules

## Source Files to Read

- `layout/src/solver3/fc.rs` (7279 lines)

## Spec Paragraph to Verify

**Source**: Clarifications (from `css-grid-1.html`)
**Section ID**: `clarify-2016`
**Matched keywords**: through

> Clarified definition of minimum contribution . ( Issue #507 ) Otherwise, set its base size to the maximum of its items’ minimum contributions : . The minimum contribution of an item is the value specified by its respective outer size that would result from assuming the item’s min-width or min-height value (whichever matches the relevant axis) as its specified size if its specified size ( width or height , whichever matches the relevant axis) is auto , or else the item’s min-content contribution . Clarified that the space allotted through distributed alignment is part of the gutter, and collapses with it. ( Issue #1140 ) A collapsed track is treated as having a fixed track sizing function of 0px , and the gutters on either side of it —​including any space allotted through distributed alignment —​ collapse . See also changes to CSS Box Alignment : Alignment Subject(s): The non- collapsed grid tracks in the appropriate axis. The grid tracks in the appropriate axis, with any spacing inserted between tracks added to the relevant gutters , and treating collapsed gutters as a single opportunity for space insertion. Changed description of flexible length to use “leftover space” instead of “free space” to avoid mixing up concepts under the same name. ( Issue #1120 ) Clarified that the Maximize Tracks step grows the base sizes of the tracks.

**Full spec**: https://www.w3.org/TR/CSS22/box.html#collapsing-margins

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

