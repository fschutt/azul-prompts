# Spec Paragraph Review: Line Breaking — group 2/33

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Line Breaking** (id: `line-breaking`): Soft wrap opportunities and line break rules

## Source Files to Read

- `layout/src/text3/knuth_plass.rs` (612 lines)
- `css/src/props/style/text.rs` (2952 lines)

## Relevant Types

- `css/src/props/style/text.rs:28` — struct StyleTextColor
- `css/src/props/style/text.rs:57` — enum StyleTextAlign
- `css/src/props/style/text.rs:91` — struct StyleLetterSpacing
- `css/src/props/style/text.rs:124` — struct StyleWordSpacing
- `css/src/props/style/text.rs:157` — struct StyleLineHeight
- `css/src/props/style/text.rs:179` — struct StyleTabSize
- `css/src/props/style/text.rs:214` — enum StyleWhiteSpace
- `css/src/props/style/text.rs:256` — enum StyleHyphens
- `css/src/props/style/text.rs:294` — enum StyleLineBreak
- `css/src/props/style/text.rs:337` — enum StyleWordBreak
- `css/src/props/style/text.rs:373` — enum StyleOverflowWrap
- `css/src/props/style/text.rs:411` — enum StyleTextAlignLast
- `css/src/props/style/text.rs:456` — enum StyleDirection
- `css/src/props/style/text.rs:485` — enum StyleUserSelect
- `css/src/props/style/text.rs:521` — enum StyleTextDecoration
- `css/src/props/style/text.rs:557` — enum StyleVerticalAlign
- `css/src/props/style/text.rs:794` — struct StyleTextIndent
- `css/src/props/style/text.rs:962` — struct StyleInitialLetter
- `css/src/props/style/text.rs:1093` — struct StyleLineClamp
- `css/src/props/style/text.rs:1184` — struct StyleHangingPunctuation
- `css/src/props/style/text.rs:1277` — enum StyleTextCombineUpright
- `css/src/props/style/text.rs:2097` — struct CaretColor
- `css/src/props/style/text.rs:2133` — struct CaretAnimationDuration
- `css/src/props/style/text.rs:2175` — struct CaretWidth
- `css/src/props/style/text.rs:2339` — enum StyleUnicodeBidi
- `css/src/props/style/text.rs:2429` — enum StyleTextBoxTrim
- `css/src/props/style/text.rs:2514` — enum StyleTextBoxEdge
- `css/src/props/style/text.rs:2598` — enum StyleDominantBaseline
- `css/src/props/style/text.rs:2697` — enum StyleAlignmentBaseline
- `css/src/props/style/text.rs:2793` — enum StyleInitialLetterAlign
- `css/src/props/style/text.rs:2877` — enum StyleInitialLetterWrap

## Spec Paragraph 1 (tag: `line-breaking:bbb5f7`)

**Source**: 5.5. Overflow Wrapping: the overflow-wrap / word-wrap property (from `css-text-3.html`)
**Section ID**: `overflow-wrap-property`
**Matched keywords**: soft wrap, word-break, overflow-wrap, hyphenation

> An otherwise unbreakable sequence of characters may be broken at an arbitrary point if there are no otherwise-acceptable break points in the line. Shaping characters are still shaped as if the word were not broken, and grapheme clusters must stay together as one unit. No hyphenation character is inserted at the break point. Soft wrap opportunities introduced by anywhere are considered when calculating min-content intrinsic sizes (https://www.w3.org/TR/css-sizing-3/#min-content) . break-word As for anywhere except that soft wrap opportunities introduced by break-word are not considered when calculating min-content intrinsic sizes (https://www.w3.org/TR/css-sizing-3/#min-content) . For legacy reasons, UAs must treat word-wrap as a legacy name alias (https://www.w3.org/TR/css-cascade-5/#legacy-name-alias) of the overflow-wrap property. 5.6. Shaping Across Intra-word Breaks When shaping scripts such as Arabic wrap at unforced soft wrap opportunities within words (such as when breaking due to word-break: break-all , line-break: anywhere , overflow-wrap: break-word , overflow-wrap: anywhere , or when hyphenating ) the characters must still be shaped (their joining forms chosen) as if the word were still whole. For example, if the word “نوشتن” is broken between the “ش” and “ت”, the “ش” still takes its initial form (“ﺷ”), and the “ت” its medial form (“ﺘ”)—​forming as in “ﻧﻮﺷ | ﺘﻦ”, not as in “نوش | تن”. 6. Alignment and Justification Alignment and justification controls how inline content is distributed within a line box. 6.1. Text Alignment: the text-align shorthand Name: text-align Value: (https://www.w3.org/TR/css-values/#value-defs) start | (https://www.w3.org/TR/css-values-4/#comb-one) end | left | right | center | justify | match-parent | justify-all

## Spec Paragraph 2 (tag: `line-breaking:67bfe8`)

**Source**: 5.2. Breaking Rules for Letters: the word-break property (from `css-text-3.html`)
**Section ID**: `word-break-property`
**Matched keywords**: line break, soft wrap, word-break, overflow-wrap

> 窓ぎわの トットちゃん Result in your browser 窓ぎわの トットちゃん 窓ぎわの トットちゃん When shaping scripts such as Arabic are allowed to break within words due to break-all the characters must still be shaped as if the word were not broken (see § 5.6 Shaping Across Intra-word Breaks ). For compatibility with legacy content, the word-break property also supports a deprecated break-word keyword. When specified, this has the same effect as word-break: normal and overflow-wrap: anywhere , regardless of the actual value of the overflow-wrap property. 5.3. Line Breaking Strictness: the line-break property Name: line-break Value: (https://www.w3.org/TR/css-values/#value-defs) auto | (https://www.w3.org/TR/css-values-4/#comb-one) loose | normal | strict | anywhere Initial: (https://www.w3.org/TR/css-cascade/#initial-values) auto Applies to: (https://www.w3.org/TR/css-cascade/#applies-to) text Inherited: (https://www.w3.org/TR/css-cascade/#inherited-property) yes Percentages: (https://www.w3.org/TR/css-values/#percentages) n/a Computed value: (https://www.w3.org/TR/css-cascade/#computed) specified keyword Canonical order: (https://www.w3.org/TR/cssom/#serializing-css-values) n/a Animation type: (https://www.w3.org/TR/web-animations/#animation-type) discrete This property specifies the strictness of line-breaking rules applied within an element: especially how wrapping interacts with punctuation and symbols. Values have the following meanings: auto The UA determines the set of line-breaking restrictions to use, and it may vary the restrictions based on the length of the line; e.g., use a less restrictive set of line-break rules for short lines. loose Breaks text using the least restrictive set of line-breaking rules. Typically used for short lines, such as in newspapers. normal Breaks text using the most common set of line-breaking rules. strict Breaks text using the most stringent set of line-breaking rules. anywhere There is a soft wrap opportunity around every typographic character unit ,

## Spec Paragraph 3 (tag: `line-breaking:1c830a`)

**Source**: 5.2. Breaking Rules for Letters: the word-break property (from `css-text-3.html`)
**Section ID**: `word-break-property`
**Matched keywords**: line break, soft wrap, overflow-wrap, hyphenation

> ተወልዱ፡ኵሉ፡ሰብእ፡ግዑዛን፡ወዕሩያን፡ በማ ዕረግ ፡ወብሕግ።ቦሙ፡ኅሊና፡ወዐቅል፡ወይትጌ በሩ፡አሐዱ፡ምስለ፡አሀዱ፡በመንፈሰ፡እኍና። Note: To enable additional break opportunities only in the case of overflow, see overflow-wrap . Values have the following meanings: normal Words break according to their customary rules, as described above . Korean, which commonly exhibits two different behaviors, allows breaks between any two consecutive Hangul/Hanja. For Ethiopic, which also exhibits two different behaviors, such breaks within words are not allowed. break-all Breaking is allowed within “words”: specifically, in addition to soft wrap opportunities allowed for normal , any typographic letter units (and any typographic character units resolving to the NU (“numeric”), AL (“alphabetic”), or SA (“Southeast Asian”) line breaking classes [UAX14] ) are instead treated as ID (“ideographic characters”) for the purpose of line-breaking. Hyphenation is not applied. Note: This value does not affect whether there are soft wrap opportunities around punctuation characters. To allow breaks anywhere, see line-break: anywhere . Note: This option enables the other common behavior for Ethiopic. It is also often used in a context where the text consists predominantly of CJK characters with only short non-CJK excerpts, and it is desired that the text be better distributed on each line. keep-all Breaking is forbidden within “words”: implicit soft wrap opportunities between typographic letter units (or other typographic character units belonging to the NU , AL , AI , or ID Unicode line breaking classes [UAX14] ) are suppressed, i.e. breaks are prohibited between pairs of such characters (regardless of line-break settings other than anywhere ) except where opportunities exist due to dictionary-based breaking. Otherwise this option is equivalent to normal . In this style, sequences of CJK characters do not break. Note: This is the other common behavior for Korean (which uses spaces between words), and is also useful for mixed-script text where CJK snippets are mixed into another language that uses spaces for separation. Symbols that line-break the same way as letters of a particular category

**Full spec**: https://www.w3.org/TR/css-text-3/#line-breaking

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

