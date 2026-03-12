# Spec Paragraph Review: Block Formatting Context — group 66/69

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Block Formatting Context** (id: `block-formatting-context`): BFC establishment and block layout

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `block-formatting-context:698286`)

**Source**: W3C Candidate Recommendation, 30 July 2019 (from `css-writing-modes-4.html`)
**Section ID**: `subtitle`
**Matched keywords**: vertical

> https://www.w3.org/TR/css-writing-modes-4/ (https://www.w3.org/TR/css-writing-modes-4/) Editor's Draft: https://drafts.csswg.org/css-writing-modes-4/ Previous Versions: https://www.w3.org/TR/2018/CR-css-writing-modes-4-20180524/ (https://www.w3.org/TR/2018/CR-css-writing-modes-4-20180524/) Test Suite: http://test.csswg.org/suites/css-writing-modes-3_dev/nightly-unstable/ Issue Tracking: Tracker (https://www.w3.org/Style/CSS/Tracker/products/30) Inline In Spec GitHub Issues Editors: Elika J. Etemad / fantasai ( Invited Expert ) Koji Ishii ( Google ) Former Editors: Shinyu Murakami ( Antenna House ) Paul Nelson ( Microsoft ) Michel Suignard ( Microsoft ) Suggest an Edit for this Spec: GitHub Editor Copyright (https://www.w3.org/Consortium/Legal/ipr-notice#Copyright) © 2019 W3C (https://www.w3.org/) ® ( MIT , ERCIM , Keio , Beihang ). W3C liability (https://www.w3.org/Consortium/Legal/ipr-notice#Legal_Disclaimer) , trademark (https://www.w3.org/Consortium/Legal/ipr-notice#W3C_Trademarks) and permissive document license (https://www.w3.org/Consortium/Legal/2015/copyright-software-and-document) rules apply. Abstract CSS Writing Modes Level 4 defines CSS support for various writing modes and their combinations, including left-to-right and right-to-left text ordering as well as horizontal and vertical orientations. CSS (https://www.w3.org/TR/CSS/) is a language for describing the rendering of structured documents (such as HTML and XML) on screen, on paper, etc. Status of this document This section describes the status of this document at the time of its publication. Other documents may supersede this document. A list of current W3C publications and the latest revision of this technical report can be found in the W3C technical reports index at https://www.w3.org/TR/. (https://www.w3.org/TR/) This document was produced by the CSS Working Group (https://www.w3.org/Style/CSS/members) as a Candidate Recommendation. This document is intended to become a W3C Recommendation. This document will remain a Candidate Recommendation at least until 28 August 2019 in order to ensure the opportunity for wide review. GitHub Issues are preferred for discussion of this specification. When filing an issue, please put the text “css-writing-modes” in the title, preferably like this: “[css-writing-modes] …summary of comment… ”. All issues and comments are archived , and there is also a historical archive .

## Spec Paragraph 2 (tag: `block-formatting-context:626b8d`)

**Source**: W3C Candidate Recommendation, 30 July 2019 (from `css-writing-modes-4.html`)
**Section ID**: `subtitle`
**Matched keywords**: vertical

> Inline In Spec GitHub Issues Editors: Elika J. Etemad / fantasai ( Invited Expert ) Koji Ishii ( Google ) Former Editors: Shinyu Murakami ( Antenna House ) Paul Nelson ( Microsoft ) Michel Suignard ( Microsoft ) Suggest an Edit for this Spec: GitHub Editor Copyright (https://www.w3.org/Consortium/Legal/ipr-notice#Copyright) © 2019 W3C (https://www.w3.org/) ® ( MIT , ERCIM , Keio , Beihang ). W3C liability (https://www.w3.org/Consortium/Legal/ipr-notice#Legal_Disclaimer) , trademark (https://www.w3.org/Consortium/Legal/ipr-notice#W3C_Trademarks) and permissive document license (https://www.w3.org/Consortium/Legal/2015/copyright-software-and-document) rules apply. Abstract CSS Writing Modes Level 4 defines CSS support for various writing modes and their combinations, including left-to-right and right-to-left text ordering as well as horizontal and vertical orientations. CSS (https://www.w3.org/TR/CSS/) is a language for describing the rendering of structured documents (such as HTML and XML) on screen, on paper, etc. Status of this document This section describes the status of this document at the time of its publication. Other documents may supersede this document. A list of current W3C publications and the latest revision of this technical report can be found in the W3C technical reports index at https://www.w3.org/TR/. (https://www.w3.org/TR/) This document was produced by the CSS Working Group (https://www.w3.org/Style/CSS/members) as a Candidate Recommendation. This document is intended to become a W3C Recommendation. This document will remain a Candidate Recommendation at least until 28 August 2019 in order to ensure the opportunity for wide review. GitHub Issues are preferred for discussion of this specification. When filing an issue, please put the text “css-writing-modes” in the title, preferably like this: “[css-writing-modes] …summary of comment… ”. All issues and comments are archived , and there is also a historical archive . A draft implementation report is not yet available. Publication as a Candidate Recommendation does not imply endorsement by the W3C Membership. This is a draft document and may be updated, replaced or obsoleted by other documents at any time. It is inappropriate to cite this document as other than work in progress. This document was produced by a group operating under the W3C Patent Policy (https://www.w3.org/Consortium/Patent-Policy/) . W3C maintains a public list of any patent disclosures (https://www.w3.org/2004/01/pp-impl/32061/status) made in connection with the deliverables of the group; that page also includes instructions for disclosing a patent.

**Full spec**: https://www.w3.org/TR/CSS22/visuren.html#block-formatting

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

