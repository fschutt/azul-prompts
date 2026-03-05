# Spec Paragraph Review: Positioning — paragraph 42/50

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

> Flex lines have their size floored at 0. ( Issue 2 ) The used cross-size of the flex line is the larger largest of the numbers found in the previous two steps and zero . Flex items paint like inline blocks rather than blocks. ( Issue 18 ) Flex items paint exactly the same as block-level elements in the normal flow inline blocks [CSS2] . An omitted flex-basis component of the flex shorthand now resolves to 0% instead of 0px . Because percentages resolved against indefinite sizes behave as auto , this gives better behavior in shrink-wrapped flex containers. ( Issue 20 ) When omitted from the flex shorthand, its specified value is 0% the length zero . flex: <positive-number Equivalent to flex: <positive-number 1 0px 0% . Note: This change was reverted . Defined that an unresolvable percentage flex base size is treated as auto . percentage values of flex-basis are resolved against the flex item’s containing block, i.e. its flex container, and if that containing block’s size is indefinite , the result is undefined the same as a main size of auto . Simplified the static position of abspos children of flex containers to be consistent with Grid Layout. ( Issue 6 ) An absolutely-positioned child of a flex container does not participate in flex layout beyond the reordering step. However, if both left and right or both top and bottom are auto ,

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

