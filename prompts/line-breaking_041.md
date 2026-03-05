# Spec Paragraph Review: Line Breaking — paragraph 41/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Line Breaking** (id: `line-breaking`): Soft wrap opportunities and line break rules

## Source Files to Read

- `layout/src/text3/knuth_plass.rs` (521 lines)

## Spec Paragraph to Verify

**Source**: 5.4. Hyphenation: the hyphens property (from `css-text-3.html`)
**Section ID**: `hyphenation`
**Matched keywords**: line break, overflow-wrap, hyphenation

> Words are only hyphenated where there are characters inside the word that explicitly suggest hyphenation opportunities . The UA must use the appropriate language-specific hyphenation character(s) and should apply any appropriate spelling changes just as for automatic hyphenation at the same point. In Unicode, U+00AD is a conditional "soft hyphen" and U+2010 is an unconditional hyphen. Unicode Standard Annex #14 describes the role of soft hyphens in Unicode line breaking. [UAX14] In HTML, &shy; represents the soft hyphen character, which suggests a hyphenation opportunity. ex &shy; ample auto Words may be broken at hyphenation opportunities determined automatically by a language-appropriate hyphenation resource in addition to those indicated explicitly by a conditional hyphen. Automatic hyphenation opportunities elsewhere within a word must be ignored if the word contains a conditional hyphen (&shy; or U+00AD SOFT HYPHEN), in favor of the conditional hyphen(s). However, if, even after breaking at such opportunities, a portion of that word is still too long to fit on one line, an automatic hyphenation opportunity may be used. Correct automatic hyphenation requires a hyphenation resource appropriate to the language of the text being broken. The UA must therefore only automatically hyphenate text for which the content language is known and for which it has an appropriate hyphenation resource. Authors should correctly tag their content’s language (e.g. using the HTML lang attribute or XML xml:lang attribute) in order to obtain correct automatic hyphenation. The UA may use language-tailored heuristics to exclude certain words from automatic hyphenation. For example, a UA might try to avoid hyphenation in proper nouns by excluding words matching certain capitalization and punctuation patterns. Such heuristics are not defined by this specification. (Note that such heuristics will need to vary by language: English and German, for example, have very different capitalization conventions.) For the purpose of the hyphens property, what constitutes a “word” is UA-dependent. However, inline element boundaries and out-of-flow elements must be ignored when determining word boundaries. Any glyphs shown due to hyphenation at a hyphenation opportunity created by a conditional hyphen character (such as U+00AD SOFT HYPHEN) are represented by that character and are styled according to the properties applied to it. When shaping scripts such as Arabic are allowed to break within words due to hyphenation, the characters must still be shaped as if the word were not broken (see § 5.6 Shaping Across Intra-word Breaks ). For example, if the Uyghur word “داميدى” were hyphenated, it would appear as not as . 5.5. Overflow Wrapping: the overflow-wrap / word-wrap property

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

