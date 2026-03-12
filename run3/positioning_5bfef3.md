# Spec Paragraph Review: Positioning — group 20/137

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Positioning** (id: `positioning`): Relative, absolute, fixed positioning

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)
- `layout/src/solver3/mod.rs` (816 lines)

## Spec Paragraph 1 (tag: `positioning:5bfef3`)

**Source**: 7.4. (from `css-position-3.html`)
**Section ID**: `comp-abspos`
**Matched keywords**: position, relative, absolute, fixed, offset

> < p style = "position: relative; margin-right: 10px; left: 10px;" I used two red hyphens to serve as a change bar. They will "float" to the left of the line containing THIS < span style = "position: absolute; top: auto; left: -1em; color: red;" -- </ span word. </ p might result in something like: The two red hyphens, indicating a change, sit in the left margin of the page on the line containing the word "THIS", regardless of what line that ends up being. First, the paragraph (whose containing block (https://www.w3.org/TR/css-display-4/#containing-block) sides are shown in the illustration) is flowed normally. Then it is offset 10px from the left edge of the containing block (thus, a right margin of 10px has been reserved in anticipation of the offset). The two hyphens acting as change bars are taken out of the flow and positioned at the current line (due to 'top: auto'), -1em from the left edge of its containing block (established by the P in its final position). The result is that the change bars seem to "float" to the left of the current line. 8. Acknowledgments This module would not have been possible without input and support from many helpful people. Thanks to Rossen Atanassov, Bert Bos, Oriol Brufau, Tantek Çelik, Arron Eicholz Sylvain Galineau, John Jansen, Chris Jones, Ian Kilpatrick, Anton Prowse. Changes Significant changes since the 11 March 2025 Working Draft (https://www.w3.org/TR/2025/WD-css-position-3-20250311/) : Defined the initial fixed containing block and its relationship to the initial containing block (https://www.w3.org/TR/css-display-4/#initial-containing-block) , to give this concept a name. See also Previous Changes (https://www.w3.org/TR/2025/WD-css-position-3-20250311/#changes) . Privacy Considerations This specification introduces no new privacy considerations. Security Considerations If an attacker is able to inject arbitrary CSS, positioned layout can make it easier to position elements the attacker has control of over arbitrary other elements of the page, potentially tricking users of the page. (There are many routes to this attack: negative margin (https://www.w3.org/TR/css-box-4/#propdef-margin) , transform (https://www.w3.org/TR/css-transforms-1/#propdef-transform) , etc. Don’t let people apply arbitrary CSS to bits of your page.) position: fixed can allow a page to emulate modal dialogs, potentially tricking a user into thinking they’re interacting with the user agent and entering in sensitive information that they page can then capture. User agents must ensure that their native dialogs are positioned in ways that the page cannot emulate; in particular, that at least some of the dialog is outside the "poisoned pixels" that web content can paint to. Conformance Document conventions Conformance requirements are expressed with a combination of descriptive assertions and RFC 2119 terminology. The key words “MUST”,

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

