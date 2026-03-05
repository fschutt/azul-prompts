# Spec Paragraph Review: Block Formatting Context — paragraph 21/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Block Formatting Context** (id: `block-formatting-context`): BFC establishment and block layout

## Source Files to Read

- `layout/src/solver3/fc.rs` (7279 lines)

## Spec Paragraph to Verify

**Source**: 3. Flex Containers: the flex and inline-flex display values (from `css-flexbox-1.html`)
**Section ID**: `flex-containers`
**Matched keywords**: block formatting context, vertical

> inline-flexbox-wrap-vertically-width-calculation.html (live test) (source) inline-flex-editing-crash.html (live test) (source) inline-flex-editing-with-updating-text-crash.html (live test) (source) inline-flex-frameset-main-axis-crash.html (live test) (source) inline-flex.html (live test) (source) inline-flex-min-content-height.html (live test) (source) flexbox_computedstyle_display-inline.html (live test) (source) intrinsic-width-orthogonal-writing-mode.html (live test) (source) A flex container establishes a new flex formatting context for its contents. This is the same as establishing a block formatting context, except that flex layout is used instead of block layout. For example, floats do not intrude into the flex container, and the flex container’s margins do not collapse with the margins of its contents. Flex containers form a containing block for their contents exactly like block containers do . [CSS2] The overflow property applies to flex containers .

**Full spec**: https://www.w3.org/TR/CSS22/visuren.html#block-formatting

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

