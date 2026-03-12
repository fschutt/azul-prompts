# Spec Paragraph Review: Positioning — group 13/137

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Positioning** (id: `positioning`): Relative, absolute, fixed positioning

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)
- `layout/src/solver3/mod.rs` (816 lines)

## Spec Paragraph 1 (tag: `positioning:b177ef`)

**Source**: CSS Positioned Layout Module Level 3 (from `css-position-3.html`)
**Section ID**: `title`
**Matched keywords**: position, relative, absolute, fixed, offset

> https://www.w3.org/TR/css-position-3/ (https://www.w3.org/TR/css-position-3/) Editor's Draft: https://drafts.csswg.org/css-position-3/ History: https://www.w3.org/standards/history/css-position-3/ (https://www.w3.org/standards/history/css-position-3/) Feedback: CSSWG Issues Repository Inline In Spec in Wiki Editors: Elika J. Etemad / fantasai ( Apple ) Tab Atkins Jr. ( Google ) Former Editors: Rossen Atanassov ( Microsoft ) Arron Eicholz ( Microsoft ) Suggest an Edit for this Spec: GitHub Editor Copyright (https://www.w3.org/policies/#copyright) © 2025 World Wide Web Consortium (https://www.w3.org/) . W3C ® liability (https://www.w3.org/policies/#Legal_Disclaimer) , trademark (https://www.w3.org/policies/#W3C_Trademarks) and permissive document license (https://www.w3.org/copyright/software-license/) rules apply. Abstract This module contains defines coordinate-based positioning and offsetting schemes of CSS (https://www.w3.org/TR/CSS/) : relative positioning , sticky positioning , absolute positioning , and fixed positioning . CSS (https://www.w3.org/TR/CSS/) is a language for describing the rendering of structured documents (such as HTML and XML) on screen, on paper, etc. Status of this document This section describes the status of this document at the time of its publication. A list of current W3C publications and the latest revision of this technical report can be found in the W3C standards and drafts index. (https://www.w3.org/TR/) This document was published by the CSS Working Group (https://www.w3.org/groups/wg/css) as a Working Draft using the Recommendation track (https://www.w3.org/policies/process/20250818/#recs-and-notes) . Publication as a Working Draft does not imply endorsement by W3C and its Members. This is a draft document and may be updated, replaced or obsoleted by other documents at any time. It is inappropriate to cite this document as other than a work in progress. Please send feedback by filing issues in GitHub (preferred), including the spec code “css-position” in the title, like this: “[css-position] …summary of comment… ”. All issues and comments are archived . Alternately, feedback can be sent to the ( archived ) public mailing list www-style@w3.org . This document is governed by the 18 August 2025 W3C Process Document (https://www.w3.org/policies/process/20250818/) .

**Full spec**: https://www.w3.org/TR/CSS22/visuren.html#positioning-scheme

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

