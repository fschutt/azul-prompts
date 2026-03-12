# Spec Paragraph Review: Positioning — group 102/137

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Positioning** (id: `positioning`): Relative, absolute, fixed positioning

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)
- `layout/src/solver3/mod.rs` (816 lines)

## Spec Paragraph 1 (tag: `positioning:6c7e53`)

**Source**: 2.1. Case Transforms: the text-transform property (from `css-text-3.html`)
**Section ID**: `text-transform-property`
**Matched keywords**: position, out-of-flow

> < ruby 十 < rt じゅう </ ruby 2.1.1. Mapping Rules For capitalize , what constitutes a “word“ is UA-dependent; [UAX29] is suggested (but not required) for determining such word boundaries. Out-of-flow elements and inline element boundaries must not introduce a text-transform word boundary and must be ignored when determining such word boundaries. Note: Authors cannot depend on capitalize to follow language-specific titlecasing conventions (such as skipping articles in English). The UA must use the full case mappings for Unicode characters, including any conditional casing rules, as defined in the Default Case Algorithms section of The Unicode Standard . [UNICODE] If (and only if) the content language of the element is, according to the rules of the document language (https://www.w3.org/TR/CSS21/conform.html#doclanguage) , known, then any appropriate language-specific rules must be applied as well. These minimally include, but are not limited to, the language-specific rules in Unicode’s SpecialCasing.txt . For example, in Turkish there are two “i”s, one with a dot—​“İ” and “i”—​and one without—​“I” and “ı”. Thus the usual case mappings between “I” and “i” are replaced with a different set of mappings to their respective dotless/dotted counterparts, which do not exist in English. This mapping must only take effect if the content language is Turkish written in its modern Latin-based writing system (or another Turkic language that uses Turkish casing rules); in other languages, the usual mapping of “I” and “i” is required. This rule is thus conditionally defined in Unicode’s SpecialCasing.txt file. The definition of full-width and half-width forms can be found in Unicode Standard Annex #11: East Asian Width . [UAX11] The mapping to full-width form is defined by taking code points with the <wide or the <narrow tag in their Decomposition_Mapping in Unicode Standard Annex #44: Unicode Character Database . [UAX44] For the <narrow tag, the mapping is from the code point to the decomposition (minus <narrow tag), and for the <wide tag, the mapping is from the decomposition (minus the <wide tag) back to the original code point. The mappings for small Kana to full-size Kana are defined in Appendix G: Small Kana Mappings . 2.1.2. Order of Operations When multiple values are specified and therefore multiple transformations need to be applied,

## Spec Paragraph 2 (tag: `positioning:6028da`)

**Source**: 2.1. Case Transforms: the text-transform property (from `css-text-3.html`)
**Section ID**: `text-transform-property`
**Matched keywords**: position, out-of-flow

> abbr : lang ( ja ) { text-transform : full-width ; } Note: The purpose of text-transform is to allow for presentational casing transformations without affecting the semantics of the document. Note in particular that text-transform casing operations are lossy, and can distort the meaning of a text. While accessibility interfaces may wish to convey the apparent casing of the rendered text to the user, the transformed text cannot be relied on to accurately represent the underlying meaning of the document. In this example, the first line of text is capitalized as a visual effect. section p:first-of-type::first-line { text-transform : uppercase ; } This effect cannot be written into the source document because the position of the line break depends on layout. But also, the capitalization is not reflecting a semantic distinction and is not intended to affect the paragraph’s reading; therefore it belongs in the presentation layer. In this example, the ruby (https://www.w3.org/TR/css-ruby-1/#ruby) annotations, which are half the size of the main paragraph text, are transformed to use regular-size kana in place of small kana . rt { font-size : 50 % ; text-transform : full-size-kana ; } :is ( h1 , h2 , h3 , h4 ) rt { text-transform : none ; /* unset for large text*/ } Note that while this makes such letters easier to see at small type sizes, the transformation distorts the text: the reader needs to mentally substitute small kana in the appropriate places—​not unlike reading a Latin inscription where all “U”s look like “V”s. For example, if text-transform: full-size-kana were applied to the following source, the annotation would read “じゆう” (jiyū), which means “liberty”, instead of “じゅう” (jū), which means “ten”, the correct reading and meaning for the annotated “十”. < ruby 十 < rt じゅう </ ruby 2.1.1. Mapping Rules For capitalize , what constitutes a “word“ is UA-dependent; [UAX29] is suggested (but not required) for determining such word boundaries. Out-of-flow elements and inline element boundaries must not introduce a text-transform word boundary and must be ignored when determining such word boundaries. Note: Authors cannot depend on capitalize to follow language-specific titlecasing conventions (such as skipping articles in English). The UA must use the full case mappings for Unicode characters, including any conditional casing rules, as defined in the Default Case Algorithms section of The Unicode Standard . [UNICODE] If (and only if) the content language of the element is,

## Spec Paragraph 3 (tag: `positioning:66782a`)

**Source**: 2.1. Case Transforms: the text-transform property (from `css-text-3.html`)
**Section ID**: `text-transform-property`
**Matched keywords**: position, out-of-flow

> section p:first-of-type::first-line { text-transform : uppercase ; } This effect cannot be written into the source document because the position of the line break depends on layout. But also, the capitalization is not reflecting a semantic distinction and is not intended to affect the paragraph’s reading; therefore it belongs in the presentation layer. In this example, the ruby (https://www.w3.org/TR/css-ruby-1/#ruby) annotations, which are half the size of the main paragraph text, are transformed to use regular-size kana in place of small kana . rt { font-size : 50 % ; text-transform : full-size-kana ; } :is ( h1 , h2 , h3 , h4 ) rt { text-transform : none ; /* unset for large text*/ } Note that while this makes such letters easier to see at small type sizes, the transformation distorts the text: the reader needs to mentally substitute small kana in the appropriate places—​not unlike reading a Latin inscription where all “U”s look like “V”s. For example, if text-transform: full-size-kana were applied to the following source, the annotation would read “じゆう” (jiyū), which means “liberty”, instead of “じゅう” (jū), which means “ten”, the correct reading and meaning for the annotated “十”. < ruby 十 < rt じゅう </ ruby 2.1.1. Mapping Rules For capitalize , what constitutes a “word“ is UA-dependent; [UAX29] is suggested (but not required) for determining such word boundaries. Out-of-flow elements and inline element boundaries must not introduce a text-transform word boundary and must be ignored when determining such word boundaries. Note: Authors cannot depend on capitalize to follow language-specific titlecasing conventions (such as skipping articles in English). The UA must use the full case mappings for Unicode characters, including any conditional casing rules, as defined in the Default Case Algorithms section of The Unicode Standard . [UNICODE] If (and only if) the content language of the element is, according to the rules of the document language (https://www.w3.org/TR/CSS21/conform.html#doclanguage) , known, then any appropriate language-specific rules must be applied as well. These minimally include, but are not limited to, the language-specific rules in Unicode’s SpecialCasing.txt . For example, in Turkish there are two “i”s, one with a dot—​“İ” and “i”—​and one without—​“I” and “ı”. Thus the usual case mappings between “I” and “i” are replaced with a different set of mappings to their respective dotless/dotted counterparts, which do not exist in English. This mapping must only take effect if the content language is Turkish written in its modern Latin-based writing system (or another Turkic language that uses Turkish casing rules);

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

