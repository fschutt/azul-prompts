# Spec Paragraph Review: Width Calculation — paragraph 40/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Width Calculation** (id: `width-calculation`): Computing widths for different box types

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1730 lines)
- `layout/src/solver3/fc.rs` (7279 lines)

## Spec Paragraph to Verify

**Source**: 2.1. Auto Box Sizes (from `css-sizing-3.html`)
**Section ID**: `auto-box-sizes`
**Matched keywords**: width, auto, shrink-to-fit

> If the available space in a given axis is definite , equal to clamp( min-content size , stretch-fit size , max-content size ) (i.e. max( min-content size , min( max-content size , stretch-fit size )) ). When sizing under a min-content constraint , equal to the min-content size . Otherwise, equal to the max-content size in that axis. Note: This is called the “shrink-to-fit” width in CSS2.1§10.3.5 and CSS Multi-column Layout § 3.4 . intrinsic size A max-content size or min-content size , i.e. a size arising primarily from the size of the content. (Some uses of this term may refer also to sizes derived primarily from one of these two sizes.) Replaced elements frequently derive their intrinsic size from their natural dimensions . 2.2. Intrinsic Size Contributions max-content contribution The size that a box contributes to its containing block ’s max-content size . min-content contribution The size that a box contributes to its containing block ’s min-content size . intrinsic size contribution A max-content contribution , min-content contribution , or similarly-calculated content-based size contribution. Intrinsic size contributions are based on the outer size of the box; for this purpose auto margins are treated as zero. 2.3. Intrinsic Size Constraints max-content constraint A sizing constraint imposed by the box’s containing block that causes it to produce its max-content contribution .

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

