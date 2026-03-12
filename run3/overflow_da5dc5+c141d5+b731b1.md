# Spec Paragraph Review: Overflow — group 24/144

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Overflow** (id: `overflow`): Overflow clipping, scrolling, and BFC establishment

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)
- `layout/src/solver3/getters.rs` (4632 lines)
- `css/src/props/layout/overflow.rs` (345 lines)

## Relevant Types

- `css/src/props/layout/overflow.rs:13` — enum LayoutOverflow
- `css/src/props/layout/overflow.rs:149` — enum StyleScrollbarGutter
- `css/src/props/layout/overflow.rs:236` — struct StyleOverflowClipMargin

## Spec Paragraph 1 (tag: `overflow:da5dc5`)

**Source**: Bidi ellipsis examples (from `css-overflow-3.html`)
**Section ID**: `bidi-ellipsis`
**Matched keywords**: overflow, hidden, scroll, clip

> div { font-family : monospace ; white-space : pre ; overflow : hidden ; width : 9 ch ; text-overflow : ellipsis ; } Sample HTML fragments, renderings, and your browser: HTML Reference rendering Your Browser < div שלום 123456 </ div 123456 ם… שלום 123456 < div dir = rtl שלום 123456 </ div …456 שלום שלום 123456 ellipsing details Ellipsing only affects rendering and must not affect layout nor dispatching of pointer events: The UA should dispatch any pointer event on the ellipsis to the elided element, as if text-overflow had been none . The ellipsis is styled and baseline-aligned according to the block. Ellipsing occurs after relative positioning and other graphical transformations. If there is insufficient space for the ellipsis, then clip the rendering of the ellipsis itself (on the same side that neutral characters on the line would have otherwise been clipped with the text-overflow:clip value). user interaction with ellipsis When the user is interacting with content (e.g. editing, selecting, scrolling), the user agent may treat text-overflow: ellipsis as text-overflow: clip . Selecting the ellipsis should select the ellipsed text. If all of the ellipsed text is selected, UAs should show selection of the ellipsis. Behavior of partially-selected ellipsed text is up to the UA. Example(s): text-overflow examples These examples demonstrate setting the text-overflow of a block container element that has text which overflows its dimensions: sample CSS for a div: div { font-family : Helvetica , sans-serif ; line-height : 1.1 ; width : 3.1 em ; padding : .2 em ; border : solid .1 em black ; margin : 1 em 0 ; } sample HTML fragments, renderings, and your browser: HTML sample rendering your browser < div CSS IS AWESOME, YES </ div First, a box with text drawing outside of it. CSS IS AWESOME, YES < div style = " text-overflow:clip; overflow:hidden"

## Spec Paragraph 2 (tag: `overflow:c141d5`)

**Source**: 5.1. (from `css-overflow-3.html`)
**Section ID**: `text-overflow`
**Matched keywords**: overflow, hidden, scroll, clip

> Render an ellipsis character (U+2026) to represent clipped inline content. Implementations may substitute a more language, script, or writing-mode appropriate ellipsis character, or three dots "..." if the ellipsis character is unavailable. The term "character" is used in this property definition for better readability and means "grapheme cluster" [UAX29] for implementation purposes. For the ellipsis value implementations must hide characters and atomic inline-level elements (https://www.w3.org/TR/CSS2/visuren.html#inline-boxes) at the end (https://www.w3.org/TR/css-writing-modes-4/#end) edge of the line as necessary to fit the ellipsis, and place the ellipsis immediately adjacent to the end edge of the remaining inline content. The first character or atomic inline-level element (https://www.w3.org/TR/CSS2/visuren.html#inline-boxes) on a line must be clipped rather than ellipsed. Bidi ellipsis examples These examples demonstrate which characters get hidden to make room for the ellipsis in a bidi situation: those visually at the end edge of the line. Sample CSS: div { font-family : monospace ; white-space : pre ; overflow : hidden ; width : 9 ch ; text-overflow : ellipsis ; } Sample HTML fragments, renderings, and your browser: HTML Reference rendering Your Browser < div שלום 123456 </ div 123456 ם… שלום 123456 < div dir = rtl שלום 123456 </ div …456 שלום שלום 123456 ellipsing details Ellipsing only affects rendering and must not affect layout nor dispatching of pointer events: The UA should dispatch any pointer event on the ellipsis to the elided element, as if text-overflow had been none . The ellipsis is styled and baseline-aligned according to the block. Ellipsing occurs after relative positioning and other graphical transformations. If there is insufficient space for the ellipsis, then clip the rendering of the ellipsis itself (on the same side that neutral characters on the line would have otherwise been clipped with the text-overflow:clip value). user interaction with ellipsis When the user is interacting with content (e.g. editing, selecting, scrolling), the user agent may treat text-overflow: ellipsis as text-overflow: clip . Selecting the ellipsis should select the ellipsed text. If all of the ellipsed text is selected, UAs should show selection of the ellipsis. Behavior of partially-selected ellipsed text is up to the UA. Example(s): text-overflow examples

## Spec Paragraph 3 (tag: `overflow:b731b1`)

**Source**: text-overflow examples (from `css-overflow-3.html`)
**Section ID**: `text-overflow-examples`
**Matched keywords**: overflow, hidden, scroll, clip

> div.crawlbar { text-overflow : ellipsis ; height : 2 em ; overflow : scroll ; white-space : nowrap ; width : 15 em ; border : 1 em solid black ; } sample HTML fragment: < div class = "crawlbar" CSS is awesome, especially when you can scroll to see extra text instead of just having it overlap other text by default. </ div demonstration of sample CSS and HTML: CSS is awesome, especially when you can scroll to see extra text instead of just having it overlap other text by default. While the content is being scrolled, implementations may adjust their rendering of ellipses (e.g. align to the box edge rather than line edge). Appendix A. Privacy Considerations This specification introduces no new privacy concerns. Appendix B. Security Considerations This specification introduces no new security concerns. Appendix C. Changes This appendix is informative . Significant changes since the 29 March 2023 Working Draft (https://www.w3.org/TR/2023/WD-css-overflow-3-20230329/) : Define that overflow: hidden is treated as overflow: clip on replaced elements (https://www.w3.org/TR/css-display-4/#replaced-element) . ( Issue 7714 ) Redefine the interaction of overflowing content distribution (https://www.w3.org/TR/css-align-3/#content-distribute) and scroll containers to not impact layout, but to only affect the extent of the scrollable overflow area . ( Issue 4957 ) Defined some more terminology to help other specs connect to concepts in this one. See also Previous Changes (https://www.w3.org/TR/2023/WD-css-overflow-3-20230329/#changes) . Acknowledgments Thanks especially to the feedback from Rossen Atanassov, Tab Atkins, Bert Bos, Tantek Çelik, John Daggett, Daniel Glazman, Vincent Hardy, Ian Kilpatrick, Håkon Wium Lie, Peter Linss, Robert O’Callahan, Florian Rivoal, Alan Stearns, Steve Zilles, and all the rest of the www-style community. Conformance Document conventions Conformance requirements are expressed with a combination of descriptive assertions and RFC 2119 terminology. The key words “MUST”, “MUST NOT”, “REQUIRED”, “SHALL”, “SHALL NOT”, “SHOULD”, “SHOULD NOT”, “RECOMMENDED”, “MAY”, and “OPTIONAL” in the normative parts of this document are to be interpreted as described in RFC 2119. However, for readability, these words do not appear in all uppercase letters in this specification. All of the text of this specification is normative except sections explicitly marked as non-normative, examples, and notes. [RFC2119]

**Full spec**: https://www.w3.org/TR/CSS22/visufx.html, https://www.w3.org/TR/css-overflow-3/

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

