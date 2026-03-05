# Spec Paragraph Review: Intrinsic Sizing — paragraph 8/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Intrinsic Sizing** (id: `intrinsic-sizing`): Min-content, max-content, and fit-content

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1730 lines)

## Spec Paragraph to Verify

**Source**: Table of Contents (from `css-sizing-3.html`)
**Section ID**: `contents`
**Matched keywords**: min-content, max-content, fit-content, intrinsic size, extrinsic size

> 3.2.1 “Behaving as auto ” 3.2.2 Containing or Excluding Floats 3.3 Box Edges for Sizing: the box-sizing property 3.4 New Column Sizing Values: the min-content , max-content , and fit-content() values 4 Extrinsic Size Determination 4.1 Percentage Sizing 5 Intrinsic Size Determination 5.1 Intrinsic Sizes 5.2 Intrinsic Contributions 5.2.1 Intrinsic Contributions of Percentage-Sized Boxes 5.2.2 Compressible Replaced Elements Changes Recent Changes Additions since CSS Level 2 Acknowledgments Privacy and Security Considerations Conformance Document conventions Conformance classes Partial implementations Implementations of Unstable and Proprietary Features Non-experimental implementations Index Terms defined by this specification Terms defined by reference References Normative References Informative References Property Index Issues Index 1. Introduction This section is not normative. CSS layout has several different concepts of automatic sizing that are used in various layout calculations. This section defines some more precise terminology to help connect the layout behaviors of this spec to the calculations used in other modules, and some new keywords for the width and height properties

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

