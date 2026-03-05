# Spec Paragraph Review: Box Model — paragraph 8/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Box Model** (id: `box-model`): Content, padding, border, margin calculation

## Source Files to Read

- `layout/src/solver3/geometry.rs` (382 lines)
- `layout/src/solver3/getters.rs` (4213 lines)

## Spec Paragraph to Verify

**Source**: Substantive Changes and Bugfixes (from `css-flexbox-1.html`)
**Section ID**: `change-201605-substantive`
**Matched keywords**: content edge, margin, padding, border

> Change flex items in orthogonal flows and flex items without a baseline to both synthesize their alignment baseline from the flex item ’s border box. ( Issue 373 ) Fix main/cross error in definition of cross-axis baseline set . ( Issue 792 ) Otherwise, the flex container has no first/last main cross -axis baseline set… Restore accidentally-deleted text about tables as flex items. See anonymous box change . ( Issue 547 ) In the case of flex items with display: table , the table wrapper box becomes the flex item , and the order and align-self properties apply to it. The contents of any caption boxes contribute to the calculation of the table wrapper box’s min-content and max-content sizes. However, like width and height , the flex longhands apply to the table box as follows: the flex item ’s final size is calculated by performing layout as if the distance between the table wrapper box’s edges and the table box’s content edges were all part of the table box’s border+padding area, and the table box were the flex item . Clarified that auto margins are treated as zero for the purpose of calculating a absolutely-positioned flex container child’s static position. ( Issue 665 ) For this purpose, a value of align-self: auto is treated identically to start , and auto margins are treated as zero . When clamping by the max main size property in the calculation of the flex container’s intrinsic size , be sure to floor by the min main size property . ( Issue 361 ) Within each line, find the largest max-content flex fraction among all the flex items . Add each item’s flex base size to the product of its flex grow factor (or scaled flex shrink factor , if the chosen max-content flex fraction was negative)

**Full spec**: https://www.w3.org/TR/CSS22/box.html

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

