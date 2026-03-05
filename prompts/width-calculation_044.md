# Spec Paragraph Review: Width Calculation — paragraph 44/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Width Calculation** (id: `width-calculation`): Computing widths for different box types

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1730 lines)
- `layout/src/solver3/fc.rs` (7279 lines)

## Spec Paragraph to Verify

**Source**: Changes since the 16 October 2017 CR (from `css-flexbox-1.html`)
**Section ID**: `changes-20171016`
**Matched keywords**: width, auto, shrink-to-fit

> Editorial improvements to the automatic minimum size . ( Issue 2385 ) Some minor editorial fixes and clarifications, including updates to vocabulary to match updates to other CSS modules. Changes since the 26 May 2016 CR A Disposition of Comments is also available. Substantive Changes and Bugfixes To allow flex factors to actually represent absolute ratios of flex item sizes as was originally intended (see various examples), removed the flooring of content-box sizes at zero for the purpose of finding the item’s flex base size , since this type of ratio requires a flex base size of zero, which would otherwise only be possible if margins, borders, and padding are also all zero. (The flooring remains in effect, alongside the min and max size constraints, in calculating the hypothetical and final sizes of the item.) ( Issue 316 ) When determining the flex base size , the item’s min and max main size properties are ignored (no clamping occurs). Furthermore, the sizing calculations that floor the content box size at zero when applying box-sizing are also ignored. (For example, an item with a specified size of zero, positive padding, and box-sizing: border-box will have an outer flex base size of zero—​and hence a negative inner flex base size .) The hypothetical main size is the item’s flex base size clamped according to its min and max main size properties (and flooring the content box size at zero) . Fix min/max violations. Clamp each non-frozen item’s target main size by its min and max main size properties and floor its content-box size at zero . If the item’s target main size was made smaller by this, it’s a max violation. If the item’s target main size was made larger by this, To prevent empty flex items in shrink-to-fit containers from collapsing to zero even when given a specified size, the specified size is now accounted for in calculating its max-content contribution in § 9.9.3 Flex Item Intrinsic Size Contributions . ( Issue 1435 ) The main-size max-content contribution of a flex item is the larger of its outer max-content size and specified size (its width / height as appropriate, if that is definite )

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

