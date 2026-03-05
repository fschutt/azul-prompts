# Spec Paragraph Review: White Space Processing — paragraph 28/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**White Space Processing** (id: `white-space-processing`): Collapsing, trimming, and segment break handling

## Source Files to Read

- `layout/src/solver3/fc.rs` (7279 lines)
- `layout/src/text3/default.rs` (850 lines)

## Spec Paragraph to Verify

**Source**: 5.3. Line Breaking Strictness: the line-break property (from `css-text-3.html`)
**Section ID**: `line-break-property`
**Matched keywords**: white-space, preserved

> preserved white space at the end/start of the line is discarded ( normal , pre-line ) wrapping is forbidden altogether ( nowrap , pre ) the preserved white space hang ( pre-wrap ). When it does have an effect on preserved white space , with white-space: break-spaces , it allows breaking before the first space of a sequence, which break-spaces on its own does not. CSS distinguishes between four levels of strictness in the rules for text wrapping. The precise set of rules in effect for each of loose , normal , and strict is up to the UA and should follow language conventions. However, for these three keywords, this specification does require that: The following breaks are forbidden in strict line breaking and allowed in normal and loose : breaks before Japanese small kana or the Katakana-Hiragana prolonged sound mark, i.e. characters from the Unicode line breaking class CJ . [UAX14] The following breaks are allowed for normal and loose line breaking if the writing system is Chinese or Japanese , and are otherwise forbidden: breaks before certain CJK hyphen-like characters: 〜 U+301C, ゠ U+30A0 The following breaks are allowed for loose line breaking if the preceding character belongs to the Unicode line breaking class ID [UAX14] (including when the preceding character is treated as ID due to word-break: break-all ), and are otherwise forbidden: breaks before hyphens: ‐ U+2010, – U+2013 The following breaks are forbidden for normal and strict line breaking and allowed in loose :

**Full spec**: https://www.w3.org/TR/css-text-3/#white-space-processing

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

