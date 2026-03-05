# Spec Paragraph Review: Positioning — paragraph 36/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Positioning** (id: `positioning`): Relative, absolute, fixed positioning

## Source Files to Read

- `layout/src/solver3/fc.rs` (7279 lines)
- `layout/src/solver3/mod.rs` (888 lines)

## Spec Paragraph to Verify

**Source**: Substantive Changes and Bugfixes (from `css-flexbox-1.html`)
**Section ID**: `changes-2014-substantive`
**Matched keywords**: position, absolute, static position, top, right, bottom, left

> Simplified the static position of abspos children of flex containers to be consistent with Grid Layout. ( Issue 6 ) An absolutely-positioned child of a flex container does not participate in flex layout beyond the reordering step. However, if both left and right or both top and bottom are auto , then the used value of those properties are computed from its static position, as follows: If both left and right are auto , the flex item must be positioned so that its main-start or cross-start edge (whichever is in the horizontal axis) is aligned with the static position . If both top and bottom are auto , the flex item must be positioned so that its main-start or cross-start edge (whichever is in the vertical axis) is aligned with the static position . In the main axis , If there is a subsequent in-flow flex item on the same flex line , the static position is the outer main-start edge of that flex item . Otherwise, if there is a preceding in-flow flex item on the same flex line , the static position is the outer main-end edge of that flex item . Otherwise, the static position is determined by the value of justify-content on the flex container as if the static position were represented by a zero-sized flex item.

**Full spec**: https://www.w3.org/TR/CSS22/visuren.html#positioning-scheme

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

