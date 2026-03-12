# Spec Paragraph Review: Overflow — group 100/144

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Overflow** (id: `overflow`): Overflow clipping, scrolling, and BFC establishment

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)
- `layout/src/solver3/getters.rs` (4632 lines)
- `css/src/props/layout/overflow.rs` (345 lines)

## Relevant Types

- `css/src/props/layout/overflow.rs:13` — enum LayoutOverflow
- `css/src/props/layout/overflow.rs:149` — enum StyleScrollbarGutter
- `css/src/props/layout/overflow.rs:236` — struct StyleOverflowClipMargin

## Spec Paragraph 1 (tag: `overflow:53a97f`)

**Source**: 5.2. Breaking Rules for Letters: the word-break property (from `css-text-3.html`)
**Section ID**: `word-break-property`
**Matched keywords**: overflow, auto

> < h1 窓ぎわの < wbr トットちゃん </ h1 h1 { word-break : normal } h1 { word-break : keep-all } Expected rendering 窓ぎわのトットちゃ ん 窓ぎわの トットちゃん Result in your browser 窓ぎわの トットちゃん 窓ぎわの トットちゃん When shaping scripts such as Arabic are allowed to break within words due to break-all the characters must still be shaped as if the word were not broken (see § 5.6 Shaping Across Intra-word Breaks ). For compatibility with legacy content, the word-break property also supports a deprecated break-word keyword. When specified, this has the same effect as word-break: normal and overflow-wrap: anywhere , regardless of the actual value of the overflow-wrap property. 5.3. Line Breaking Strictness: the line-break property Name: line-break Value: (https://www.w3.org/TR/css-values/#value-defs) auto | (https://www.w3.org/TR/css-values-4/#comb-one) loose | normal | strict | anywhere Initial: (https://www.w3.org/TR/css-cascade/#initial-values) auto Applies to: (https://www.w3.org/TR/css-cascade/#applies-to) text Inherited: (https://www.w3.org/TR/css-cascade/#inherited-property) yes Percentages: (https://www.w3.org/TR/css-values/#percentages) n/a Computed value: (https://www.w3.org/TR/css-cascade/#computed) specified keyword Canonical order: (https://www.w3.org/TR/cssom/#serializing-css-values) n/a Animation type: (https://www.w3.org/TR/web-animations/#animation-type) discrete This property specifies the strictness of line-breaking rules applied within an element: especially how wrapping interacts with punctuation and symbols. Values have the following meanings: auto The UA determines the set of line-breaking restrictions to use, and it may vary the restrictions based on the length of the line; e.g., use a less restrictive set of line-break rules for short lines. loose Breaks text using the least restrictive set of line-breaking rules. Typically used for short lines, such as in newspapers. normal

## Spec Paragraph 2 (tag: `overflow:b932c4`)

**Source**: 5.4. Hyphenation: the hyphens property (from `css-text-3.html`)
**Section ID**: `hyphenation`
**Matched keywords**: overflow, auto

> ex &shy; ample auto Words may be broken at hyphenation opportunities determined automatically by a language-appropriate hyphenation resource in addition to those indicated explicitly by a conditional hyphen. Automatic hyphenation opportunities elsewhere within a word must be ignored if the word contains a conditional hyphen (&shy; or U+00AD SOFT HYPHEN), in favor of the conditional hyphen(s). However, if, even after breaking at such opportunities, a portion of that word is still too long to fit on one line, an automatic hyphenation opportunity may be used. Correct automatic hyphenation requires a hyphenation resource appropriate to the language of the text being broken. The UA must therefore only automatically hyphenate text for which the content language is known and for which it has an appropriate hyphenation resource. Authors should correctly tag their content’s language (e.g. using the HTML lang attribute or XML xml:lang attribute) in order to obtain correct automatic hyphenation. The UA may use language-tailored heuristics to exclude certain words from automatic hyphenation. For example, a UA might try to avoid hyphenation in proper nouns by excluding words matching certain capitalization and punctuation patterns. Such heuristics are not defined by this specification. (Note that such heuristics will need to vary by language: English and German, for example, have very different capitalization conventions.) For the purpose of the hyphens property, what constitutes a “word” is UA-dependent. However, inline element boundaries and out-of-flow elements must be ignored when determining word boundaries. Any glyphs shown due to hyphenation at a hyphenation opportunity created by a conditional hyphen character (such as U+00AD SOFT HYPHEN) are represented by that character and are styled according to the properties applied to it. When shaping scripts such as Arabic are allowed to break within words due to hyphenation, the characters must still be shaped as if the word were not broken (see § 5.6 Shaping Across Intra-word Breaks ). For example, if the Uyghur word “داميدى” were hyphenated, it would appear as not as . 5.5. Overflow Wrapping: the overflow-wrap / word-wrap property Name: overflow-wrap , word-wrap Value: (https://www.w3.org/TR/css-values/#value-defs) normal | (https://www.w3.org/TR/css-values-4/#comb-one) break-word | anywhere Initial: (https://www.w3.org/TR/css-cascade/#initial-values)

**Full spec**: https://www.w3.org/TR/CSS22/visufx.html, https://www.w3.org/TR/css-overflow-3/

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

