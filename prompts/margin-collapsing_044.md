# Spec Paragraph Review: Margin Collapsing — paragraph 44/50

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

> image-items-flake-001.html (live test) (source) The content size suggestion , specified size suggestion , and transferred size suggestion used in this calculation account for the relevant min/max/preferred size properties so that the content-based minimum size does not interfere with any author-provided constraints, and are defined below: specified size suggestion If the item’s preferred main size is definite and not automatic , then the specified size suggestion is that size. It is otherwise undefined. transferred size suggestion If the item has a preferred aspect ratio and its preferred cross size is definite , then the transferred size suggestion is that size (clamped by its minimum and maximum cross sizes if they are definite ), converted through the aspect ratio. It is otherwise undefined. content size suggestion The content size suggestion is the min-content size in the main axis , clamped, if it has a preferred aspect ratio , by any definite minimum and maximum cross sizes converted through the aspect ratio. Tests content-height-with-scrollbars.html (live test) (source) fieldset-as-item-dynamic.html (live test) (source)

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

