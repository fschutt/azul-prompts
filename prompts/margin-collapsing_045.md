# Spec Paragraph Review: Margin Collapsing — paragraph 45/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Margin Collapsing** (id: `margin-collapsing`): Vertical margin collapse rules

## Source Files to Read

- `layout/src/solver3/fc.rs` (7279 lines)

## Spec Paragraph to Verify

**Source**: 4.5. Automatic Minimum Size of Flex Items (from `css-flexbox-1.html`)
**Section ID**: `min-size-auto`
**Matched keywords**: through

> aspect-ratio-intrinsic-size-007.html (live test) (source) aspect-ratio-intrinsic-size-008.html (live test) (source) aspect-ratio-intrinsic-size-009.html (live test) (source) aspect-ratio-intrinsic-size-010.html (live test) (source) aspect-ratio-transferred-max-size.html (live test) (source) flex-item-content-is-min-width-max-content.html (live test) (source) 5. Ordering and Orientation The contents of a flex container can be laid out in any direction and in any order. This allows an author to trivially achieve effects that would previously have required complex or fragile methods, such as hacks using the float and clear properties. This functionality is exposed through the flex-direction , flex-wrap , and order properties. Note: The reordering capabilities of flex layout intentionally affect only the visual rendering , leaving speech order and navigation based on the source order. This allows authors to manipulate the visual presentation while leaving the source order intact for non-CSS UAs and for linear models such as speech and sequential navigation. See CSS Display 3 § 3.1 Reordering and Accessibility and the Flex Layout Overview for examples

**Full spec**: https://www.w3.org/TR/CSS22/box.html#collapsing-margins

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

