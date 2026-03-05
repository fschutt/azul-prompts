# Spec Paragraph Review: Width Calculation — paragraph 41/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Width Calculation** (id: `width-calculation`): Computing widths for different box types

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1730 lines)
- `layout/src/solver3/fc.rs` (7279 lines)

## Spec Paragraph to Verify

**Source**: Substantive Changes and Bugfixes (from `css-flexbox-1.html`)
**Section ID**: `change-201605-substantive`
**Matched keywords**: width, auto, shrink-to-fit

> To prevent empty flex items in shrink-to-fit containers from collapsing to zero even when given a specified size, the specified size is now accounted for in calculating its max-content contribution in § 9.9.3 Flex Item Intrinsic Size Contributions . ( Issue 1435 ) The main-size max-content contribution of a flex item is the larger of its outer max-content size and specified size (its width / height as appropriate, if that is definite ) , clamped by its flex base size as a maximum (if it is not growable) and/or as a minimum (if it is not shrinkable), and then further clamped by its min / max main size properties . Since at least two implementations ended up allowing percentages inside flex items with indefinite flex basis to resolve anyway, removed the condition requiring definite flex basis. ( Issue 1679 ) If a flex item has a definite flex basis and the flex container has a definite main size , its a flex item ’s post-flexing main size is treated as definite (even though it might technically rely on the sizes of indefinite siblings to resolve its flexed main size the indefinite sizes of any flex items in the same line). For ease of implementation, auto value of align-self now computes to itself always. See related previous change requiring this computation for absolutely-positioned elements. ( Issue 440 , Issue 644 ) Computed value: auto computes to parent’s align-items value; otherwise as specified … On absolutely positioned elements, a value of auto computes to itself.

**Full spec**: https://www.w3.org/TR/CSS22/visudet.html#Computing_widths_and_margins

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

