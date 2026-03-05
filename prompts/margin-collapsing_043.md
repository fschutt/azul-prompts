# Spec Paragraph Review: Margin Collapsing — paragraph 43/50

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

> Clarified that fit-content() is not affected by stretch align-content / justify-content . ( Issue 1732 ) Represents the formula min( max-content , max( auto , argument )) , which is calculated like similar to auto (i.e. minmax(auto, max-content) ) , except that the track size is clamped at argument if it is greater than the auto minimum. Clarified definition of minimum contribution . ( Issue #507 ) Otherwise, set its base size to the maximum of its items’ minimum contributions : . The minimum contribution of an item is the value specified by its respective outer size that would result from assuming the item’s min-width or min-height value (whichever matches the relevant axis) as its specified size if its specified size ( width or height , whichever matches the relevant axis) is auto , or else the item’s min-content contribution . Clarified that the space allotted through distributed alignment is part of the gutter, and collapses with it. ( Issue #1140 ) A collapsed track is treated as having a fixed track sizing function of 0px , and the gutters on either side of it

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

