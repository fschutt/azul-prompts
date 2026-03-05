# Spec Paragraph Review: Line Height & Vertical Align — paragraph 43/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Line Height & Vertical Align** (id: `line-height`): Leading, half-leading, and vertical alignment

## Source Files to Read

- `layout/src/text3/glyphs.rs` (569 lines)

## Spec Paragraph to Verify

**Source**: 9.4. Cross Size Determination (from `css-flexbox-1.html`)
**Section ID**: `cross-sizing`
**Matched keywords**: baseline, strut

> Collapse visibility:collapse items. If any flex items have visibility: collapse , note the cross size of the line they’re in as the item’s strut size , and restart layout from the beginning. In this second layout round, when collecting items into lines , treat the collapsed items as having zero main size . For the rest of the algorithm following that step, ignore the collapsed items entirely (as if they were display:none ) except that after calculating the cross size of the lines , if any line’s cross size is less than the largest strut size among all the collapsed items in the line, set its cross size to that strut size . Skip this step in the second layout round. Tests flexbox-collapsed-item-baseline-001.html (live test) (source) flexbox-collapsed-item-horiz-001.html (live test) (source) flexbox-collapsed-item-horiz-002.html (live test) (source) flexbox-collapsed-item-horiz-003.html (live test) (source) Determine the used cross size of each flex item. If a flex item has align-self: stretch , its computed cross size property is auto , and neither of its cross-axis margins are auto , the used outer cross size is the used cross size of its flex line, clamped according to the item’s used min and max cross sizes . Otherwise, the used cross size is the item’s hypothetical cross size . If the flex item has align-self: stretch , redo layout for its contents, treating this used size as its definite cross size so that percentage-sized children can be resolved. Tests table-as-item-cross-size.html (live test) (source)

**Full spec**: https://www.w3.org/TR/CSS22/visudet.html#line-height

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

