# Spec Paragraph Review: Block Formatting Context — group 67/69

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Block Formatting Context** (id: `block-formatting-context`): BFC establishment and block layout

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `block-formatting-context:7d7dda`)

**Source**: Appendix E: (from `css-text-3.html`)
**Section ID**: `character-properties`
**Matched keywords**: vertical

> Defined in Unicode Standard Annex #50 [UAX50] as the Vertical_Orientation property in the Unicode Character Database [UAX44] . Unicode defines properties for individual code points, but sometimes it is necessary to determine the properties of a typographic character unit . For the purposes of CSS Text, the properties of a typographic character unit are given by the base character of its first grapheme cluster —​except in two cases: Grapheme clusters formed with an Enclosing Mark ( Me ) of the Common script are considered to be Other Symbols ( So ) in the Common script. They are assumed to have the same Unicode properties as the replacement character (U+FFFD). Grapheme clusters formed with a Space Separator ( Zs ) as the base are considered to be Modifier Symbols ( Sk ). They are assumed to have the same East Asian Width property as the base, but take their other properties from the first combining character in the sequence. Appendix F: Identifying the Content Writing System This appendix is normative. While most languages have a preferred writing system, some have multiple, and most can also be transcribed into one or more foreign writing systems. As a common example, most languages have at least one Latin transcription, and can thus be written in the Latin writing system. Transcribed texts typically adopt the typographic conventions of the writing system: for example Japanese “romaji” and Chinese Pinyin use Latin letters and word spaces, and follow Latin line-breaking and justification practices accordingly. As another example, historical ideographic Korean ( ko-Hani ) does not use word spaces, and should therefore be typeset similar to Chinese rather than modern Korean. In HTML or any other document language (https://www.w3.org/TR/CSS21/conform.html#doclanguage) using BCP47 tags for identifying languages to declare the content language , authors can disambiguate or indicate the use of an atypical writing system with script subtags. [BCP47] For example, to indicate use of the Latin writing system for languages which don’t natively use it, the -Latn script subtag can be added, e.g. ja-Latn for Japanese romaji. Other subtags exist for other writing systems, see ISO’s Code for the Representation of Names of Scripts and the ISO15924 script tag registry . [ISO15924] Some common/historical examples of using BCP47 tags with script subtags: zh-Latn Chinese, written in Latin transcription. ko-Hani Korean, written in Hanja (Chinese ideographic characters). tr-Arab Turkish, written in Arabic script. mn-Cyrl Mongolian, written in Cyrillic. mn-Mong Mongolian, written in traditional Mongolian script. However, BCP47 script subtags are not typically used (and are in fact discouraged) for languages strongly associated with a single writing system: instead that writing system is expected to be implied when no other is specified. [BCP47] IANA maintains a database of various languages’ most common writing system via the Suppress-Script field in its language subtag registry for this purpose.

**Full spec**: https://www.w3.org/TR/CSS22/visuren.html#block-formatting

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

