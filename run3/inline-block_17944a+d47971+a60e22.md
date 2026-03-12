# Spec Paragraph Review: Inline-Block — group 8/11

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Inline-Block** (id: `inline-block`): Inline-block box generation and layout

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)
- `layout/src/solver3/layout_tree.rs` (2352 lines)

## Spec Paragraph 1 (tag: `inline-block:17944a`)

**Source**: 7.3.3. Auto-sizing Other Orthogonal Flow Roots (from `css-writing-modes-4.html`)
**Section ID**: `orthogonal-layout`
**Matched keywords**: block container

> In order to limit the length of lines, block containers have special auto-sizing behavior (defined above ) when their available inline space (https://www.w3.org/TR/css-sizing-3/#available) is infinite (which typically occurs when they establish an orthogonal flow ).

## Spec Paragraph 2 (tag: `inline-block:d47971`)

**Source**: 2.2. Embeddings and Overrides: the unicode-bidi property (from `css-writing-modes-4.html`)
**Section ID**: `unicode-bidi`
**Matched keywords**: block container

> This value behaves as isolate except that for the purposes of the Unicode bidirectional algorithm, the base directionality of each of the box’s bidi paragraphs (if a block container) or isolated sequences (if an inline) is determined by following the heuristic in rules P2 and P3 of the Unicode bidirectional algorithm (rather than by using the direction property of the box).

## Spec Paragraph 3 (tag: `inline-block:a60e22`)

**Source**: 7.3.3. Auto-sizing Other Orthogonal Flow Roots (from `css-writing-modes-4.html`)
**Section ID**: `orthogonal-layout`
**Matched keywords**: block container

> Other layout models simply lay out into the infinite available inline space (https://www.w3.org/TR/css-sizing-3/#available) at their max-content size (https://www.w3.org/TR/css-sizing-3/#max-content) . However, they pass through the infinite available inline space to block containers they contain, possibly triggering that special auto-sizing behavior on those block containers even though they do not themselves establish an orthogonal flow .

**Full spec**: https://www.w3.org/TR/CSS22/visuren.html#inline-boxes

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

