# Spec Paragraph Review: Line Height & Vertical Align — group 9/9

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Line Height & Vertical Align** (id: `line-height`): Leading, half-leading, and vertical alignment

## Source Files to Read

- `layout/src/text3/glyphs.rs` (668 lines)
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

## Spec Paragraph 1 (tag: `line-height:513681`)

**Source**: Issues Index (from `css-inline-3.html`)
**Section ID**: `issues-index`
**Matched keywords**: line-height, leading

> "valdef-initial-letter-wrap-percentage": {"dfnID":"valdef-initial-letter-wrap-percentage","dfnText":" ","external":false,"refSections":[],"url":"#valdef-initial-letter-wrap-percentage"}, "valdef-inline-sizing-normal": {"dfnID":"valdef-inline-sizing-normal","dfnText":"normal","external":false,"refSections":[{"refs":[{"id":"ref-for-valdef-inline-sizing-normal"}],"title":"6.4. \nInline Box Drawing Height: the inline-sizing property"}],"url":"#valdef-inline-sizing-normal"}, "valdef-inline-sizing-stretch": {"dfnID":"valdef-inline-sizing-stretch","dfnText":"stretch","external":false,"refSections":[],"url":"#valdef-inline-sizing-stretch"}, "valdef-line-fit-edge-alphabetic": {"dfnID":"valdef-line-fit-edge-alphabetic","dfnText":"alphabetic","external":false,"refSections":[],"url":"#valdef-line-fit-edge-alphabetic"}, "valdef-line-fit-edge-cap": {"dfnID":"valdef-line-fit-edge-cap","dfnText":"cap","external":false,"refSections":[{"refs":[{"id":"ref-for-valdef-line-fit-edge-cap"}],"title":"5.2. \nText Edge Metrics: the line-fit-edge property"}],"url":"#valdef-line-fit-edge-cap"}, "valdef-line-fit-edge-ex": {"dfnID":"valdef-line-fit-edge-ex","dfnText":"ex","external":false,"refSections":[{"refs":[{"id":"ref-for-valdef-line-fit-edge-ex"}],"title":"5.2. \nText Edge Metrics: the line-fit-edge property"}],"url":"#valdef-line-fit-edge-ex"}, "valdef-line-fit-edge-ideographic": {"dfnID":"valdef-line-fit-edge-ideographic","dfnText":"ideographic","external":false,"refSections":[],"url":"#valdef-line-fit-edge-ideographic"}, "valdef-line-fit-edge-ideographic-ink": {"dfnID":"valdef-line-fit-edge-ideographic-ink","dfnText":"ideographic-ink","external":false,"refSections":[],"url":"#valdef-line-fit-edge-ideographic-ink"}, "valdef-line-fit-edge-leading": {"dfnID":"valdef-line-fit-edge-leading","dfnText":"leading","external":false,"refSections":[{"refs":[{"id":"ref-for-valdef-line-fit-edge-leading"}],"title":"5.1. \nLine Spacing: the line-height property"},{"refs":[{"id":"ref-for-valdef-line-fit-edge-leading\u2460"},{"id":"ref-for-valdef-line-fit-edge-leading\u2461"},{"id":"ref-for-valdef-line-fit-edge-leading\u2462"},{"id":"ref-for-valdef-line-fit-edge-leading\u2463"},{"id":"ref-for-valdef-line-fit-edge-leading\u2464"},{"id":"ref-for-valdef-line-fit-edge-leading\u2465"}],"title":"5.2. \nText Edge Metrics: the line-fit-edge property"},{"refs":[{"id":"ref-for-valdef-line-fit-edge-leading\u2466"},{"id":"ref-for-valdef-line-fit-edge-leading\u2467"},{"id":"ref-for-valdef-line-fit-edge-leading\u2468"}],"title":"5.3. \nCalculating the Logical Height Contributions (\u201cLayout Bounds\u201d) of Inline Boxes"},{"refs":[{"id":"ref-for-valdef-line-fit-edge-leading\u2460\u24ea"}],"title":"6.3. \nText Trimming Metrics: the text-box-edge property"}],"url":"#valdef-line-fit-edge-leading"}, "valdef-line-fit-edge-text": {"dfnID":"valdef-line-fit-edge-text","dfnText":"text","external":false,"refSections":[{"refs":[{"id":"ref-for-valdef-line-fit-edge-text"},{"id":"ref-for-valdef-line-fit-edge-text\u2460"},{"id":"ref-for-valdef-line-fit-edge-text\u2461"}],"title":"5.2. \nText Edge Metrics: the line-fit-edge property"},{"refs":[{"id":"ref-for-valdef-line-fit-edge-text\u2462"}],"title":"6.3. \nText Trimming Metrics: the text-box-edge property"}],"url":"#valdef-line-fit-edge-text"}, "valdef-line-height-length-0": {"dfnID":"valdef-line-height-length-0","dfnText":" ","external":false,"refSections":[],"url":"#valdef-line-height-length-0"}, "valdef-line-height-normal": {"dfnID":"valdef-line-height-normal","dfnText":"normal","external":false,"refSections":[{"refs":[{"id":"ref-for-valdef-line-height-normal"}],"title":"3.2.2. \nLine Gap Metrics"},{"refs":[{"id":"ref-for-valdef-line-height-normal\u2460"},{"id":"ref-for-valdef-line-height-normal\u2461"},{"id":"ref-for-valdef-line-height-normal\u2462"}],"title":"5.3. \nCalculating the Logical Height Contributions (\u201cLayout Bounds\u201d) of Inline Boxes"},{"refs":[{"id":"ref-for-valdef-line-height-normal\u2463"}],"title":"6.4. \nInline Box Drawing Height: the inline-sizing property"}],"url":"#valdef-line-height-normal"}, "valdef-line-height-number-0": {"dfnID":"valdef-line-height-number-0","dfnText":" ","external":false,"refSections":[],"url":"#valdef-line-height-number-0"}, "valdef-line-height-percentage-0": {"dfnID":"valdef-line-height-percentage-0","dfnText":" ","external":false,"refSections":[],"url":"#valdef-line-height-percentage-0"}, "valdef-text-box-edge-auto": {"dfnID":"valdef-text-box-edge-auto","dfnText":"auto","external":false,"refSections":[{"refs":[{"id":"ref-for-valdef-text-box-edge-auto"},{"id":"ref-for-valdef-text-box-edge-auto\u2460"}],"title":"6.1. \nShorthand for Text Box Trimming: the text-box property"}],"url":"#valdef-text-box-edge-auto"}, "valdef-text-box-normal": {"dfnID":"valdef-text-box-normal","dfnText":"normal","external":false,"refSections":[],"url":"#valdef-text-box-normal"}, "valdef-text-box-trim-none": {"dfnID":"valdef-text-box-trim-none","dfnText":"none","external":false,"refSections":[{"refs":[{"id":"ref-for-valdef-text-box-trim-none"}],"title":"6.1. \nShorthand for Text Box Trimming: the text-box property"}],"url":"#valdef-text-box-trim-none"},

## Spec Paragraph 2 (tag: `line-height:cc03df`)

**Source**: 6.3. Text Trimming Metrics: the text-box-edge property (from `css-inline-3.html`)
**Section ID**: `text-box-edge`
**Matched keywords**: leading

> This property specifies the metrics to use for text-box-trim effects. Values have the same meanings as for line-fit-edge ; the auto keyword uses the value of line-fit-edge , interpreting leading (the initial value (https://www.w3.org/TR/CSS21/cascade.html#x1) ) as text .

**Full spec**: https://www.w3.org/TR/CSS22/visudet.html#line-height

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

