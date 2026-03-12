# Spec Paragraph Review: White Space Processing — group 1/17

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**White Space Processing** (id: `white-space-processing`): Collapsing, trimming, and segment break handling

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)
- `layout/src/text3/default.rs` (857 lines)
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

## Spec Paragraph 1 (tag: `white-space-processing:c83dbd`)

**Source**: 4.1.1. Phase I: Collapsing and Transformation (from `css-text-3.html`)
**Section ID**: `white-space-phase-1`
**Matched keywords**: white-space, collapsible, phase I, phase II, trimming, preserved

> A BC Note that there will be two spaces between A and B, and none between B and C. This is best avoided by putting spaces outside the element instead of just inside the opening and closing tags and, where practical, by relying on implicit bidirectionality instead of explicit embedding levels. 4.1.2. Phase II: Trimming and Positioning Then, the entire block is rendered. Inlines are laid out, taking bidi reordering (https://www.w3.org/TR/css-writing-modes-4/#text-direction) into account, and wrapping as specified by the white-space property. As each line is laid out, A sequence of collapsible spaces at the beginning of a line is removed. If the tab size is zero, preserved tabs are not rendered. Otherwise, each preserved tab is rendered as a horizontal shift that lines up the start edge of the next glyph with the next tab stop . If this distance is less than 0.5ch , then the subsequent tab stop is used instead. Tab stops occur at points that are multiples of the tab size from the starting content edge of the preserved tab ’s nearest block container (https://www.w3.org/TR/css-display-3/#block-container) ancestor. The tab size is given by the tab-size property. Note: See the Unicode rules on how tabulation (U+0009) interacts with bidi . [UAX9] A sequence of collapsible spaces at the end of a line is removed, as well as any trailing U+1680 OGHAM SPACE MARK whose white-space property is normal , nowrap , or pre-line . Note: Due to Unicode Bidirectional Algorithm rule L1 , a sequence of collapsible spaces located at the end of the line prior to bidi reordering (https://www.w3.org/TR/css-writing-modes-4/#text-direction) will also be at the end of the line after reordering. [UAX9] [CSS-WRITING-MODES-4] If there remains any sequence of white space , other space separators ,

## Spec Paragraph 2 (tag: `white-space-processing:fef250`)

**Source**: 4.1.1. Phase I: Collapsing and Transformation (from `css-text-3.html`)
**Section ID**: `white-space-phase-1`
**Matched keywords**: white-space, collapsible, phase I, phase II, trimming, preserved

> <ltr A <rtl B </rtl C</ltr where the <ltr element represents a left-to-right embedding and the <rtl element represents a right-to-left embedding. If the white-space property is set to normal , the white-space processing model will result in the following: The space before the B ( ) will collapse with the space after the A ( ). The space before the C ( ) will collapse with the space after the B ( ). This will leave two spaces , one after the A in the left-to-right embedding level, and one after the B in the right-to-left embedding level. The text will then be ordered according to the Unicode bidirectional algorithm, with the end result being: A BC Note that there will be two spaces between A and B, and none between B and C. This is best avoided by putting spaces outside the element instead of just inside the opening and closing tags and, where practical, by relying on implicit bidirectionality instead of explicit embedding levels. 4.1.2. Phase II: Trimming and Positioning Then, the entire block is rendered. Inlines are laid out, taking bidi reordering (https://www.w3.org/TR/css-writing-modes-4/#text-direction) into account, and wrapping as specified by the white-space property. As each line is laid out, A sequence of collapsible spaces at the beginning of a line is removed. If the tab size is zero, preserved tabs are not rendered. Otherwise, each preserved tab is rendered as a horizontal shift that lines up the start edge of the next glyph with the next tab stop . If this distance is less than 0.5ch , then the subsequent tab stop is used instead. Tab stops occur at points that are multiples of the tab size from the starting content edge of the preserved tab ’s nearest block container (https://www.w3.org/TR/css-display-3/#block-container) ancestor. The tab size is given by the tab-size property. Note: See the Unicode rules on how tabulation (U+0009) interacts with bidi . [UAX9] A sequence of collapsible spaces at the end of a line is removed,

## Spec Paragraph 3 (tag: `white-space-processing:53e715`)

**Source**: Property Index (from `css-text-3.html`)
**Section ID**: `property-index`
**Matched keywords**: white-space, segment break, phase I, phase II, trimming

> "valdef-text-indent-percentage": {"dfnID":"valdef-text-indent-percentage","dfnText":" ","external":false,"refSections":[],"url":"#valdef-text-indent-percentage"}, "valdef-text-justify-auto": {"dfnID":"valdef-text-justify-auto","dfnText":"auto","external":false,"refSections":[{"refs":[{"id":"ref-for-valdef-text-justify-auto"},{"id":"ref-for-valdef-text-justify-auto\u2460"}],"title":"6.4.5. \nMinimum Requirements for auto Justification"}],"url":"#valdef-text-justify-auto"}, "valdef-text-justify-distribute": {"dfnID":"valdef-text-justify-distribute","dfnText":"distribute","external":false,"refSections":[{"refs":[{"id":"ref-for-valdef-text-justify-distribute"}],"title":"6.4. \nJustification Method: the text-justify property"},{"refs":[{"id":"ref-for-valdef-text-justify-distribute\u2460"},{"id":"ref-for-valdef-text-justify-distribute\u2461"}],"title":"\nRecent Changes"}],"url":"#valdef-text-justify-distribute"}, "valdef-text-justify-inter-character": {"dfnID":"valdef-text-justify-inter-character","dfnText":"inter-character","external":false,"refSections":[{"refs":[{"id":"ref-for-valdef-text-justify-inter-character"}],"title":"6.4. \nJustification Method: the text-justify property"},{"refs":[{"id":"ref-for-valdef-text-justify-inter-character\u2460"}],"title":"6.4.1. \nExpanding and Compressing Text"},{"refs":[{"id":"ref-for-valdef-text-justify-inter-character\u2461"}],"title":"\nRecent Changes"}],"url":"#valdef-text-justify-inter-character"}, "valdef-text-justify-inter-word": {"dfnID":"valdef-text-justify-inter-word","dfnText":"inter-word","external":false,"refSections":[{"refs":[{"id":"ref-for-valdef-text-justify-inter-word"}],"title":"6.4. \nJustification Method: the text-justify property"}],"url":"#valdef-text-justify-inter-word"}, "valdef-text-justify-none": {"dfnID":"valdef-text-justify-none","dfnText":"none","external":false,"refSections":[],"url":"#valdef-text-justify-none"}, "valdef-text-transform-capitalize": {"dfnID":"valdef-text-transform-capitalize","dfnText":"capitalize","external":false,"refSections":[{"refs":[{"id":"ref-for-valdef-text-transform-capitalize"},{"id":"ref-for-valdef-text-transform-capitalize\u2460"}],"title":"2.1.1. \nMapping Rules"},{"refs":[{"id":"ref-for-valdef-text-transform-capitalize\u2461"}],"title":"2.1.2. \nOrder of Operations"}],"url":"#valdef-text-transform-capitalize"}, "valdef-text-transform-full-size-kana": {"dfnID":"valdef-text-transform-full-size-kana","dfnText":"full-size-kana","external":false,"refSections":[{"refs":[{"id":"ref-for-valdef-text-transform-full-size-kana\u2460"}],"title":"2.1.2. \nOrder of Operations"}],"url":"#valdef-text-transform-full-size-kana"}, "valdef-text-transform-full-width": {"dfnID":"valdef-text-transform-full-width","dfnText":"full-width","external":false,"refSections":[{"refs":[{"id":"ref-for-valdef-text-transform-full-width\u2460"},{"id":"ref-for-valdef-text-transform-full-width\u2461"}],"title":"2.1.2. \nOrder of Operations"}],"url":"#valdef-text-transform-full-width"}, "valdef-text-transform-lowercase": {"dfnID":"valdef-text-transform-lowercase","dfnText":"lowercase","external":false,"refSections":[{"refs":[{"id":"ref-for-valdef-text-transform-lowercase"}],"title":"2.1.2. \nOrder of Operations"}],"url":"#valdef-text-transform-lowercase"}, "valdef-text-transform-none": {"dfnID":"valdef-text-transform-none","dfnText":"none","external":false,"refSections":[],"url":"#valdef-text-transform-none"}, "valdef-text-transform-uppercase": {"dfnID":"valdef-text-transform-uppercase","dfnText":"uppercase","external":false,"refSections":[{"refs":[{"id":"ref-for-valdef-text-transform-uppercase"}],"title":"2.1.2. \nOrder of Operations"}],"url":"#valdef-text-transform-uppercase"}, "valdef-white-space-break-spaces": {"dfnID":"valdef-white-space-break-spaces","dfnText":"break-spaces","external":false,"refSections":[{"refs":[{"id":"ref-for-valdef-white-space-break-spaces"}],"title":"3. \nWhite Space and Wrapping: the white-space property"},{"refs":[{"id":"ref-for-valdef-white-space-break-spaces\u2460"},{"id":"ref-for-valdef-white-space-break-spaces\u2461"}],"title":"4.1.1. \nPhase I: Collapsing and Transformation"},{"refs":[{"id":"ref-for-valdef-white-space-break-spaces\u2462"}],"title":"4.1.2. \nPhase II: Trimming and Positioning"},{"refs":[{"id":"ref-for-valdef-white-space-break-spaces\u2463"}],"title":"4.1.3. \nSegment Break Transformation Rules"},{"refs":[{"id":"ref-for-valdef-white-space-break-spaces\u2464"},{"id":"ref-for-valdef-white-space-break-spaces\u2465"}],"title":"5.3. \nLine Breaking Strictness: the line-break property"}],"url":"#valdef-white-space-break-spaces"}, "valdef-white-space-normal": {"dfnID":"valdef-white-space-normal","dfnText":"normal","external":false,"refSections":[{"refs":[{"id":"ref-for-valdef-white-space-normal"},{"id":"ref-for-valdef-white-space-normal\u2460"},{"id":"ref-for-valdef-white-space-normal\u2461"},{"id":"ref-for-valdef-white-space-normal\u2462"}],"title":"3. \nWhite Space and Wrapping: the white-space property"},{"refs":[{"id":"ref-for-valdef-white-space-normal\u2463"},{"id":"ref-for-valdef-white-space-normal\u2464"}],"title":"4.1.1. \nPhase I: Collapsing and Transformation"},{"refs":[{"id":"ref-for-valdef-white-space-normal\u2465"},{"id":"ref-for-valdef-white-space-normal\u2466"}],"title":"4.1.2. \nPhase II: Trimming and Positioning"},{"refs":[{"id":"ref-for-valdef-white-space-normal\u2467"}],"title":"5.3. \nLine Breaking Strictness: the line-break property"}],"url":"#valdef-white-space-normal"},

**Full spec**: https://www.w3.org/TR/css-text-3/#white-space-processing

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

