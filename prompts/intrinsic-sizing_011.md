# Spec Paragraph Review: Intrinsic Sizing — paragraph 11/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Intrinsic Sizing** (id: `intrinsic-sizing`): Min-content, max-content, and fit-content

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1730 lines)

## Spec Paragraph to Verify

**Source**: Status of this document (from `css-sizing-3.html`)
**Section ID**: `sotd`
**Matched keywords**: min-content, max-content, fit-content, intrinsic size, extrinsic size

> Additions to column-width “At-risk” is a W3C Process term-of-art, and does not necessarily imply that the feature is in danger of being dropped or delayed. It means that the WG believes the feature may have difficulty being interoperably implemented in a timely manner, and marking it as such allows the WG to drop the feature if necessary when transitioning to the Proposed Rec stage, without having to publish a new Candidate Rec without the feature first. Table of Contents 1 Introduction 1.1 Module interactions 1.2 Value Definitions 2 Terminology 2.1 Auto Box Sizes 2.2 Intrinsic Size Contributions 2.3 Intrinsic Size Constraints 3 Specifying Box Sizes 3.1 Sizing Properties 3.1.1 Preferred Size Properties: the width and height properties 3.1.2 Minimum Size Properties: the min-width and min-height properties 3.1.3 Maximum Size Properties: the max-width and max-height properties 3.2 Sizing Values: the <length-percentage , auto | none , min-content , max-content , and fit-content() values 3.2.1 “Behaving as auto ” 3.2.2 Containing or Excluding Floats 3.3 Box Edges for Sizing: the box-sizing property 3.4 New Column Sizing Values: the min-content , max-content , and fit-content() values 4 Extrinsic Size Determination 4.1 Percentage Sizing 5 Intrinsic Size Determination 5.1 Intrinsic Sizes 5.2 Intrinsic Contributions 5.2.1 Intrinsic Contributions of Percentage-Sized Boxes 5.2.2 Compressible Replaced Elements Changes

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

