# Spec Paragraph Review: Width Calculation — group 47/47

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Width Calculation** (id: `width-calculation`): Computing widths for different box types

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)
- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `width-calculation:7b049f`)

**Source**: CSS Box Sizing Module Level 3 (from `css-sizing-3.html`)
**Section ID**: `title`
**Matched keywords**: width

> Tab Atkins ( Google ) Elika J. Etemad / fantasai ( Invited Expert ) Suggest an Edit for this Spec: GitHub Editor Copyright (https://www.w3.org/Consortium/Legal/ipr-notice#Copyright) © 2021 W3C (https://www.w3.org/) ® ( MIT , ERCIM , Keio , Beihang ). W3C liability (https://www.w3.org/Consortium/Legal/ipr-notice#Legal_Disclaimer) , trademark (https://www.w3.org/Consortium/Legal/ipr-notice#W3C_Trademarks) and permissive document license (https://www.w3.org/Consortium/Legal/2015/copyright-software-and-document) rules apply. Abstract This module extends the CSS sizing properties with keywords that represent content-based "intrinsic" sizes and context-based "extrinsic" sizes, allowing CSS to more easily describe boxes that fit their content or fit into a particular layout context. CSS (https://www.w3.org/TR/CSS/) is a language for describing the rendering of structured documents (such as HTML and XML) on screen, on paper, etc. Status of this document This section describes the status of this document at the time of its publication. A list of current W3C publications and the latest revision of this technical report can be found in the W3C technical reports index at https://www.w3.org/TR/. (https://www.w3.org/TR/) This document was published by the CSS Working Group (https://www.w3.org/groups/wg/css) as a Working Draft using the Recommendation track (https://www.w3.org/2021/Process-20211102/#recs-and-notes) . Publication as a Working Draft does not imply endorsement by W3C and its Members. This is a draft document and may be updated, replaced or obsoleted by other documents at any time. It is inappropriate to cite this document as other than work in progress. Please send feedback by filing issues in GitHub (preferred), including the spec code “css-sizing” in the title, like this: “[css-sizing] …summary of comment… ”. All issues and comments are archived . Alternately, feedback can be sent to the ( archived ) public mailing list www-style@w3.org . This document is governed by the 2 November 2021 W3C Process Document (https://www.w3.org/2021/Process-20211102/) . This document was produced by a group operating under the W3C Patent Policy (https://www.w3.org/Consortium/Patent-Policy-20200915/) . W3C maintains a public list of any patent disclosures (https://www.w3.org/2004/01/pp-impl/32061/status) made in connection with the deliverables of the group; that page also includes instructions for disclosing a patent. An individual who has actual knowledge of a patent which the individual believes contains Essential Claim(s) (https://www.w3.org/Consortium/Patent-Policy-20200915/#def-essential) must disclose the information in accordance with section 6 of the W3C Patent Policy (https://www.w3.org/Consortium/Patent-Policy-20200915/#sec-Disclosure) . The following features are at-risk, and may be dropped during the CR period: Additions to column-width (https://www.w3.org/TR/css-multicol-1/#propdef-column-width)

**Full spec**: https://www.w3.org/TR/CSS22/visudet.html#Computing_widths_and_margins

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

