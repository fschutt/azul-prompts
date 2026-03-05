# Spec Paragraph Review: Margin Collapsing — paragraph 47/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Margin Collapsing** (id: `margin-collapsing`): Vertical margin collapse rules

## Source Files to Read

- `layout/src/solver3/fc.rs` (7279 lines)

## Spec Paragraph to Verify

**Source**: Clarifications (from `css-flexbox-1.html`)
**Section ID**: `change-201603-clarify`
**Matched keywords**: clearance

> Reworded definition of the auto value to be easier to understand. ( Issue 9 ) On a flex item whose overflow is visible in the main axis , when specified on the flex item’s main-axis min-size property, the following table gives the minimum size … specifies an automatic minimum size . In general, the automatic minimum size … defined below: Slightly reworded the section on determining the static position of absolutely-positioned children to be clearer. Adjusted format of Animatable lines to be clearer about animating keywords. Miscellaneous trivial editorial improvements. Changes since the 14 May 2015 LCWD A Disposition of Comments is also available. Substantive Changes and Bugfixes Revert flex shorthand change of omitted flex-basis back to 0 , since that was a hacky way of solving an intrinsic size problem, and isn’t needed (and gives bad results) given a correct implementation of § 9.9 Intrinsic Sizes . ( Issue 13 ) When omitted from the flex shorthand, its specified value is 0 % . flex: <positive-number Equivalent to flex: <positive-number 1 0 % . Changed flex item determination to operate on each element directly, and not on its anonymous wrapper box, if any. ( Issue 6 ) float and clear have no effect on a flex item , float and clear do not create floating or clearance of flex item ,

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

