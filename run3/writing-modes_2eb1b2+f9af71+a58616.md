# Spec Paragraph Review: Writing Modes — group 3/69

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

## Spec Paragraph 1 (tag: `writing-modes:2eb1b2`)

**Source**: 5.1. Orienting Text: the text-orientation property (from `css-writing-modes-4.html`)
**Section ID**: `text-orientation`
**Matched keywords**: writing-mode, direction, text-orientation, inline axis, vertical-rl, vertical-lr

> .vertical-upright-hebrew { writing-mode: vertical-rl; text-orientation: upright; unicode-bidi: bidi-override; direction: ltr; } 5.1.1. Vertical Typesetting and Font Features When typesetting text in vertical-rl and vertical-lr modes, text is typeset either “upright” or “sideways” as defined below: upright typesetting Typographic character units (https://www.w3.org/TR/css-text-3/#typographic-character-unit) are individually typeset upright in vertical lines with vertical font metrics. The UA must synthesize vertical font metrics for fonts that lack them. (This specification does not define heuristics for synthesizing such metrics.) Additionally, font features (such as alternate glyphs and other transformation) intended for use in vertical typesetting must be used. (E.g. the OpenType vert feature must be enabled.) Furthermore, characters from horizontal cursive scripts (such as Arabic) are shaped in their isolated forms when typeset upright. Note that even when typeset “upright”, some glyphs should appear rotated. For example, dashes and enclosing punctuation should be oriented relative to the inline axis . In OpenType, this is typically handled by glyph substitution, although not all fonts have alternate glyphs for all relevant codepoints. (East Asian fonts usually provide alternates for East Asian codepoints, but Western fonts typically lack any vertical typesetting features and East Asian fonts typically lack vertical substitutions for Western codepoints.) Unicode published draft data on which characters should appear sideways as the SVO property in this data file ; however, this property has been abandoned for the current revision of [UTR50] . Typographic character units (https://www.w3.org/TR/css-text-3/#typographic-character-unit) which are classified as Tr or Tu in [UTR50] are expected to have alternate glyphs or positioning for typesetting upright in vertical text. In the case of Tr characters (https://www.w3.org/TR/css-text-3/#character) , if such vertical alternate glyphs are missing from the font, the UA may wish to [RFC6919] (but is not expected to) synthesize the missing glyphs by typesetting them sideways etc. sideways typesetting Typographic character units (https://www.w3.org/TR/css-text-3/#typographic-character-unit) typeset as a run rotated 90° clockwise from their upright orientation, using horizontal metrics and composition, and vertical typesetting features are not used. However, if the font has features meant to be enabled for sideways text that is typeset in vertical lines (e.g. to adjust brush stroke angles or alignment), those features are used. (An example of such a feature would be the proposed vrtr OpenType font feature .) 5.1.2. Mixed Vertical Orientations [UTR50] defines the Vertical_Orientation property for the default glyph orientation of mixed-orientation vertical text. When text-orientation is mixed ,

## Spec Paragraph 2 (tag: `writing-modes:f9af71`)

**Source**: 6.2. Flow-relative Directions (from `css-writing-modes-4.html`)
**Section ID**: `logical-directions`
**Matched keywords**: writing-mode, direction, horizontal-tb, vertical-rl, vertical-lr

> The side that comes earlier in the block flow direction , as determined by the writing-mode property: the physical top in horizontal-tb mode, the right in vertical-rl , and the left in vertical-lr . block-end The side opposite block-start . inline-start The side from which text of the inline base direction would start. For boxes with a used direction value of ltr , this means the line-left side. For boxes with a used direction value of rtl , this means the line-right side. inline-end The side opposite start . Where contextually unambiguous or encompassing both meanings, the terms start and end are used in place of block-start / inline-start and block-end / inline-end , respectively. Note that while determining the block-start and block-end sides of a box depends only on the writing-mode property, determining the inline-start and inline-end sides of a box depends not only on the writing-mode property but also the direction property. Physical/logical terms as applicable to typical English text layout Physical/logical terms as applicable to typical Chinese text layout 6.3. Line-relative Directions The line orientation determines which side of a line box is the logical “top” (ascender side). It is given by the writing-mode property. Usually the line-relative “top” corresponds to the block-start side, but this is not always the case:

## Spec Paragraph 3 (tag: `writing-modes:a58616`)

**Source**: 6.1. Abstract Dimensions (from `css-writing-modes-4.html`)
**Section ID**: `abstract-axes`
**Matched keywords**: writing-mode, direction, horizontal-tb, vertical-rl, vertical-lr

> A measurement in the inline dimension: refers to the physical width (horizontal dimension) in horizontal writing modes, and to the physical height (vertical dimension) in vertical writing modes. 6.2. Flow-relative Directions The flow-relative directions , block-start , block-end , inline-start , and inline-end , are defined relative to the flow of content on the page. In an LTR horizontal-tb writing mode, they correspond to the top, bottom, left, and right directions, respectively. They are defined as follows: block-start The side that comes earlier in the block flow direction , as determined by the writing-mode property: the physical top in horizontal-tb mode, the right in vertical-rl , and the left in vertical-lr . block-end The side opposite block-start . inline-start The side from which text of the inline base direction would start. For boxes with a used direction value of ltr , this means the line-left side. For boxes with a used direction value of rtl , this means the line-right side. inline-end The side opposite start . Where contextually unambiguous or encompassing both meanings, the terms start and end are used in place of block-start / inline-start and block-end / inline-end , respectively. Note that while determining the block-start and block-end sides of a box depends only on the writing-mode property, determining the inline-start and inline-end sides of a box depends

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

