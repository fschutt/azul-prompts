# Spec Paragraph Review: Line Breaking — group 4/33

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

## Spec Paragraph 1 (tag: `line-breaking:d70ffd`)

**Source**: 5. Line Breaking and Word Boundaries (from `css-text-3.html`)
**Section ID**: `line-breaking`
**Matched keywords**: line break, soft wrap, forced line break

> When inline-level content is laid out into lines, it is broken across line boxes. Such a break is called a line break . When a line is broken due to explicit line-breaking controls (such as a preserved newline character), or due to the start or end of a block, it is a forced line break . When a line is broken due to content wrapping (i.e. when the UA creates unforced line breaks in order to fit the content within the measure), it is a soft wrap break . The process of breaking inline-level content into lines is called line breaking .

## Spec Paragraph 2 (tag: `line-breaking:ce5258`)

**Source**: 3. White Space and Wrapping: the white-space property (from `css-text-3.html`)
**Section ID**: `white-space-property`
**Matched keywords**: line break, soft wrap, forced line break

> Like normal , this value collapses white space ; but like pre , it does not allow wrapping. pre-wrap Like pre , this value preserves white space ; but like normal , it allows wrapping. break-spaces The behavior is identical to that of pre-wrap , except that: Any sequence of preserved white space or other space separators always takes up space, including at the end of the line. A soft wrap opportunity exists after every preserved white space character and after every other space separator (including between adjacent spaces). Note: This value does not guarantee that there will never be any overflow due to white space: for example, if the line length is so short that even a single white space character does not fit, overflow is unavoidable. pre-line Like normal , this value collapses consecutive white space characters and allows wrapping, but it preserves segment breaks in the source as forced line breaks . White space that was not removed or collapsed due to white space processing is called preserved white space . Note: In some cases, preserved white space and other space separators can hang when at the end of the line; this can affect whether they are measured for intrinsic sizing (https://www.w3.org/TR/css-sizing-3/#intrinsic-sizing) . The following informative table summarizes the behavior of various white-space values: New Lines Spaces and Tabs Text Wrapping End-of-line spaces End-of-line other space separators normal Collapse Collapse

## Spec Paragraph 3 (tag: `line-breaking:35817b`)

**Source**: 3. White Space and Wrapping: the white-space property (from `css-text-3.html`)
**Section ID**: `white-space-property`
**Matched keywords**: line break, soft wrap, forced line break

> This value directs user agents to collapse sequences of white space into a single character (or in some cases , no character). Lines may wrap at allowed soft wrap opportunities , as determined by the line-breaking rules in effect, in order to minimize inline-axis overflow. pre This value prevents user agents from collapsing sequences of white space . Segment breaks such as line feeds are preserved as forced line breaks . Lines only break at forced line breaks ; content that does not fit within the block container overflows it. nowrap Like normal , this value collapses white space ; but like pre , it does not allow wrapping. pre-wrap Like pre , this value preserves white space ; but like normal , it allows wrapping. break-spaces The behavior is identical to that of pre-wrap , except that: Any sequence of preserved white space or other space separators always takes up space, including at the end of the line. A soft wrap opportunity exists after every preserved white space character and after every other space separator (including between adjacent spaces). Note: This value does not guarantee that there will never be any overflow due to white space: for example, if the line length is so short that even a single white space character does not fit, overflow is unavoidable. pre-line Like normal , this value collapses consecutive white space characters and allows wrapping, but it preserves segment breaks in the source as forced line breaks . White space that was not removed or collapsed due to white space processing is called preserved white space . Note: In some cases, preserved white space and other space separators can hang when at the end of the line;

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

