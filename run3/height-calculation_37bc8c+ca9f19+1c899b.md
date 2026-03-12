# Spec Paragraph Review: Height Calculation — group 21/30

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Height Calculation** (id: `height-calculation`): Computing heights for different box types

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)
- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `height-calculation:37bc8c`)

**Source**: 4.1. Percentage Sizing (from `css-sizing-3.html`)
**Section ID**: `percentage-sizing`
**Matched keywords**: height

> the <img would be 15em tall = 50% of the <figure ’s height (which is itself definite because it’s a percentage resolved against a definite length)

## Spec Paragraph 2 (tag: `height-calculation:ca9f19`)

**Source**: 5.2.1. Intrinsic Contributions of Percentage-Sized Boxes (from `css-sizing-3.html`)
**Section ID**: `cyclic-percentage-contribution`
**Matched keywords**: height

> Then, since the percentage could originally resolve against the (100px) height, it now resolves against the 180px height, so the <aside ends up being 90px tall.

## Spec Paragraph 3 (tag: `height-calculation:1c899b`)

**Source**: 3.1.1. Preferred Size Properties: the width and height properties (from `css-sizing-3.html`)
**Section ID**: `preferred-size-properties`
**Matched keywords**: height

> The width and height ( physical (https://www.w3.org/TR/css-writing-modes-4/#physical) ) properties specify the preferred width and height of the box, respectively.

**Full spec**: https://www.w3.org/TR/CSS22/visudet.html#Computing_heights_and_margins

## Instructions

1. Read the source files above
2. For EACH spec paragraph, find the code that implements (or should implement) what it describes
3. Check:
   - Is the requirement from each paragraph implemented at all?
   - If yes, does the implementation match the spec exactly?
   - Are edge cases from the paragraphs handled?
   - Are there TODO/FIXME/HACK comments near the relevant code?

## Response Format

For EACH paragraph, respond with:

**PARAGRAPH N** (tag: `<tag>`):

**IMPLEMENTED**: yes | partially | no

**LOCATION**: file:line where this is (or should be) implemented

**VERDICT**: `PASS` | `MINOR_ISSUES` | `NEEDS_CHANGES` | `NOT_IMPLEMENTED`

**DETAILS**: Explain what the code does vs what the paragraph requires.
Quote specific lines. If there are issues, describe the fix.

