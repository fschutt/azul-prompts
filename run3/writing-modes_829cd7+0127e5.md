# Spec Paragraph Review: Writing Modes — group 9/69

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Writing Modes** (id: `writing-modes`): Block/inline axis mapping, direction, writing-mode

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)
- `layout/src/solver3/geometry.rs` (491 lines)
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

## Spec Paragraph 1 (tag: `writing-modes:829cd7`)

**Source**: 6.2. Flow-relative Directions (from `css-writing-modes-4.html`)
**Section ID**: `logical-directions`
**Matched keywords**: writing-mode, direction, vertical-lr

> The side opposite block-start . inline-start The side from which text of the inline base direction would start. For boxes with a used direction value of ltr , this means the line-left side. For boxes with a used direction value of rtl , this means the line-right side. inline-end The side opposite start . Where contextually unambiguous or encompassing both meanings, the terms start and end are used in place of block-start / inline-start and block-end / inline-end , respectively. Note that while determining the block-start and block-end sides of a box depends only on the writing-mode property, determining the inline-start and inline-end sides of a box depends not only on the writing-mode property but also the direction property. Physical/logical terms as applicable to typical English text layout Physical/logical terms as applicable to typical Chinese text layout 6.3. Line-relative Directions The line orientation determines which side of a line box is the logical “top” (ascender side). It is given by the writing-mode property. Usually the line-relative “top” corresponds to the block-start side, but this is not always the case: in Mongolian typesetting (and thus by default in vertical-lr writing modes), the line-relative “top” corresponds to the block-end side. Hence the need for distinct terminology. A primarily Mongolian document, such as the one above, is written in vertical lines stacking left to right, but lays its Latin text with the tops of the glyphs towards the right. This makes the text run in the same inline direction as Mongolian (top-to-bottom) and face the same direction it does in other East Asian layouts (which have vertical

## Spec Paragraph 2 (tag: `writing-modes:0127e5`)

**Source**: 6.2. Flow-relative Directions (from `css-writing-modes-4.html`)
**Section ID**: `logical-directions`
**Matched keywords**: writing-mode, direction, vertical-lr

> The side opposite start . Where contextually unambiguous or encompassing both meanings, the terms start and end are used in place of block-start / inline-start and block-end / inline-end , respectively. Note that while determining the block-start and block-end sides of a box depends only on the writing-mode property, determining the inline-start and inline-end sides of a box depends not only on the writing-mode property but also the direction property. Physical/logical terms as applicable to typical English text layout Physical/logical terms as applicable to typical Chinese text layout 6.3. Line-relative Directions The line orientation determines which side of a line box is the logical “top” (ascender side). It is given by the writing-mode property. Usually the line-relative “top” corresponds to the block-start side, but this is not always the case: in Mongolian typesetting (and thus by default in vertical-lr writing modes), the line-relative “top” corresponds to the block-end side. Hence the need for distinct terminology. A primarily Mongolian document, such as the one above, is written in vertical lines stacking left to right, but lays its Latin text with the tops of the glyphs towards the right. This makes the text run in the same inline direction as Mongolian (top-to-bottom) and face the same direction it does in other East Asian layouts (which have vertical lines stacking right to left), but the glyphs' tops are facing the bottom of the line stack rather than the top, which in an English paragraph would be upside-down. (See this Diagram of Mongolian Text Layout .) In addition to a line-relative “top” and “bottom” to map things like 'vertical-align: top', CSS also needs to refer to a line-relative “left” and “right” in order to map things like text-align: left (https://www.w3.org/TR/css-text-3/#propdef-text-align) . Thus there are four line-relative directions , which are defined relative to the line orientation as follows: over or line-over

**Full spec**: https://www.w3.org/TR/css-writing-modes-4/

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

