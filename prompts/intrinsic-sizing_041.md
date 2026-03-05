# Spec Paragraph Review: Intrinsic Sizing — paragraph 41/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Intrinsic Sizing** (id: `intrinsic-sizing`): Min-content, max-content, and fit-content

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1730 lines)

## Spec Paragraph to Verify

**Source**: Substantive Changes and Bugfixes (from `css-flexbox-1.html`)
**Section ID**: `change-201603-substantive`
**Matched keywords**: min-content, max-content, fit-content, intrinsic size

> Define how percentages are handled when calculating intrinsic automatic minimum sizes . ( Issue 3 ) For the purpose of calculating an intrinsic size of the element (e.g. the element’s min-content size ), this value causes the element’s size in that axis to become indefinite (even if e.g. its width property specifies a definite size). Note this means that percentages calculated against this size will be treated as auto . Nonetheless, although this may require an additional layout pass to re-resolve percentages in some cases, this value (like the min-content , max-content , and fit-content values defined in [CSS-SIZING-3] ) does not prevent the resolution of percentage sizes within the item. Switched definite and indefinite to refer to the (more correct) definitions in [CSS-SIZING-3] instead of defining them inline in this module. ( Issue 10 ) Abspos children of a flexbox no longer respond to the order property. ( Issue 12 ) Updated § 8.5 Flex Container Baselines to account for baseline sets and last-baseline alignment . ( Issue 13 )) Clarifications Clarify that spatial navigation modes are allowed to handle order . ( Issue 1 ) User agents, including browsers, accessible technology, and extensions, may offer spatial navigation features. This section does not preclude respecting the order property when determining element ordering in such spatial navigation modes; indeed it would need to be considered for such a feature to work. However a UA that uses order in determining sequential navigation, but does not otherwise account for spatial relationships among elements (as expressed by the various layout features of CSS including and not limited to flex layout),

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

