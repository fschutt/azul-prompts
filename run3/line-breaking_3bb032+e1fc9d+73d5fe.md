# Spec Paragraph Review: Line Breaking — group 5/33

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

## Spec Paragraph 1 (tag: `line-breaking:3bb032`)

**Source**: 5.5. Overflow Wrapping: the overflow-wrap / word-wrap property (from `css-text-3.html`)
**Section ID**: `overflow-wrap-property`
**Matched keywords**: soft wrap, word-break, overflow-wrap

> As for anywhere except that soft wrap opportunities introduced by break-word are not considered when calculating min-content intrinsic sizes (https://www.w3.org/TR/css-sizing-3/#min-content) . For legacy reasons, UAs must treat word-wrap as a legacy name alias (https://www.w3.org/TR/css-cascade-5/#legacy-name-alias) of the overflow-wrap property. 5.6. Shaping Across Intra-word Breaks When shaping scripts such as Arabic wrap at unforced soft wrap opportunities within words (such as when breaking due to word-break: break-all , line-break: anywhere , overflow-wrap: break-word , overflow-wrap: anywhere , or when hyphenating ) the characters must still be shaped (their joining forms chosen) as if the word were still whole. For example, if the word “نوشتن” is broken between the “ش” and “ت”, the “ش” still takes its initial form (“ﺷ”), and the “ت” its medial form (“ﺘ”)—​forming as in “ﻧﻮﺷ | ﺘﻦ”, not as in “نوش | تن”. 6. Alignment and Justification Alignment and justification controls how inline content is distributed within a line box. 6.1. Text Alignment: the text-align shorthand Name: text-align Value: (https://www.w3.org/TR/css-values/#value-defs) start | (https://www.w3.org/TR/css-values-4/#comb-one) end | left | right | center | justify | match-parent | justify-all Initial: (https://www.w3.org/TR/css-cascade/#initial-values) start Applies to: (https://www.w3.org/TR/css-cascade/#applies-to) block containers Inherited: (https://www.w3.org/TR/css-cascade/#inherited-property) yes Percentages: (https://www.w3.org/TR/css-values/#percentages) see individual properties Computed value: (https://www.w3.org/TR/css-cascade/#computed) see individual properties Animation type: (https://www.w3.org/TR/web-animations/#animation-type) discrete Canonical order: (https://www.w3.org/TR/cssom/#serializing-css-values) n/a

## Spec Paragraph 2 (tag: `line-breaking:e1fc9d`)

**Source**: 5.2. Breaking Rules for Letters: the word-break property (from `css-text-3.html`)
**Section ID**: `word-break-property`
**Matched keywords**: line break, word-break, overflow-wrap

> 这是一些汉字·and·some·Latin· و·کمی·خط·عربی ·และ·ตัวอย่าง·การเขียน·ภาษาไทย·በጽሑፍ፡·ማራዘሙን፡·አንዳንድ፡ Japanese is usually typeset allowing line breaks within words. However, it is sometimes preferred to suppress these wrapping opportunities and to only allow wrapping at the end of certain sentence fragments. This is most commonly done in very short pieces of text, such as headings and table or figure captions. This can be achieved by marking the allowed wrapping points with wbr or U+200B ZERO WIDTH SPACE, and suppressing the other ones using word-break: keep-all . For instance, the following markup can produce either of the renderings below, depending on the value of the word-break property: < h1 窓ぎわの < wbr トットちゃん </ h1 h1 { word-break : normal } h1 { word-break : keep-all } Expected rendering 窓ぎわのトットちゃ ん 窓ぎわの トットちゃん Result in your browser 窓ぎわの トットちゃん 窓ぎわの トットちゃん When shaping scripts such as Arabic are allowed to break within words due to break-all the characters must still be shaped as if the word were not broken (see § 5.6 Shaping Across Intra-word Breaks ). For compatibility with legacy content, the word-break property also supports a deprecated break-word keyword. When specified, this has the same effect as word-break: normal and overflow-wrap: anywhere , regardless of the actual value of the overflow-wrap property. 5.3. Line Breaking Strictness: the line-break property Name: line-break Value: (https://www.w3.org/TR/css-values/#value-defs) auto | (https://www.w3.org/TR/css-values-4/#comb-one) loose | normal | strict | anywhere Initial: (https://www.w3.org/TR/css-cascade/#initial-values) auto Applies to: (https://www.w3.org/TR/css-cascade/#applies-to) text Inherited: (https://www.w3.org/TR/css-cascade/#inherited-property) yes Percentages: (https://www.w3.org/TR/css-values/#percentages) n/a

## Spec Paragraph 3 (tag: `line-breaking:73d5fe`)

**Source**: 5.2. Breaking Rules for Letters: the word-break property (from `css-text-3.html`)
**Section ID**: `word-break-property`
**Matched keywords**: line break, word-break, overflow-wrap

> 这是一些汉字 and some Latin و کمی خط عربی และตัวอย่างการเขียนภาษาไทย በጽሑፍ፡ማራዘሙን፡አንዳንድ፡ The break-points are determined as follows (indicated by ‘·’): word-break: normal 这·是·一·些·汉·字·and·some·Latin· و·کمی·خط·عربی ·และ·ตัวอย่าง·การเขียน·ภาษาไทย·በጽሑፍ፡·ማራዘሙን፡·አንዳንድ፡ word-break: break-all 这·是·一·些·汉·字·a·n·d·s·o·m·e·L·a·t·i·n· و·ﮐ·ﻤ·ﻰ·ﺧ·ﻁ·ﻋ·ﺮ·ﺑ·ﻰ ·แ·ล·ะ·ตั·ว·อ·ย่·า·ง·ก·า·ร·เ·ขี·ย·น·ภ·า·ษ·า·ไ·ท·ย·በ·ጽ·ሑ·ፍ፡·ማ·ራ·ዘ·ሙ·ን፡·አ·ን·ዳ·ን·ድ፡ word-break: keep-all 这是一些汉字·and·some·Latin· و·کمی·خط·عربی ·และ·ตัวอย่าง·การเขียน·ภาษาไทย·በጽሑፍ፡·ማራዘሙን፡·አንዳንድ፡ Japanese is usually typeset allowing line breaks within words. However, it is sometimes preferred to suppress these wrapping opportunities and to only allow wrapping at the end of certain sentence fragments. This is most commonly done in very short pieces of text, such as headings and table or figure captions. This can be achieved by marking the allowed wrapping points with wbr or U+200B ZERO WIDTH SPACE, and suppressing the other ones using word-break: keep-all . For instance, the following markup can produce either of the renderings below, depending on the value of the word-break property: < h1 窓ぎわの < wbr トットちゃん </ h1 h1 { word-break : normal } h1 { word-break : keep-all } Expected rendering 窓ぎわのトットちゃ ん 窓ぎわの トットちゃん Result in your browser 窓ぎわの トットちゃん 窓ぎわの トットちゃん When shaping scripts such as Arabic are allowed to break within words due to break-all the characters must still be shaped as if the word were not broken (see § 5.6 Shaping Across Intra-word Breaks ). For compatibility with legacy content, the word-break property also supports a deprecated break-word keyword. When specified, this has the same effect as word-break: normal and overflow-wrap: anywhere , regardless of the actual value of the overflow-wrap property.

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

