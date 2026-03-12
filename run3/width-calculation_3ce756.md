# Spec Paragraph Review: Width Calculation — group 46/47

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Width Calculation** (id: `width-calculation`): Computing widths for different box types

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)
- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `width-calculation:3ce756`)

**Source**: 2.1. Case Transforms: the text-transform property (from `css-text-3.html`)
**Section ID**: `text-transform-property`
**Matched keywords**: width

> rt { font-size : 50 % ; text-transform : full-size-kana ; } :is ( h1 , h2 , h3 , h4 ) rt { text-transform : none ; /* unset for large text*/ } Note that while this makes such letters easier to see at small type sizes, the transformation distorts the text: the reader needs to mentally substitute small kana in the appropriate places—​not unlike reading a Latin inscription where all “U”s look like “V”s. For example, if text-transform: full-size-kana were applied to the following source, the annotation would read “じゆう” (jiyū), which means “liberty”, instead of “じゅう” (jū), which means “ten”, the correct reading and meaning for the annotated “十”. < ruby 十 < rt じゅう </ ruby 2.1.1. Mapping Rules For capitalize , what constitutes a “word“ is UA-dependent; [UAX29] is suggested (but not required) for determining such word boundaries. Out-of-flow elements and inline element boundaries must not introduce a text-transform word boundary and must be ignored when determining such word boundaries. Note: Authors cannot depend on capitalize to follow language-specific titlecasing conventions (such as skipping articles in English). The UA must use the full case mappings for Unicode characters, including any conditional casing rules, as defined in the Default Case Algorithms section of The Unicode Standard . [UNICODE] If (and only if) the content language of the element is, according to the rules of the document language (https://www.w3.org/TR/CSS21/conform.html#doclanguage) , known, then any appropriate language-specific rules must be applied as well. These minimally include, but are not limited to, the language-specific rules in Unicode’s SpecialCasing.txt . For example, in Turkish there are two “i”s, one with a dot—​“İ” and “i”—​and one without—​“I” and “ı”. Thus the usual case mappings between “I” and “i” are replaced with a different set of mappings to their respective dotless/dotted counterparts, which do not exist in English. This mapping must only take effect if the content language is Turkish written in its modern Latin-based writing system (or another Turkic language that uses Turkish casing rules); in other languages, the usual mapping of “I” and “i” is required. This rule is thus conditionally defined in Unicode’s SpecialCasing.txt file. The definition of full-width and half-width forms can be found in Unicode Standard Annex #11: East Asian Width . [UAX11] The mapping to full-width form is defined by taking code points with the <wide or the <narrow tag

**Full spec**: https://www.w3.org/TR/CSS22/visudet.html#Computing_widths_and_margins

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

