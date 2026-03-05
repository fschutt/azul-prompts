# Spec Paragraph Review: Table Layout — paragraph 50/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Table Layout** (id: `table-layout`): Table formatting context and layout algorithm

## Source Files to Read

- `layout/src/solver3/fc.rs` (7279 lines)

## Spec Paragraph to Verify

**Source**: 4.3. Flex Item Z-Ordering (from `css-flexbox-1.html`)
**Section ID**: `painting`
**Matched keywords**: table, table-row, table-column

> hittest-overlapping-margin.html (live test) (source) hittest-overlapping-order.html (live test) (source) hittest-overlapping-relative.html (live test) (source) 4.4. Collapsed Items Specifying visibility:collapse on a flex item causes it to become a collapsed flex item , producing an effect similar to visibility:collapse on a table-row or table-column: the collapsed flex item is removed from rendering entirely, but leaves behind a "strut" that keeps the flex line’s cross-size stable. Thus, if a flex container has only one flex line, dynamically collapsing or uncollapsing items may change the flex container ’s main size , but is guaranteed to have no effect on its cross size and won’t cause the rest of the page’s layout to "wobble". Flex line wrapping is re-done after collapsing, however, so the cross-size of a flex container with multiple lines might or might not change. Though collapsed flex items aren’t rendered, they do appear in the formatting structure . Therefore, unlike on display:none items [CSS2] , effects that depend on a box appearing in the formatting structure (like incrementing counters or running animations and transitions) still operate on collapsed items. Tests flexbox_visibility-collapse.html (live test) (source) flexbox_visibility-collapse-line-wrapping.html (live test) (source) In the following example, a sidebar is sized to fit its content. visibility: collapse is used to dynamically hide parts of a navigation sidebar

**Full spec**: https://www.w3.org/TR/CSS22/tables.html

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

