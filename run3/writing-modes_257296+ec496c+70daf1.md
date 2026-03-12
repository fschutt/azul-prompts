# Spec Paragraph Review: Writing Modes — group 2/69

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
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

## Spec Paragraph 1 (tag: `writing-modes:257296`)

**Source**: 5.1. Orienting Text: the text-orientation property (from `css-writing-modes-4.html`)
**Section ID**: `text-orientation`
**Matched keywords**: writing-mode, direction, text-orientation, inline axis, vertical-rl, vertical-lr

> In vertical writing modes, this causes all text to be typeset sideways , as if in a horizontal layout, but rotated 90° clockwise. mixed upright sideways text-orientation values ( writing-mode is vertical-rl ) Changing the value of this property may affect inline-level alignment. Refer to Text Baselines for more details. UAs may accept sideways-right as a value that computes to sideways if needed for backward compatibility reasons. As of writing, major implementations do not support the automatic LTR treatment of RTL characters for upright typesetting. In such cases, authors may need to explicitly specify unicode-bidi and direction as in the following example: .vertical-upright-hebrew { writing-mode: vertical-rl; text-orientation: upright; unicode-bidi: bidi-override; direction: ltr; } 5.1.1. Vertical Typesetting and Font Features When typesetting text in vertical-rl and vertical-lr modes, text is typeset either “upright” or “sideways” as defined below: upright typesetting Typographic character units (https://www.w3.org/TR/css-text-3/#typographic-character-unit) are individually typeset upright in vertical lines with vertical font metrics. The UA must synthesize vertical font metrics for fonts that lack them. (This specification does not define heuristics for synthesizing such metrics.) Additionally, font features (such as alternate glyphs and other transformation) intended for use in vertical typesetting must be used. (E.g. the OpenType vert feature must be enabled.) Furthermore, characters from horizontal cursive scripts (such as Arabic) are shaped in their isolated forms when typeset upright. Note that even when typeset “upright”, some glyphs should appear rotated. For example, dashes and enclosing punctuation should be oriented relative to the inline axis . In OpenType, this is typically handled by glyph substitution, although not all fonts have alternate glyphs for all relevant codepoints.

## Spec Paragraph 2 (tag: `writing-modes:ec496c`)

**Source**: 3.2. Block Flow Direction: the writing-mode property (from `css-writing-modes-4.html`)
**Section ID**: `block-flow`
**Matched keywords**: writing-mode, direction, text-orientation, horizontal-tb, vertical-rl, vertical-lr

> Top-to-bottom block flow direction . Both the writing mode and the typographic mode are horizontal. vertical-rl Right-to-left block flow direction . Both the writing mode and the typographic mode are vertical. vertical-lr Left-to-right block flow direction . Both the writing mode and the typographic mode are vertical. sideways-rl Right-to-left block flow direction . The writing mode is vertical, while the typographic mode is horizontal. sideways-lr Left-to-right block flow direction . The writing mode is vertical, while the typographic mode is horizontal. The writing-mode property specifies the block flow direction , which determines the ordering direction of block-level boxes in a block formatting context; the ordering direction of line boxes in a block container that contains inlines; the ordering direction of rows in a table; etc. By virtue of determining the stacking direction of line boxes, the writing-mode property also determines whether the line boxes' orientation (and thus the writing mode ) is horizontal or vertical. The text-orientation property then determines how text is laid out within the line box. The content of replaced elements (https://www.w3.org/TR/css-display-3/#replaced-element) do not rotate due to the writing mode: images and external content such as from <iframe s, for example, remain upright, and the default object size of 300px×150px does not re-orient. However embedded replaced content involving text (such as MathML content or form elements) should match the replaced element’s writing mode and line orientation if the UA supports such a vertical writing mode for the replaced content. In the following example, two block elements (1 and 3) separated by an image (2) are presented in various flow writing modes. Here is a diagram of horizontal writing mode ( writing-mode: horizontal-tb ): Here is a diagram for the right-to-left vertical writing mode commonly used in East Asia ( writing-mode: vertical-rl ):

## Spec Paragraph 3 (tag: `writing-modes:70daf1`)

**Source**: 3.2. Block Flow Direction: the writing-mode property (from `css-writing-modes-4.html`)
**Section ID**: `block-flow`
**Matched keywords**: writing-mode, direction, text-orientation, horizontal-tb, vertical-rl, vertical-lr

> Left-to-right block flow direction . The writing mode is vertical, while the typographic mode is horizontal. The writing-mode property specifies the block flow direction , which determines the ordering direction of block-level boxes in a block formatting context; the ordering direction of line boxes in a block container that contains inlines; the ordering direction of rows in a table; etc. By virtue of determining the stacking direction of line boxes, the writing-mode property also determines whether the line boxes' orientation (and thus the writing mode ) is horizontal or vertical. The text-orientation property then determines how text is laid out within the line box. The content of replaced elements (https://www.w3.org/TR/css-display-3/#replaced-element) do not rotate due to the writing mode: images and external content such as from <iframe s, for example, remain upright, and the default object size of 300px×150px does not re-orient. However embedded replaced content involving text (such as MathML content or form elements) should match the replaced element’s writing mode and line orientation if the UA supports such a vertical writing mode for the replaced content. In the following example, two block elements (1 and 3) separated by an image (2) are presented in various flow writing modes. Here is a diagram of horizontal writing mode ( writing-mode: horizontal-tb ): Here is a diagram for the right-to-left vertical writing mode commonly used in East Asia ( writing-mode: vertical-rl ): And finally, here is a diagram for the left-to-right vertical writing mode used for Manchu and Mongolian ( writing-mode: vertical-lr ): In the following example, some form controls are rendered inside a block with vertical-rl writing mode. The form controls are rendered to match the writing mode. <style form { writing-mode: vertical-rl; } </style ... <form <p <label 姓名 <input value="艾俐俐" </label <p <label 语言 <select <option English <option français <option فارسی <option 中文 <option 日本語</select </label </form If a box has a different writing-mode value than its parent box (i.e. nearest ancestor without display: contents (https://www.w3.org/TR/CSS21/visuren.html#propdef-display) ):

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

