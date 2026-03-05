# Spec Paragraph Review: Intrinsic Sizing — paragraph 19/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Intrinsic Sizing** (id: `intrinsic-sizing`): Min-content, max-content, and fit-content

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1730 lines)

## Spec Paragraph to Verify

**Source**: 3.2. Sizing Values: the <length-percentage , auto | none , min-content , max-content , and fit-content() values (from `css-sizing-3.html`)
**Section ID**: `sizing-values`
**Matched keywords**: min-content, max-content, fit-content, automatic size

> No limit on the size of the box. min-content Use the min-content size in the relevant axis; for a box’s block size , unless otherwise specified, this is equivalent to its automatic size . max-content Use the max-content size in the relevant axis; for a box’s block size , unless otherwise specified, this is equivalent to its automatic size . fit-content( <length-percentage ) Use the fit-content formula with the available space replaced by the specified argument, i.e. min( max-content , max( min-content , <length-percentage )) , where the <length-percentage argument is resolved exactly as for <length-percentage values standing alone. Negative <length-percentage values are invalid. In all cases, the used value is floored to preserve a non-negative inner size . Note: The min-content , max-content , and fit-content() values are new in Level 3. Note: The flex-basis property hereby also gains these new keywords, as its values are defined by reference to < width . Note: This section previously defined stretch and fit-content as keywords representing the stretch-fit size and fit-content size , respectively. These keywords have been deferred to Level 4 (along with an additional contain keyword that behaves similarly to stretch but preserves the preferred aspect ratio , if any)

**Full spec**: https://www.w3.org/TR/css-sizing-3/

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

