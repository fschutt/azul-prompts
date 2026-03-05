# Spec Paragraph Review: Intrinsic Sizing — paragraph 35/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Intrinsic Sizing** (id: `intrinsic-sizing`): Min-content, max-content, and fit-content

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1730 lines)

## Spec Paragraph to Verify

**Source**: 5.2.2. Compressible Replaced Elements (from `css-sizing-3.html`)
**Section ID**: `min-content-zero`
**Matched keywords**: min-content, max-content, fit-content, intrinsic size

> select , textarea , progress , meter , marquee . Tracking web-compat & implementation progress of applying this to max-width/height in Issue 6348 . [Issue #6348] Changes Recent Changes Changes since the 18 December 2020 Working Draft include: Fixed various errors in definition of max-content sizes of replaced elements in § 5.1 Intrinsic Sizes . ( Issue 6072 ) Added missing statement handling min-content constraint to definition of fit-content size . Renamed replaced element “intrinsic” dimensions to “natural” dimensions in order to avoid confusion with intrinsic sizes (see Issue 4961 ). Various other minor editorial fixes and improvements. Major changes since the 22 May 2019 Working Draft include: Defined that min-content and max-content do not necessarily behave the same as the property’s initial value if otherwise specified (by the relevant layout module). ( Issue 3973 ) Switched intrinsic contribution of fit-content() to treat its argument as that argument would be treated alone for intrinsic contribution calculations and resolve the fit-content formula accordingly, rather than having special behavior for fit-content() resolution when calculating intrinsic contributions. ( Issue 3731 ) Changed the max-content size of replaced boxes without an intrinsic size to use their minimum size in place of ICB or 300px×150px only when it is a <length , see § 5.1 Intrinsic Sizes . ( Issue 4217 ) Switched default sizing of an object with a natural aspect ratio to use the ICB size instead of 300px×150px. ( Issue 4218 ) Defined preferred aspect ratio and used it in place of “intrinsic aspect ratio” where appropriate.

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

