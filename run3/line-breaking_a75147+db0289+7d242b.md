# Spec Paragraph Review: Line Breaking — group 1/33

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

## Spec Paragraph 1 (tag: `line-breaking:a75147`)

**Source**: 5.2. Breaking Rules for Letters: the word-break property (from `css-text-3.html`)
**Section ID**: `word-break-property`
**Matched keywords**: line break, soft wrap, word-break, overflow-wrap, hyphenation

> 각 줄의 마지막에 한글이 올 때 줄 나눔 기준을 “글자” 또는 “어절” 단위로 한다. Ethiopic similarly has two styles of line-breaking, either only breaking at word separators ( word-break: normal ), or also allowing breaks between letters within a word ( word-break: break-all ). ተወልዱ፡ኵሉ፡ሰብእ፡ግዑዛን፡ወዕሩያን፡ በማዕረግ ፡ወብሕግ።ቦሙ፡ኅሊና፡ወዐቅል፡ ወይትጌበሩ፡አሐዱ፡ምስለ፡አሀዱ፡ በመንፈሰ፡እኍና። ተወልዱ፡ኵሉ፡ሰብእ፡ግዑዛን፡ወዕሩያን፡ በማ ዕረግ ፡ወብሕግ።ቦሙ፡ኅሊና፡ወዐቅል፡ወይትጌ በሩ፡አሐዱ፡ምስለ፡አሀዱ፡በመንፈሰ፡እኍና። Note: To enable additional break opportunities only in the case of overflow, see overflow-wrap . Values have the following meanings: normal Words break according to their customary rules, as described above . Korean, which commonly exhibits two different behaviors, allows breaks between any two consecutive Hangul/Hanja. For Ethiopic, which also exhibits two different behaviors, such breaks within words are not allowed. break-all Breaking is allowed within “words”: specifically, in addition to soft wrap opportunities allowed for normal , any typographic letter units (and any typographic character units resolving to the NU (“numeric”), AL (“alphabetic”), or SA (“Southeast Asian”) line breaking classes [UAX14] ) are instead treated as ID (“ideographic characters”) for the purpose of line-breaking. Hyphenation is not applied. Note: This value does not affect whether there are soft wrap opportunities around punctuation characters. To allow breaks anywhere, see line-break: anywhere . Note: This option enables the other common behavior for Ethiopic. It is also often used in a context where the text consists predominantly of CJK characters with only short non-CJK excerpts, and it is desired that the text be better distributed on each line. keep-all Breaking is forbidden within “words”: implicit soft wrap opportunities between typographic letter units (or other typographic character units belonging to the NU , AL , AI , or ID Unicode line breaking classes [UAX14] ) are suppressed, i.e. breaks are prohibited between pairs of such characters (regardless of line-break settings other than anywhere )

## Spec Paragraph 2 (tag: `line-breaking:db0289`)

**Source**: 5.3. Line Breaking Strictness: the line-break property (from `css-text-3.html`)
**Section ID**: `line-break-property`
**Matched keywords**: line break, soft wrap, word-break, hyphenation

> Breaks text using the most common set of line-breaking rules. strict Breaks text using the most stringent set of line-breaking rules. anywhere There is a soft wrap opportunity around every typographic character unit , including around any punctuation character or preserved white spaces , or in the middle of words, disregarding any prohibition against line breaks, even those introduced by characters with the GL , WJ , or ZWJ line breaking classes or mandated by the word-break property. [UAX14] The different wrapping opportunities must not be prioritized. Hyphenation is not applied. Note: This value triggers the line breaking rules typically seen in terminals. Note: anywhere only allows preserved white spaces at the end of the line to be wrapped to the next line when white-space is set to break-spaces , because in other cases: preserved white space at the end/start of the line is discarded ( normal , pre-line ) wrapping is forbidden altogether ( nowrap , pre ) the preserved white space hang ( pre-wrap ). When it does have an effect on preserved white space , with white-space: break-spaces , it allows breaking before the first space of a sequence, which break-spaces on its own does not. CSS distinguishes between four levels of strictness in the rules for text wrapping. The precise set of rules in effect for each of loose , normal , and strict is up to the UA and should follow language conventions. However, for these three keywords, this specification does require that: The following breaks are forbidden in strict line breaking and allowed in normal and loose :

## Spec Paragraph 3 (tag: `line-breaking:7d242b`)

**Source**: 5.3. Line Breaking Strictness: the line-break property (from `css-text-3.html`)
**Section ID**: `line-break-property`
**Matched keywords**: line break, soft wrap, word-break, hyphenation

> The UA determines the set of line-breaking restrictions to use, and it may vary the restrictions based on the length of the line; e.g., use a less restrictive set of line-break rules for short lines. loose Breaks text using the least restrictive set of line-breaking rules. Typically used for short lines, such as in newspapers. normal Breaks text using the most common set of line-breaking rules. strict Breaks text using the most stringent set of line-breaking rules. anywhere There is a soft wrap opportunity around every typographic character unit , including around any punctuation character or preserved white spaces , or in the middle of words, disregarding any prohibition against line breaks, even those introduced by characters with the GL , WJ , or ZWJ line breaking classes or mandated by the word-break property. [UAX14] The different wrapping opportunities must not be prioritized. Hyphenation is not applied. Note: This value triggers the line breaking rules typically seen in terminals. Note: anywhere only allows preserved white spaces at the end of the line to be wrapped to the next line when white-space is set to break-spaces , because in other cases: preserved white space at the end/start of the line is discarded ( normal , pre-line ) wrapping is forbidden altogether ( nowrap , pre ) the preserved white space hang ( pre-wrap ). When it does have an effect on preserved white space , with white-space: break-spaces , it allows breaking before the first space of a sequence, which break-spaces on its own does not. CSS distinguishes between four levels of strictness in the rules for text wrapping. The precise set of rules in effect for each of loose , normal , and strict is up to the UA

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

