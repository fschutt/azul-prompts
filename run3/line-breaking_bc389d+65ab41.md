# Spec Paragraph Review: Line Breaking — group 6/33

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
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

## Spec Paragraph 1 (tag: `line-breaking:bc389d`)

**Source**: 8.1. First Line Indentation: the text-indent property (from `css-text-3.html`)
**Section ID**: `text-indent-property`
**Matched keywords**: line break, soft wrap, forced line break

> Gives the amount of the indent as an absolute length. <percentage Gives the amount of the indent as a percentage of the block container’s own logical width (https://www.w3.org/TR/css-writing-modes-4/#logical-width) . Percentages must be treated as 0 for the purpose of calculating intrinsic size contributions (https://www.w3.org/TR/css-sizing-3/#intrinsic-size-contribution) , but are always resolved normally when performing layout. Note: This can lead to the element overflowing. It is not recommended to use percentage indents and intrinsic sizing together. each-line Indentation affects the first line of each block container and each line after a forced line break (but not lines after a soft wrap break ). hanging Inverts which lines are affected. If text-align is start and text-indent is 5em in left-to-right text with no floats present, then first line of text will start 5em into the block: Since CSS1 it has been possible to indent the first line of a block element 5em by setting the 'text-indent' property to '5em'. If we add the hanging keyword, then the first line will start flush, but other lines will be indented 5em: In CSS3 we can instead indent all other lines of the block element by 5em by setting the 'text-indent' property to 'hanging 5em'. Since the text-indent property only affects the “first formatted line”, a line after a forced break will not be indented. For example, in the middle of this paragraph is an equation, which is centered: x + y = z The first line after the equation is flush (else it would look like we started a new paragraph). However, sometimes (as in poetry or code), it is appropriate to indent each line that happens to be long enough to wrap. In the following example, text-indent is given a value of 3em hanging each-line , giving the third line of the poem a hanging indent where it soft-wraps at the block’s right boundary: In a short line of text There need be no wrapping, But when we go on and on and on and on, Sometimes a soft break Can help us stay on the page. Note: Since the text-indent property inherits, when specified on a block element, it will affect descendant inline-block elements. For this reason, it is often wise to specify text-indent: 0 on elements that are specified display: inline-block (https://www.w3.org/TR/css-display-3/#propdef-display) . 8.2. Hanging Glyphs When a glyph at the start or end edge of a line hangs ,

## Spec Paragraph 2 (tag: `line-breaking:65ab41`)

**Source**: 5.2. Breaking Rules for Letters: the word-break property (from `css-text-3.html`)
**Section ID**: `word-break-property`
**Matched keywords**: line break, soft wrap, word-break

> Breaking is forbidden within “words”: implicit soft wrap opportunities between typographic letter units (or other typographic character units belonging to the NU , AL , AI , or ID Unicode line breaking classes [UAX14] ) are suppressed, i.e. breaks are prohibited between pairs of such characters (regardless of line-break settings other than anywhere ) except where opportunities exist due to dictionary-based breaking. Otherwise this option is equivalent to normal . In this style, sequences of CJK characters do not break. Note: This is the other common behavior for Korean (which uses spaces between words), and is also useful for mixed-script text where CJK snippets are mixed into another language that uses spaces for separation. Symbols that line-break the same way as letters of a particular category are affected the same way as those letters. Here’s a mixed-script sample text: 这是一些汉字 and some Latin و کمی خط عربی และตัวอย่างการเขียนภาษาไทย በጽሑፍ፡ማራዘሙን፡አንዳንድ፡ The break-points are determined as follows (indicated by ‘·’): word-break: normal 这·是·一·些·汉·字·and·some·Latin· و·کمی·خط·عربی ·และ·ตัวอย่าง·การเขียน·ภาษาไทย·በጽሑፍ፡·ማራዘሙን፡·አንዳንድ፡ word-break: break-all 这·是·一·些·汉·字·a·n·d·s·o·m·e·L·a·t·i·n· و·ﮐ·ﻤ·ﻰ·ﺧ·ﻁ·ﻋ·ﺮ·ﺑ·ﻰ ·แ·ล·ะ·ตั·ว·อ·ย่·า·ง·ก·า·ร·เ·ขี·ย·น·ภ·า·ษ·า·ไ·ท·ย·በ·ጽ·ሑ·ፍ፡·ማ·ራ·ዘ·ሙ·ን፡·አ·ን·ዳ·ን·ድ፡ word-break: keep-all 这是一些汉字·and·some·Latin· و·کمی·خط·عربی ·และ·ตัวอย่าง·การเขียน·ภาษาไทย·በጽሑፍ፡·ማራዘሙን፡·አንዳንድ፡ Japanese is usually typeset allowing line breaks within words. However, it is sometimes preferred to suppress these wrapping opportunities and to only allow wrapping at the end of certain sentence fragments. This is most commonly done in very short pieces of text, such as headings and table or figure captions. This can be achieved by marking the allowed wrapping points with wbr or U+200B ZERO WIDTH SPACE, and suppressing the other ones using word-break: keep-all . For instance, the following markup can produce either of the renderings below, depending on the value of the word-break property: < h1 窓ぎわの < wbr トットちゃん </ h1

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

