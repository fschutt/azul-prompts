# Spec Paragraph Review: Inline-Block — paragraph 24/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Inline-Block** (id: `inline-block`): Inline-block box generation and layout

## Source Files to Read

- `layout/src/solver3/fc.rs` (7279 lines)
- `layout/src/solver3/layout_tree.rs` (2423 lines)

## Spec Paragraph to Verify

**Source**: Changes Since 2019 Candidate Recommendation (from `css-display-3.html`)
**Section ID**: `changes-2019`
**Matched keywords**: inline-block, block container

> Added “unless otherwise specified” to root → initial containing block propagation, since there are some regrettable special exceptions for the HTML body element. Changes Prior to Candidate Recommendation Status A Disposition of Comments is available. Changes since the 20 April 2018 Working Draft include: Elements with display: contents that behave as display: none now compute to display: none . ( Issue 2755 ) Distinguished “new” formatting context from independent formatting context since certain formatting contexts layer. ( Issue 2597 , Issue 1457 ) Defined that block boxes that establish an independent formatting context have a used display of flow-root , to provide an easier point of reference. ( Issue 1550 ) Clarified that display is not animatable (as opposed to discretely animatable). ( Issue 2938 ) Minor editorial fixes. Changes since the 20 July 2017 Working Draft include: Tightened up rules for the blockification of inline-block / inline flow-root to ensure compatibility with CSS2. ( Issue 1246 ) Updated handling of run-in flow-root to match. ( Issue 1715 ) Adjusted grammar of display to list the list-item keyword last. This affects the expected serialization order. ( Issue 1621 ) Added better definition of interaction between block formatting contexts and inline formatting contexts in block containers that establish inline formatting contexts. ( Issue 1553 ) More clearly defined the way property values are reflected between an element and its boxes (in the case of an element generating multiple boxes). ( Issue 1643 ) Clarified that empty text objects are ignored for CSS rendering. ( Issue 1808 ) Clarified that display has no effect on document semantics, since this is a common bug in UAs.

**Full spec**: https://www.w3.org/TR/CSS22/visuren.html#inline-boxes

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

