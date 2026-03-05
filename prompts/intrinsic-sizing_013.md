# Spec Paragraph Review: Intrinsic Sizing — paragraph 13/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Intrinsic Sizing** (id: `intrinsic-sizing`): Min-content, max-content, and fit-content

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1730 lines)

## Spec Paragraph to Verify

**Source**: Terms defined by this specification (from `css-sizing-3.html`)
**Section ID**: `index-defined-here`
**Matched keywords**: min-content, max-content, fit-content, intrinsic size, automatic size

> automatic size , in § 3.2 available , in § 2 available block space , in § 2 available inline space , in § 2 available space , in § 2 behave as auto , in § 3.2.1 behaves as auto , in § 3.2.1 behaving as auto , in § 3.2.1 border-box , in § 3.3 box-sizing , in § 3.3 content-box , in § 3.3 cyclic percentage , in § 5.2.1 cyclic percentage size , in § 5.2.1 definite , in § 2 definite size , in § 2 Extrinsic sizing , in § 4 fallback , in § 2 fallback size , in § 2 fit-content block size , in § 2.1 fit-content inline size , in § 2.1 fit-content(<length-percentage ) value for column-width , in § 3.4 value for width, min-width, max-width, height, min-height, max-height , in § 3.2 fit-content size , in § 2.1 height (property) , in § 3.1.1 definition of , in § 3.1.1 indefinite , in § 2 indefinite size , in § 2 inner block size , in § 2 inner height , in § 2 inner inline size , in § 2 inner size , in § 2 inner width , in § 2 intrinsic size , in § 2.1 intrinsic size constraint , in § 2.2 intrinsic size contribution , in § 2.2 Intrinsic sizing , in § 5 <length-percentage , in § 3.2 max-content definition of , in § 2.1 value for column-width , in § 3.4 value for width, min-width, max-width, height, min-height, max-height , in § 3.2 max-content block size , in § 2.1 max-content block-size contribution , in § 2.2 max-content constraint , in § 2.3 max-content contribution , in § 2.2 max-content inline size , in § 2.1 max-content inline-size contribution , in § 2.2 max-content size , in § 2.1 max height , in § 3.1.3 max-height , in § 3.1.3 maximum height , in § 3.1.3 maximum size , in § 3.1.3 maximum width , in § 3.1.3 max size , in § 3.1.3 max size property , in § 3.1.2 max width , in § 3.1.3 max-width , in § 3.1.3 min-content definition of , in § 2.1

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

