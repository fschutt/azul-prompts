# Spec Paragraph Review: Inline Formatting Context — group 41/52

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Inline Formatting Context** (id: `inline-formatting-context`): IFC establishment and inline layout

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `inline-formatting-context:f65029`)

**Source**: 9.1. Horizontal-in-Vertical Composition: the text-combine-upright property (from `css-writing-modes-4.html`)
**Section ID**: `text-combine-upright`
**Matched keywords**: line box, horizontal

> <p あれは10,000円ですよ！</p Example of mis-applied tate-chu-yoko 9.1.1. Text Run Rules To avoid complexity in the rendering and layout, text-combine-upright can only combine plain text: consecutive typographic character units (https://www.w3.org/TR/css-text-3/#typographic-character-unit) that are not interrupted by a box boundary. However, because the property inherits, the UA must ensure that the contents of the box effecting the combination are not part of an otherwise-combinable sequence that happens to begin or end outside the box; if so, then the text is laid out normally, as if text-combine-upright were none . To avoid combining only part of a sequence: if the boundary of a potentially-combinable run is due only to one or more inline box boundaries, the UA must inspect any characters that appear immediately before and immediately after the run, and if these characters would, without the intervening box, form a sequence that would (if it were not too long) combine, then the candidate run does not combine. The above paragraph is at-risk. Comments from implementors are welcome. For example, given the rule tcy { text-combine-upright: digits 4; } if the following markup were given: <tcy 12<span 34</span </tcy no text would combine: the 12 and 34 both share an ancestor with the same text-combine-upright value, and therefore are considered part of a sequence of four combinable digits interrupted by a box boundary. However in these cases: 12<tcy <span 34</span </tcy 12<tcy <span </span 34</tcy 12<tcy 34<span </span </tcy The 34 would combine, because the 12 immediately previous does not share with the 34 an ancestor with a common text-combine-upright , and therefore the 34 is considered to be the entirety of a sequence of two combinable digits. If we used the rule tcy { text-combine-upright: all; } the same results would occur: the first case not combining because 1234 forms a sequence of four combinable characters interrupted by a box boundary, and the second combining 34 because it forms the entirety of a sequence of two combinable characters. Note that the value of text-combine-upright ( all or digits ) only affects which types of typographic character unit (https://www.w3.org/TR/css-text-3/#typographic-character-unit) can be combined and what is the maximum length of a combinable sequence. It does not otherwise change behavior. 9.1.2. Layout Rules When combining text as for text-combine-upright: all , the glyphs of the combined text are bidi-isolated and composed horizontally

**Full spec**: https://www.w3.org/TR/CSS22/visuren.html#inline-formatting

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

