# Spec Paragraph Review: Line Breaking — paragraph 35/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Line Breaking** (id: `line-breaking`): Soft wrap opportunities and line break rules

## Source Files to Read

- `layout/src/text3/knuth_plass.rs` (521 lines)

## Spec Paragraph to Verify

**Source**: 5. Line Breaking and Word Boundaries (from `css-text-3.html`)
**Section ID**: `line-breaking`
**Matched keywords**: line break, overflow-wrap, forced line break

> The overflow-wrap property allows the UA to take a break anywhere in otherwise-unbreakable strings that would otherwise overflow. Note: Unicode Standard Annex #14: Unicode Line Breaking Algorithm defines a baseline behavior for line breaking for all scripts in Unicode, which is expected to be further tailored. [UAX14] More information on line breaking conventions can be found in Requirements for Japanese Text Layout [JLREQ] and Formatting Rules for Japanese Documents [JIS4051] for Japanese, Requirements for Chinese Text Layout [CLREQ] and General Rules for Punctuation [ZHMARK] for Chinese. See also the Internationalization Working Group ’s Language Enablement Index which includes more information on additional languages. [TYPOGRAPHY] Any guidance on additional appropriate references would be much appreciated. 5.1. Line Breaking Details When determining line breaks : The interaction of line breaking and bidirectional text is defined by CSS Writing Modes 4 § 2.4 Applying the Bidirectional Reordering Algorithm and the Unicode Bidirectional Algorithm ( UAX9§3.4 Reordering Resolved Levels in particular). [CSS-WRITING-MODES-4] [UAX9] Preserved segment breaks, and—​regardless of the white-space value—​any Unicode character with the BK and NL line breaking class, must be treated as forced line breaks. [UAX14] Note: The bidi implications of such forced line breaks are defined by the Unicode Bidirectional Algorithm . [UAX9] Except where explicitly defined otherwise (e.g. for line-break: anywhere or overflow-wrap: anywhere ) line breaking behavior defined for the WJ , ZW , GL , and ZWJ Unicode line breaking classes must be honored. [UAX14] UAs that allow wrapping at punctuation other than word separators in writing systems that use them should prioritize breakpoints. (For example, if breaks after slashes are given a lower priority than spaces, the sequence “check /etc” will never break between the "/" and the "e".) As long as care is taken to avoid such awkward breaks,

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

