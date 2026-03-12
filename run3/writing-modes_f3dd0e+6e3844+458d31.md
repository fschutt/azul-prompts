# Spec Paragraph Review: Writing Modes — group 4/69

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

## Spec Paragraph 1 (tag: `writing-modes:f3dd0e`)

**Source**: 3.2. Block Flow Direction: the writing-mode property (from `css-writing-modes-4.html`)
**Section ID**: `block-flow`
**Matched keywords**: writing-mode, direction, horizontal-tb, vertical-rl, vertical-lr

> svg { writing-mode: initial; } 3.2.1. Obsolete SVG1.1 writing-mode Values SVG1.1 [SVG11] defines some additional values: lr , lr-tb , rl , rl-tb , tb , and tb-rl . These values are obsolete in any context except SVG1 documents and are therefore optional for non-SVG UAs. 3.2.1.1. Supporting SVG1.1 writing-mode values in CSS syntax UAs that wish to support these values in the context of CSS must compute them as follows: Mapping of Obsolete SVG1.1 writing-mode values to modern CSS Specified Computed lr horizontal-tb lr-tb rl rl-tb tb vertical-rl tb-rl The SVG1.1 values were also present in an older of the CSS writing-mode specification, which is obsoleted by this specification. The additional tb-lr value of that revision is replaced by vertical-lr . 3.2.1.2. Supporting SVG1.1 writing-mode values in presentational attributes In order to support legacy content with presentational attributes, and to allow authors to create documents that support older clients, SVG UAs must add the following style sheet rules to their default UA stylesheet: @namespace svg "http://www.w3.org/2000/svg" ; svg|*[writing-mode=lr], svg|*[writing-mode=lr-tb], svg|*[writing-mode=rl], svg|*[writing-mode=rl-tb] { writing-mode : horizontal-tb ; } svg|*[writing-mode=tb], svg|*[writing-mode=tb-rl] { writing-mode : vertical-rl ; } Authors who wish to create forwards and backwards-compatible SVG content in CSS syntax can use the CSS forwards-compatible parsing rules to do so, e.g. svg|text { writing-mode: tb; writing-mode: vertical-rl; } 4. Inline-level Alignment When different kinds of inline-level content are placed together on a line, the baselines of the content and the settings of the vertical-align (https://www.w3.org/TR/css-inline-3/#propdef-vertical-align) property control how they are aligned in the transverse direction of the line box. This section discusses what baselines are, how to find them, and how they are used together with the vertical-align property to determine the alignment of inline-level content.

## Spec Paragraph 2 (tag: `writing-modes:6e3844`)

**Source**: 3.2.1.2. Supporting SVG1.1 writing-mode values in presentational attributes (from `css-writing-modes-4.html`)
**Section ID**: `svg-writing-mode-markup`
**Matched keywords**: writing-mode, direction, inline axis, horizontal-tb, vertical-rl

> @namespace svg "http://www.w3.org/2000/svg" ; svg|*[writing-mode=lr], svg|*[writing-mode=lr-tb], svg|*[writing-mode=rl], svg|*[writing-mode=rl-tb] { writing-mode : horizontal-tb ; } svg|*[writing-mode=tb], svg|*[writing-mode=tb-rl] { writing-mode : vertical-rl ; } Authors who wish to create forwards and backwards-compatible SVG content in CSS syntax can use the CSS forwards-compatible parsing rules to do so, e.g. svg|text { writing-mode: tb; writing-mode: vertical-rl; } 4. Inline-level Alignment When different kinds of inline-level content are placed together on a line, the baselines of the content and the settings of the vertical-align (https://www.w3.org/TR/css-inline-3/#propdef-vertical-align) property control how they are aligned in the transverse direction of the line box. This section discusses what baselines are, how to find them, and how they are used together with the vertical-align property to determine the alignment of inline-level content. 4.1. Introduction to Baselines This section is non-normative. A baseline is a line along the inline axis of a line box along which individual glyphs of text are aligned. Baselines guide the design of glyphs in a font (for example, the bottom of most alphabetic glyphs typically align with the alphabetic baseline), and they guide the alignment of glyphs from different fonts or font sizes when typesetting. Alphabetic text in two font sizes with the baseline and em-boxes Different writing systems prefer different baseline tables. Preferred baselines in various writing systems A well-constructed font contains a baseline table , which indicates the position of one or more baselines within the font’s design coordinate space. (The design coordinate space is scaled with the font size.) In a well-designed mixed-script font, the glyphs are positioned in the coordinate space to harmonize with one another when typeset together. The baseline table is then constructed to match the shape of the glyphs, each baseline positioned to match the glyphs from its preferred scripts. The baseline table is a property of the font, and the positions of the various baselines apply to all glyphs in the font. Different baseline tables can be provided for alignment in horizontal and vertical text. UAs should use the vertical tables in vertical typographic modes and the horizontal tables otherwise. 4.2. Text Baselines In this specification, only the following baselines are considered: alphabetic The alphabetic baseline , which typically aligns with the

## Spec Paragraph 3 (tag: `writing-modes:458d31`)

**Source**: 5.1. Orienting Text: the text-orientation property (from `css-writing-modes-4.html`)
**Section ID**: `text-orientation`
**Matched keywords**: writing-mode, direction, text-orientation, vertical-rl

> In vertical writing modes, typographic character units (https://www.w3.org/TR/css-text-3/#typographic-character-unit) from horizontal-only scripts are typeset upright , i.e. in their standard horizontal orientation. Typographic character units from vertical scripts are typeset with their intrinsic orientation and shaped normally. See Vertical Orientations for further details. This value causes the used value (https://www.w3.org/TR/css-cascade-4/#used-value) of direction to be ltr , and for the purposes of bidi reordering, causes all characters to be treated as strong LTR. Note: The used value (https://www.w3.org/TR/css-cascade-4/#used-value) , rather than the computed value (https://www.w3.org/TR/css-cascade-4/#computed-value) , of direction is influenced so that rtl can inherit properly into any descendants (such as the contents of a horizontal inline-block) where this directional override does not apply. sideways In vertical writing modes, this causes all text to be typeset sideways , as if in a horizontal layout, but rotated 90° clockwise. mixed upright sideways text-orientation values ( writing-mode is vertical-rl ) Changing the value of this property may affect inline-level alignment. Refer to Text Baselines for more details. UAs may accept sideways-right as a value that computes to sideways if needed for backward compatibility reasons. As of writing, major implementations do not support the automatic LTR treatment of RTL characters for upright typesetting. In such cases, authors may need to explicitly specify unicode-bidi and direction as in the following example: .vertical-upright-hebrew {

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

