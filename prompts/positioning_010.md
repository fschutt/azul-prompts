# Spec Paragraph Review: Positioning — paragraph 10/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Positioning** (id: `positioning`): Relative, absolute, fixed positioning

## Source Files to Read

- `layout/src/solver3/fc.rs` (7279 lines)
- `layout/src/solver3/mod.rs` (888 lines)

## Spec Paragraph to Verify

**Source**: 4.1. Absolutely-Positioned Flex Children (from `css-flexbox-1.html`)
**Section ID**: `abspos-items`
**Matched keywords**: position, relative, absolute, offset, top, right, bottom, left

> flexbox_stf-abspos.html (live test) (source) flex-item-position-relative-001.html (live test) (source) The effect of this is that if you set, for example, align-self: center; on an absolutely-positioned child of a flex container , auto offsets on the child will center it in the flex container’s cross axis . 4.2. Flex Item Margins and Paddings The margins of adjacent flex items do not collapse . Percentage margins and paddings on flex items , like those on block boxes , are resolved against the inline size of their containing block , e.g. left/right/top/bottom percentages all resolve against their containing block ’s width in horizontal writing modes . Auto margins expand to absorb extra space in the corresponding dimension. They can be used for alignment, or to push adjacent flex items apart. See Aligning with auto margins . Tests empty-flex-box-and-margin-collapsing.html (live test) (source) flex-container-margin.html (live test) (source) flexitem-no-margin-collapsing.html (live test) (source) flex-margin-no-collapse.html (live test) (source)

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

