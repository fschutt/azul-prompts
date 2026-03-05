# Spec Paragraph Review: Positioning — paragraph 44/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Positioning** (id: `positioning`): Relative, absolute, fixed positioning

## Source Files to Read

- `layout/src/solver3/fc.rs` (7279 lines)
- `layout/src/solver3/mod.rs` (888 lines)

## Spec Paragraph to Verify

**Source**: Substantive Changes and Bugfixes (from `css-flexbox-1.html`)
**Section ID**: `change-201505-substantive`
**Matched keywords**: position, relative, absolute, top, right, bottom, left

> Defined that an align-self or justify-self value of auto computes to itself on absolutely-positioned elements, for consistency with future extensions of these properties in [CSS-ALIGN-3] . ( Issue 5 ) On absolutely positioned elements, a value of auto computes to itself. On all other elements, a A value of auto for align-self computes to the value of align-items on the element’s parent, or stretch if the element has no parent. Revert change to make percentage margins and padding relative to their own axes; instead allow both behaviors. ( Issue 11 , Issue 16 ) Percentage margins and paddings on flex items are always resolved against their respective dimensions; unlike blocks, they do not always resolve against the inline dimension of their containing block. Percentage margins and paddings on flex items can be resolved against either: their own axis (left/right percentages resolve against width, top/bottom resolve against height), or, the inline axis (left/right/top/bottom percentages all resolve against width) A user agent must choose one of these two behaviors. Note: This variance sucks, but it accurately captures the current state of the world (no consensus among implementations, and no consensus within the CSSWG). It is the CSSWG’s intention that browsers will converge on one of the behaviors, at which time the spec will be amended to require that. Authors should avoid using percentages in paddings or margins on flex items entirely, as they will get different behavior in different browsers. Handle min/max constraints in sizing flex items. Determine the available main and cross space for the flex items. For each dimension, if that dimension of the flex container ’s content box is a definite size , use that; if that dimension of the flex container is being sized under a min or max-content constraint , the available space in that dimension is that constraint; otherwise, subtract the flex container ’s margin, border, and padding from the space available to the flex container in that dimension and use that value.

**Full spec**: https://www.w3.org/TR/CSS22/visuren.html#positioning-scheme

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

