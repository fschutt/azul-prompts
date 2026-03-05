# Spec Paragraph Review: Width Calculation — paragraph 38/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Width Calculation** (id: `width-calculation`): Computing widths for different box types

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1730 lines)
- `layout/src/solver3/fc.rs` (7279 lines)

## Spec Paragraph to Verify

**Source**: 9.8. Definite and Indefinite Sizes (from `css-flexbox-1.html`)
**Section ID**: `definite-sizes`
**Matched keywords**: width, auto, shrink-to-fit

> stretch-obeys-min-max-003.html (live test) (source) Note: This means that within flex layout , “definite” sizes can require performing layout. This was done to allow percentages inside of flex items to resolve where authors expected them to resolve. 9.9. Intrinsic Sizes The intrinsic sizing of a flex container is used to produce various types of content-based automatic sizing, such as shrink-to-fit logical widths (which use the fit-content formula) and content-based logical heights (which use the max-content size ). For these computations, auto margins on flex items are treated as 0 . See [CSS-SIZING-3] for a definition of the terms in this section. Tests flexbox-gap-position-absolute.html (live test) (source) gap-001-lr.html (live test) (source) gap-001-ltr.html (live test) (source) gap-001-rl.html (live test) (source) gap-001-rtl.html (live test) (source) gap-002-lr.html (live test) (source) gap-002-ltr.html (live test) (source)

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

