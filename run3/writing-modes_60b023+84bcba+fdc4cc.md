# Spec Paragraph Review: Writing Modes — group 1/69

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

## Spec Paragraph 1 (tag: `writing-modes:60b023`)

**Source**: 6.1. Abstract Dimensions (from `css-writing-modes-4.html`)
**Section ID**: `abstract-axes`
**Matched keywords**: writing-mode, direction, block axis, inline axis, horizontal-tb, vertical-rl, vertical-lr

> The dimension parallel to the flow of text within a line, i.e. the horizontal dimension in horizontal writing modes, and the vertical dimension in vertical writing modes. block axis The axis in the block dimension, i.e. the vertical axis in horizontal writing modes and the horizontal axis in vertical writing modes. inline axis The axis in the inline dimension, i.e. the horizontal axis in horizontal writing modes and the vertical axis in vertical writing modes. block size logical height A measurement in the block dimension: refers to the physical height (vertical dimension) in horizontal writing modes, and to the physical width (horizontal dimension) in vertical writing modes. inline size logical width A measurement in the inline dimension: refers to the physical width (horizontal dimension) in horizontal writing modes, and to the physical height (vertical dimension) in vertical writing modes. 6.2. Flow-relative Directions The flow-relative directions , block-start , block-end , inline-start , and inline-end , are defined relative to the flow of content on the page. In an LTR horizontal-tb writing mode, they correspond to the top, bottom, left, and right directions, respectively. They are defined as follows: block-start The side that comes earlier in the block flow direction , as determined by the writing-mode property: the physical top in horizontal-tb mode, the right in vertical-rl , and the left in vertical-lr . block-end The side opposite block-start . inline-start The side from which text of the inline base direction would start. For boxes with a used direction value of ltr , this means the line-left side.

## Spec Paragraph 2 (tag: `writing-modes:84bcba`)

**Source**: 6.3. Line-relative Directions (from `css-writing-modes-4.html`)
**Section ID**: `line-directions`
**Matched keywords**: writing-mode, direction, text-orientation, horizontal-tb, vertical-rl, vertical-lr

> The line-relative "right" side of a line box, which is nominally the side from which RTL text would start. (Opposite of line-left .) See the table below for the exact mappings between physical and line-relative directions. Line orientation in horizontal-tb Line orientation in vertical-rl , vertical-lr , and sideways-rl Line orientation in sideways-lr Vertical baseline of an upright glyph When text-orientation: upright , the baseline is still vertical, and the vertical baseline in the font is used, or the vertical baseline is synthesized if the font does not provide. Since the baseline is vertical, the definitions for mixed or sideways above still apply; i.e., line-over is on right, and line-under is on left. This is in line with font systems such as OpenType which defines the ascender on right and the descender on left in their vertical metrics. 6.4. Abstract-to-Physical Mappings The following table summarizes the abstract-to-physical mappings (based on the used direction and writing-mode ): Abstract-Physical Mapping writing-mode horizontal-tb vertical-rl , sideways-rl vertical-lr sideways-lr direction

## Spec Paragraph 3 (tag: `writing-modes:fdc4cc`)

**Source**: Informative References (from `css-writing-modes-4.html`)
**Section ID**: `informative`
**Matched keywords**: writing-mode, direction, text-orientation, horizontal-tb, vertical-rl, vertical-lr

> Elika J. Etemad. Robust Vertical Text Layout . 25 April 2005. Unicode Technical Note #22. URL: https://unicode.org/notes/tn22/ Property Index Name Value Initial Applies to Inh. %ages Ani­mat­able Anim­ation type Canonical order Com­puted value direction ltr | rtl ltr all elements yes n/a not animatable n/a specified value glyph-orientation-vertical auto | 0deg | 90deg | 0 | 90 n/a n/a na/ n/a n/a n/a n/a text-combine-upright none | all | [ digits <integer ? ] none non-replaced inline elements yes n/a not animatable n/a specified keyword, plus integer if digits text-orientation mixed | upright | sideways mixed all elements except table row groups, rows, column groups, and columns yes n/a not animatable n/a specified value unicode-bidi normal | embed | isolate | bidi-override | isolate-override | plaintext normal all elements, but see prose no n/a not animatable per grammar specified value writing-mode horizontal-tb | vertical-rl | vertical-lr | sideways-rl | sideways-lr horizontal-tb All elements except table row groups, table column groups, table rows, table columns, ruby base container, ruby annotation container yes n/a not animatable n/a specified value Issues Index Should we factor in the box’s min-content block size (https://www.w3.org/TR/css-sizing-3/#min-content-block-size) in this formula, so that e.g. a large image will not overflow the box, but cause the box to overflow the containing block? ↵ Does it also propagate to @page boxes? ↵ #writing-mode Referenced in: 1.1. Module Interactions (2) 3.2. Block Flow Direction: the writing-mode property (2) (3) (4) (5) (6) #inline-base-direction Referenced in: 1. Introduction to Writing Modes 2.1. Specifying Directionality: the direction property (2) (3)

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

