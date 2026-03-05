# Spec Paragraph Review: Intrinsic Sizing — paragraph 14/50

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

> For width / height , specifies an automatic size ( automatic block size / automatic inline size ). See the relevant layout module for how to calculate this. For min-width / min-height , specifies an automatic minimum size . Unless otherwise defined by the relevant layout module, however, it resolves to a used value of 0 . For backwards-compatibility, the resolved value of this keyword is zero for boxes of all [CSS2] display types : block and inline boxes, inline blocks, and all the table layout boxes. It also resolves to zero when no box is generated. none No limit on the size of the box. min-content Use the min-content size in the relevant axis; for a box’s block size , unless otherwise specified, this is equivalent to its automatic size . max-content Use the max-content size in the relevant axis; for a box’s block size , unless otherwise specified, this is equivalent to its automatic size . fit-content( <length-percentage ) Use the fit-content formula with the available space replaced by the specified argument, i.e. min( max-content , max( min-content , <length-percentage )) , where the <length-percentage argument is resolved exactly as for <length-percentage values standing alone. Negative <length-percentage values are invalid.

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

