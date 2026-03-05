# Spec Paragraph Review: Box Model — paragraph 43/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Box Model** (id: `box-model`): Content, padding, border, margin calculation

## Source Files to Read

- `layout/src/solver3/geometry.rs` (382 lines)
- `layout/src/solver3/getters.rs` (4213 lines)

## Spec Paragraph to Verify

**Source**: 4. Flex Items (from `css-flexbox-1.html`)
**Section ID**: `flex-items`
**Matched keywords**: content edge, margin edge, margin

> flexbox-table-fixup-001.xhtml (live test) (source) 4.1. Absolutely-Positioned Flex Children As it is out-of-flow, an absolutely-positioned child of a flex container does not participate in flex layout. The cross-axis edges of the static-position rectangle of an absolutely-positioned child of a flex container are the content edges of the flex container . The main-axis edges of the static-position rectangle are where the margin edges of the child would be positioned if it were the sole flex item in the flex container , assuming both the child and the flex container were fixed-size boxes of their used size. (For this purpose, the child’s auto margins are treated as zero.) Tests abspos-autopos-htb-ltr.html (live test) (source) abspos-autopos-htb-rtl.html (live test) (source) abspos-autopos-vlr-ltr.html (live test) (source) abspos-autopos-vlr-rtl.html (live test) (source) abspos-autopos-vrl-ltr.html (live test) (source) abspos-autopos-vrl-rtl.html (live test) (source)

**Full spec**: https://www.w3.org/TR/CSS22/box.html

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

