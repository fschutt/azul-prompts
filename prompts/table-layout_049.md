# Spec Paragraph Review: Table Layout — paragraph 49/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Table Layout** (id: `table-layout`): Table formatting context and layout algorithm

## Source Files to Read

- `layout/src/solver3/fc.rs` (7279 lines)

## Spec Paragraph to Verify

**Source**: Substantive Changes and Bugfixes (from `css-flexbox-1.html`)
**Section ID**: `change-201505-substantive`
**Matched keywords**: table, table-cell, caption

> Revert flex shorthand change of omitted flex-basis back to 0 , since that was a hacky way of solving an intrinsic size problem, and isn’t needed (and gives bad results) given a correct implementation of § 9.9 Intrinsic Sizes . ( Issue 13 ) When omitted from the flex shorthand, its specified value is 0 % . flex: <positive-number Equivalent to flex: <positive-number 1 0 % . Changed flex item determination to operate on each element directly, and not on its anonymous wrapper box, if any. ( Issue 6 ) float and clear have no effect on a flex item , float and clear do not create floating or clearance of flex item , and do not take it out-of-flow. However, the float property can still affect box generation by influencing the display property’s computed value. Some values of display trigger the creation of anonymous boxes around the original box. It’s the outermost box—the direct child of the flex container box—that becomes a flex item . For example, given two contiguous child elements with display: table-cell , the anonymous table wrapper box generated around them [CSS2] becomes the flex item . In the case of flex items with display: table , the table wrapper box becomes the flex item , and the order and align-self properties apply to it. The contents of any caption boxes contribute to the calculation of the table wrapper box’s min-content and max-content sizes.

**Full spec**: https://www.w3.org/TR/CSS22/tables.html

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

