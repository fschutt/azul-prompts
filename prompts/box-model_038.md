# Spec Paragraph Review: Box Model — paragraph 38/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Box Model** (id: `box-model`): Content, padding, border, margin calculation

## Source Files to Read

- `layout/src/solver3/geometry.rs` (382 lines)
- `layout/src/solver3/getters.rs` (4213 lines)

## Spec Paragraph to Verify

**Source**: 8.1. Aligning with auto margins (from `css-flexbox-1.html`)
**Section ID**: `auto-margins`
**Matched keywords**: margin, padding, border

> Overflowing boxes ignore their auto margins and overflow in the end direction. Tests auto-height-column-with-border-and-padding.html (live test) (source) auto-height-with-flex.html (live test) (source) auto-margins-001.html (live test) (source) auto-margins-002.html (live test) (source) auto-margins-003.html (live test) (source) flexbox-margin-auto-horiz-001.xhtml (live test) (source) flexbox-margin-auto-horiz-002.xhtml (live test) (source) flexbox_margin-auto.html (live test) (source) flexbox_margin-auto-overflow.html (live test) (source) Note: If free space is distributed to auto margins, the alignment properties will have no effect in that dimension because the margins will have stolen all the free space left over after flexing.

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

