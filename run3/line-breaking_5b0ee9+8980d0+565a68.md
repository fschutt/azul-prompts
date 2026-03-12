# Spec Paragraph Review: Line Breaking — group 33/33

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

## Spec Paragraph 1 (tag: `line-breaking:5b0ee9`)

**Source**: 2.1. Case Transforms: the text-transform property (from `css-text-3.html`)
**Section ID**: `text-transform-property`
**Matched keywords**: line break

> Puts the first typographic letter unit of each word, if lowercase, in titlecase; other characters are unaffected. uppercase Puts all letters in uppercase. lowercase Puts all letters in lowercase. full-width Puts all typographic character units in full-width form. If a character does not have a corresponding full-width form, it is left as is. This value is typically used to typeset Latin letters and digits as if they were ideographic characters. full-size-kana Converts all small Kana characters to the equivalent full-size Kana . This value is typically used for ruby annotation text, where authors may want all small Kana to be drawn as large Kana to compensate for legibility issues at the small font sizes typically used in ruby. The following example converts the ASCII characters used in abbreviations in Japanese text to their full-width variants so that they lay out and line break like ideographs: abbr : lang ( ja ) { text-transform : full-width ; } Note: The purpose of text-transform is to allow for presentational casing transformations without affecting the semantics of the document. Note in particular that text-transform casing operations are lossy, and can distort the meaning of a text. While accessibility interfaces may wish to convey the apparent casing of the rendered text to the user, the transformed text cannot be relied on to accurately represent the underlying meaning of the document. In this example, the first line of text is capitalized as a visual effect. section p:first-of-type::first-line { text-transform : uppercase ; } This effect cannot be written into the source document because the position of the line break depends on layout. But also, the capitalization is not reflecting a semantic distinction and is not intended to affect the paragraph’s reading; therefore it belongs in the presentation layer. In this example, the ruby (https://www.w3.org/TR/css-ruby-1/#ruby) annotations, which are half the size of the main paragraph text, are transformed to use regular-size kana in place of small kana . rt { font-size : 50 % ; text-transform : full-size-kana ; } :is ( h1 , h2 , h3 , h4 ) rt { text-transform : none ; /* unset for large text*/ } Note that while this makes such letters easier to see at small type sizes, the transformation distorts the text: the reader needs to mentally substitute small kana in the appropriate places—​not unlike reading a Latin inscription

## Spec Paragraph 2 (tag: `line-breaking:8980d0`)

**Source**: CSS Text Module Level 3 (from `css-text-3.html`)
**Section ID**: `title`
**Matched keywords**: line break

> https://drafts.csswg.org/css-text-3/ Previous Versions: https://www.w3.org/TR/2023/CRD-css-text-3-20230903/ (https://www.w3.org/TR/2023/CRD-css-text-3-20230903/) History: https://www.w3.org/standards/history/css-text-3/ (https://www.w3.org/standards/history/css-text-3/) Implementation Report: https://test.csswg.org/harness/results/css-text-3_dev/grouped/ Test Suites: http://test.csswg.org/suites/css3-text/nightly-unstable/ https://wpt.fyi/results/css/css-text/ Feedback: CSSWG Issues Repository Editors: Elika J. Etemad / fantasai ( Apple ) Koji Ishii ( Invited Expert ) Florian Rivoal ( Invited Expert ) Suggest an Edit for this Spec: GitHub Editor Test Coverage Analysis: https://drafts.csswg.org/css-text-3/test-coverage Copyright (https://www.w3.org/policies/#copyright) © 2024 World Wide Web Consortium (https://www.w3.org/) . W3C ® liability (https://www.w3.org/policies/#Legal_Disclaimer) , trademark (https://www.w3.org/policies/#W3C_Trademarks) and permissive document license (https://www.w3.org/copyright/software-license/) rules apply. Abstract This CSS module defines properties for text manipulation and specifies their processing model. It covers line breaking, justification and alignment, white space handling, and text transformation. CSS (https://www.w3.org/TR/CSS/) is a language for describing the rendering of structured documents (such as HTML and XML) on screen, on paper, etc. Status of this document This section describes the status of this document at the time of its publication. A list of current W3C publications and the latest revision of this technical report can be found in the W3C technical reports index at https://www.w3.org/TR/. (https://www.w3.org/TR/) This document was published by the CSS Working Group (https://www.w3.org/groups/wg/css) as a Candidate Recommendation Draft using the Recommendation track (https://www.w3.org/policies/process/20231103/#recs-and-notes) . Publication as a Candidate Recommendation does not imply endorsement by W3C and its Members. A Candidate Recommendation Draft integrates changes from the previous Candidate Recommendation that the Working Group intends to include in a subsequent Candidate Recommendation Snapshot. This is a draft document and may be updated, replaced or obsoleted by other documents at any time. It is inappropriate to cite this document as other than work in progress. Please send feedback by filing issues in GitHub (preferred), including the spec code “css-text” in the title, like this: “[css-text] …summary of comment… ”. All issues and comments are archived . Alternately, feedback can be sent to the ( archived ) public mailing list www-style@w3.org .

## Spec Paragraph 3 (tag: `line-breaking:565a68`)

**Source**: CSS Text Module Level 3 (from `css-text-3.html`)
**Section ID**: `title`
**Matched keywords**: line break

> GitHub Editor Test Coverage Analysis: https://drafts.csswg.org/css-text-3/test-coverage Copyright (https://www.w3.org/policies/#copyright) © 2024 World Wide Web Consortium (https://www.w3.org/) . W3C ® liability (https://www.w3.org/policies/#Legal_Disclaimer) , trademark (https://www.w3.org/policies/#W3C_Trademarks) and permissive document license (https://www.w3.org/copyright/software-license/) rules apply. Abstract This CSS module defines properties for text manipulation and specifies their processing model. It covers line breaking, justification and alignment, white space handling, and text transformation. CSS (https://www.w3.org/TR/CSS/) is a language for describing the rendering of structured documents (such as HTML and XML) on screen, on paper, etc. Status of this document This section describes the status of this document at the time of its publication. A list of current W3C publications and the latest revision of this technical report can be found in the W3C technical reports index at https://www.w3.org/TR/. (https://www.w3.org/TR/) This document was published by the CSS Working Group (https://www.w3.org/groups/wg/css) as a Candidate Recommendation Draft using the Recommendation track (https://www.w3.org/policies/process/20231103/#recs-and-notes) . Publication as a Candidate Recommendation does not imply endorsement by W3C and its Members. A Candidate Recommendation Draft integrates changes from the previous Candidate Recommendation that the Working Group intends to include in a subsequent Candidate Recommendation Snapshot. This is a draft document and may be updated, replaced or obsoleted by other documents at any time. It is inappropriate to cite this document as other than work in progress. Please send feedback by filing issues in GitHub (preferred), including the spec code “css-text” in the title, like this: “[css-text] …summary of comment… ”. All issues and comments are archived . Alternately, feedback can be sent to the ( archived ) public mailing list www-style@w3.org . This document is governed by the 03 November 2023 W3C Process Document (https://www.w3.org/policies/process/20231103/) . This document was produced by a group operating under the W3C Patent Policy (https://www.w3.org/policies/patent-policy/20200915/) . W3C maintains a public list of any patent disclosures (https://www.w3.org/groups/wg/css/ipr) made in connection with the deliverables of the group; that page also includes instructions for disclosing a patent. An individual who has actual knowledge of a patent which the individual believes contains Essential Claim(s) (https://www.w3.org/policies/patent-policy/20200915/#def-essential) must disclose the information in accordance with section 6 of the W3C Patent Policy (https://www.w3.org/policies/patent-policy/20200915/#sec-Disclosure) . The following features are at-risk, and may be dropped during the CR period: the full-width value of text-transform the full-size-kana value of text-transform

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

