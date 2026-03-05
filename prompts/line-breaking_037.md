# Spec Paragraph Review: Line Breaking — paragraph 37/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Line Breaking** (id: `line-breaking`): Soft wrap opportunities and line break rules

## Source Files to Read

- `layout/src/text3/knuth_plass.rs` (521 lines)

## Spec Paragraph to Verify

**Source**: Recent Changes (from `css-text-3.html`)
**Section ID**: `recent-changes`
**Matched keywords**: line break, soft wrap, hyphenation

> Corrected the Computed Value line for text-align-last . ( Issue 7331 ) Disambiguate soft wrap opportunities around replaced elements. ( Issue 9964 ) For soft wrap opportunities defined by the boundary between two characters or atomic inlines , the white-space property on the nearest common ancestor of the two characters controls breaking; The following normative changes have been made since the February 2023 Candidate Recommendation Draft . Update Appendix G: Small Kana Mappings to Unicode 15.0. ( Issue 8442 ) Non-tailorable Unicode line breaking controls other than NBSP take precedence over our rule about atomic inlines. ( Issue 8972 ) For Web-compatibility there is a soft wrap opportunity before and after each replaced element or other atomic inline , even when adjacent to a character that would normally suppress them, such as including U+00A0 NO-BREAK SPACE. However, with the exception of U+00A0 NO-BREAK SPACE, there must be no soft wrap opportunity between atomic inlines and adjacent characters belonging to the Unicode GL, WJ, or ZWJ line breaking classes. [UAX14] The following normative changes have been made since the December 2020 Candidate Recommendation . Allow hanging-punctuation: first to hang U+300 IDEOGRAPHIC SPACE in order to accommodate plaintext indentation habits. ( Issue 2462 ) first An opening bracket , or quote , or ideographic space at the start of the first formatted line of an element hangs . This applies to all characters in the Unicode categories Ps, Pf, Pi plus the ASCII quote marks U+0027 ' APOSTROPHE and U+0022 " QUOTATION MARK plus the ASCII quote marks U+0027 ' APOSTROPHE and U+0022 " QUOTATION MARK and the IDEOGRAPHIC SPACE U+3000 . Define that distribute computes to inter-character , rather than merely behave the same; allow distribute to be implemented as a legacy value alias , since this is easier for some engines and does not matter for compatibility. ( Issue 6156 , Issue 7322 ) Clarify that language-specific hyphenation rules also apply to explicit hyphenation opportunities .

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

