# Spec Paragraph Review: Positioning — group 17/137

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Positioning** (id: `positioning`): Relative, absolute, fixed positioning

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)
- `layout/src/solver3/mod.rs` (816 lines)

## Spec Paragraph 1 (tag: `positioning:b63d0f`)

**Source**: 7.4. (from `css-position-3.html`)
**Section ID**: `comp-abspos`
**Matched keywords**: position, relative, absolute, fixed, offset

> #outer { color : red } #inner { position : absolute ; top : 200 px ; left : -100 px ; height : 130 px ; width : 130 px ; color : blue ; } the containing block (https://www.w3.org/TR/css-display-4/#containing-block) for inner becomes the initial containing block (in our example). The following illustration shows where the inner box would end up in this case. Same as before, except now the "inner text" is positioned relative to the top-left corner of the page itself. Relative and absolute positioning may be used to implement change bars, as shown in the following example. The following fragment: < p style = "position: relative; margin-right: 10px; left: 10px;" I used two red hyphens to serve as a change bar. They will "float" to the left of the line containing THIS < span style = "position: absolute; top: auto; left: -1em; color: red;" -- </ span word. </ p might result in something like: The two red hyphens, indicating a change, sit in the left margin of the page on the line containing the word "THIS", regardless of what line that ends up being. First, the paragraph (whose containing block (https://www.w3.org/TR/css-display-4/#containing-block) sides are shown in the illustration) is flowed normally. Then it is offset 10px from the left edge of the containing block (thus, a right margin of 10px has been reserved in anticipation of the offset). The two hyphens acting as change bars are taken out of the flow and positioned at the current line (due to 'top: auto'), -1em from the left edge of its containing block (established by the P in its final position). The result is that the change bars seem to "float" to the left of the current line. 8. Acknowledgments This module would not have been possible without input and support from many helpful people. Thanks to Rossen Atanassov, Bert Bos, Oriol Brufau, Tantek Çelik, Arron Eicholz Sylvain Galineau, John Jansen, Chris Jones, Ian Kilpatrick, Anton Prowse. Changes Significant changes since the 11 March 2025 Working Draft (https://www.w3.org/TR/2025/WD-css-position-3-20250311/) : Defined the initial fixed containing block and its relationship to the initial containing block (https://www.w3.org/TR/css-display-4/#initial-containing-block) , to give this concept a name. See also Previous Changes (https://www.w3.org/TR/2025/WD-css-position-3-20250311/#changes) . Privacy Considerations This specification introduces no new privacy considerations. Security Considerations If an attacker is able to inject arbitrary CSS, positioned layout can make it easier to position elements the attacker has control of

## Spec Paragraph 2 (tag: `positioning:b814b6`)

**Source**: CSS Positioned Layout Module Level 3 (from `css-position-3.html`)
**Section ID**: `title`
**Matched keywords**: position, relative, absolute, fixed, offset

> Elika J. Etemad / fantasai ( Apple ) Tab Atkins Jr. ( Google ) Former Editors: Rossen Atanassov ( Microsoft ) Arron Eicholz ( Microsoft ) Suggest an Edit for this Spec: GitHub Editor Copyright (https://www.w3.org/policies/#copyright) © 2025 World Wide Web Consortium (https://www.w3.org/) . W3C ® liability (https://www.w3.org/policies/#Legal_Disclaimer) , trademark (https://www.w3.org/policies/#W3C_Trademarks) and permissive document license (https://www.w3.org/copyright/software-license/) rules apply. Abstract This module contains defines coordinate-based positioning and offsetting schemes of CSS (https://www.w3.org/TR/CSS/) : relative positioning , sticky positioning , absolute positioning , and fixed positioning . CSS (https://www.w3.org/TR/CSS/) is a language for describing the rendering of structured documents (such as HTML and XML) on screen, on paper, etc. Status of this document This section describes the status of this document at the time of its publication. A list of current W3C publications and the latest revision of this technical report can be found in the W3C standards and drafts index. (https://www.w3.org/TR/) This document was published by the CSS Working Group (https://www.w3.org/groups/wg/css) as a Working Draft using the Recommendation track (https://www.w3.org/policies/process/20250818/#recs-and-notes) . Publication as a Working Draft does not imply endorsement by W3C and its Members. This is a draft document and may be updated, replaced or obsoleted by other documents at any time. It is inappropriate to cite this document as other than a work in progress. Please send feedback by filing issues in GitHub (preferred), including the spec code “css-position” in the title, like this: “[css-position] …summary of comment… ”. All issues and comments are archived . Alternately, feedback can be sent to the ( archived ) public mailing list www-style@w3.org . This document is governed by the 18 August 2025 W3C Process Document (https://www.w3.org/policies/process/20250818/) . This document was produced by a group operating under the W3C Patent Policy (https://www.w3.org/policies/patent-policy/20200915/) . W3C maintains a public list of any patent disclosures (https://www.w3.org/groups/wg/css/ipr) made in connection with the deliverables of the group; that page also includes instructions for disclosing a patent. An individual who has actual knowledge of a patent that the individual believes contains Essential Claim(s) (https://www.w3.org/policies/patent-policy/20200915/#def-essential) must disclose the information in accordance with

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

