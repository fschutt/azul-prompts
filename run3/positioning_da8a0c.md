# Spec Paragraph Review: Positioning — group 32/137

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Positioning** (id: `positioning`): Relative, absolute, fixed positioning

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)
- `layout/src/solver3/mod.rs` (816 lines)

## Spec Paragraph 1 (tag: `positioning:da8a0c`)

**Source**: 3.5.1. (from `css-position-3.html`)
**Section ID**: `resolving-insets`
**Matched keywords**: position, relative, absolute, static position

> Set its end-edge inset property to the static position , and its start-edge inset property to zero. for center (https://www.w3.org/TR/css-align-3/#valdef-self-position-center) alignment Let start distance be the distance from the center of its static-position rectangle to the start edge of its containing block (https://www.w3.org/TR/css-display-4/#containing-block) , and end distance be the distance from the center of its static-position rectangle to the end edge of its containing block . If start distance is less than or equal to end distance , then set the start-edge inset property to zero, and set the end-edge inset property to ( containing block size - 2 × | start distance |); otherwise, set the end-edge inset property to zero and the start-edge inset property to ( containing block size - 2 × | end distance |). For the rules above, ignore overflow alignment (https://www.w3.org/TR/css-align-3/#overflow-alignment) , and treat normal (https://www.w3.org/TR/css-align-3/#valdef-align-self-normal) as start (https://www.w3.org/TR/css-align-3/#valdef-self-position-start) and any baseline (https://www.w3.org/TR/css-align-3/#baseline-alignment) or stretch (https://www.w3.org/TR/css-align-3/#valdef-align-self-stretch) alignment value as its fallback alignment. If these adjustments result in an effective containing block (https://www.w3.org/TR/css-display-4/#containing-block) size in any axis less than zero, then the weaker inset in the affected axis is reduced (possibly becoming negative) to bring that size up to zero. In the case that only one inset is auto , that is the weaker inset (whose opposite inset is the stronger inset ); otherwise the weaker inset is the inset of the end (https://www.w3.org/TR/css-writing-modes-4/#end) edge (where end is interpreted relative to the writing mode (https://www.w3.org/TR/css-writing-modes-4/#writing-mode) of the containing block ). Note: Sizing and positioning of the absolutely positioned box into this inset-modified containing block is as described in § 4 Absolute Positioning Layout Model . If its self-alignment property (https://www.w3.org/TR/css-align-3/#self-alignment-properties) in an axis is normal (https://www.w3.org/TR/css-align-3/#valdef-align-self-normal) , then the resolved value (https://www.w3.org/TR/cssom-1/#resolved-value) of its weaker inset in that axis

**Full spec**: https://www.w3.org/TR/CSS22/visuren.html#positioning-scheme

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

