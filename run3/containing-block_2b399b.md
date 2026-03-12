# Spec Paragraph Review: Containing Block — group 78/80

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Containing Block** (id: `containing-block`): Containing block establishment and resolution

## Source Files to Read

- `layout/src/solver3/mod.rs` (816 lines)

## Spec Paragraph 1 (tag: `containing-block:2b399b`)

**Source**: 9.1. Horizontal-in-Vertical Composition: the text-combine-upright property (from `css-writing-modes-4.html`)
**Section ID**: `text-combine-upright`
**Matched keywords**: ancestor

> Attempt to typeset horizontally each maximal sequence of consecutive ASCII digits (U+0030–U+0039) that has as many or fewer digits than the specified integer such that it takes up the space of a single typographic character unit (https://www.w3.org/TR/css-text-3/#typographic-character-unit) within the vertical line box. If the integer is omitted, it computes to 2. Integers outside the range 2-4 are invalid. In East Asian documents, the text-combine-upright effect is often used to display Latin-based strings such as components of a date or letters of an initialism, always in a horizontal writing mode regardless of the writing mode of the line: Example of horizontal-in-vertical tate-chu-yoko The figure is the result of the rules date { text-combine-upright: digits 2; } and the following markup: <date 平成20年4月16日に</date In Japanese, this effect is known as tate-chu-yoko . The following example shows that applying text-combine-upright: digits 2 to an entire document, rather than to a segment with a known type of numeric content, can have unintended consequences: <p あれは10,000円ですよ！</p Example of mis-applied tate-chu-yoko 9.1.1. Text Run Rules To avoid complexity in the rendering and layout, text-combine-upright can only combine plain text: consecutive typographic character units (https://www.w3.org/TR/css-text-3/#typographic-character-unit) that are not interrupted by a box boundary. However, because the property inherits, the UA must ensure that the contents of the box effecting the combination are not part of an otherwise-combinable sequence that happens to begin or end outside the box; if so, then the text is laid out normally, as if text-combine-upright were none . To avoid combining only part of a sequence: if the boundary of a potentially-combinable run is due only to one or more inline box boundaries, the UA must inspect any characters that appear immediately before and immediately after the run, and if these characters would, without the intervening box, form a sequence that would (if it were not too long) combine, then the candidate run does not combine. The above paragraph is at-risk. Comments from implementors are welcome. For example, given the rule tcy { text-combine-upright: digits 4; } if the following markup were given: <tcy 12<span 34</span </tcy no text would combine: the 12 and 34 both share an ancestor with the same text-combine-upright value, and therefore are considered part of a sequence of four combinable digits interrupted by a box boundary. However in these cases: 12<tcy <span 34</span </tcy 12<tcy <span </span 34</tcy

**Full spec**: https://www.w3.org/TR/CSS22/visudet.html#containing-block-details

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

