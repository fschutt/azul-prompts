# Spec Paragraph Review: Line Breaking — paragraph 7/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Line Breaking** (id: `line-breaking`): Soft wrap opportunities and line break rules

## Source Files to Read

- `layout/src/text3/knuth_plass.rs` (521 lines)

## Spec Paragraph to Verify

**Source**: 5.1. Line Breaking Details (from `css-text-3.html`)
**Section ID**: `line-break-details`
**Matched keywords**: line break, soft wrap, word-break, overflow-wrap, forced line break

> Except where explicitly defined otherwise (e.g. for line-break: anywhere or overflow-wrap: anywhere ) line breaking behavior defined for the WJ , ZW , GL , and ZWJ Unicode line breaking classes must be honored. [UAX14] UAs that allow wrapping at punctuation other than word separators in writing systems that use them should prioritize breakpoints. (For example, if breaks after slashes are given a lower priority than spaces, the sequence “check /etc” will never break between the "/" and the "e".) As long as care is taken to avoid such awkward breaks, allowing breaks at appropriate punctuation other than word separators is recommended, as it results in more even-looking margins, particularly in narrow measures. The UA may use the width of the containing block, the text’s language, the line-break value, and other factors in assigning priorities: CSS does not define prioritization of soft wrap opportunities . Prioritization of word separators is not expected, however, if word-break: break-all is specified (since this value explicitly requests line breaking behavior not based on breaking at word separators )—​and is forbidden under line-break: anywhere . Out-of-flow elements and inline element boundaries do not introduce a forced line break or soft wrap opportunity in the flow. For Web-compatibility there is a soft wrap opportunity before and after each replaced element or other atomic inline , even when adjacent to a character that would normally suppress them, including U+00A0 NO-BREAK SPACE. However, with the exception of U+00A0 NO-BREAK SPACE, there must be no soft wrap opportunity between atomic inlines and adjacent characters belonging to the Unicode GL, WJ, or ZWJ line breaking classes. [UAX14] For soft wrap opportunities created by characters that disappear at the line break (e.g. U+0020 SPACE), properties on the box directly containing that character control the line breaking at that opportunity. For soft wrap opportunities defined by the boundary between two characters or atomic inlines , the white-space property on the nearest common ancestor of the two characters controls breaking; which elements’ line-break , word-break , and overflow-wrap properties control the determination of soft wrap opportunities at such boundaries is undefined in Level 3. For soft wrap opportunities before the first or after the last character of a box,

**Full spec**: https://www.w3.org/TR/css-text-3/#line-breaking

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

