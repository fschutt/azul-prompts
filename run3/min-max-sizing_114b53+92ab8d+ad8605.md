# Spec Paragraph Review: Min/Max Width & Height — group 6/14

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Min/Max Width & Height** (id: `min-max-sizing`): min-width, max-width, min-height, max-height constraints

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)

## Spec Paragraph 1 (tag: `min-max-sizing:114b53`)

**Source**: Informative References (from `css-sizing-3.html`)
**Section ID**: `informative`
**Matched keywords**: min-width, max-width, min-height, max-height

> Anne van Kesteren. DOM Standard . Living Standard. URL: https://dom.spec.whatwg.org/ Property Index Name Value Initial Applies to Inh. %ages Ani­mat­able Anim­ation type Canonical order Com­puted value box-sizing content-box | border-box content-box all elements that accept width or height no N/A discrete per grammar specified keyword height auto | <length-percentage | min-content | max-content | fit-content(<length-percentage ) auto all elements except non-replaced inlines no relative to width/height of containing block by computed value type, recursing into fit-content() per grammar as specified, with <length-percentage values computed max-height none | <length-percentage | min-content | max-content | fit-content(<length-percentage ) none all elements that accept width or height no relative to width/height of containing block by computed value, recursing into fit-content() per grammar as specified, with <length-percentage values computed max-width none | <length-percentage | min-content | max-content | fit-content(<length-percentage ) none all elements that accept width or height no relative to width/height of containing block by computed value, recursing into fit-content() per grammar as specified, with <length-percentage values computed min-height auto | <length-percentage | min-content | max-content | fit-content(<length-percentage ) auto all elements that accept width or height no relative to width/height of containing block by computed value, recursing into fit-content() per grammar as specified, with <length-percentage values computed min-width auto | <length-percentage | min-content | max-content | fit-content(<length-percentage ) auto all elements that accept width or height no relative to width/height of containing block by computed value, recursing into fit-content() per grammar as specified, with <length-percentage values computed width auto | <length-percentage | min-content | max-content | fit-content(<length-percentage ) auto all elements except non-replaced inlines no relative to width/height of containing block by computed value type, recursing into fit-content() per grammar as specified, with <length-percentage values computed Issues Index This spec needs illustrations! See issue . ↵ We would like to define shorthands for each pair of sizing properties (e.g. width and height )

## Spec Paragraph 2 (tag: `min-max-sizing:92ab8d`)

**Source**: 5.2.1. Intrinsic Contributions of Percentage-Sized Boxes (from `css-sizing-3.html`)
**Section ID**: `cyclic-percentage-contribution`
**Matched keywords**: max-width, min-height, max-height

> < article style = "height:100px; min-height: min-content;" < aside style = "height: 200%;" < div style = "height: 150px;" </ div </ aside < section style = "height: 30px;" </ section </ article This is a variation on the first code block, and follows a similar path; the <aside initially wants to compute to 200px tall (200% of the 100px containing block height). When we calculate the effects of min-height , the percentage behaves as auto , causing it to become 150px tall, and the total min-content height of the containing block to be 180px tall. Since this is larger than 100px, the <article gets clamped to 180px, the percentage resolves against this new height, and the <aside ends up being 360px tall, overflowing the <article 5.2.2. Compressible Replaced Elements In addition to the replaced elements (https://www.w3.org/TR/css-display-3/#replaced-element) listed in HTML§14.4 [HTML] , the following HTML elements are also considered to be replaced elements for the purpose of the percentage-sized replaced element rule above, and can have their min-content contribution compressed when their width / height or max-width / max-height is expressed with a cyclic percentage size: input with any type that is not "button-like"; this can vary depending on the UA. A type is "button-like" in a particular UA if it displays similar to a button element, where it can contains actual content that determines the layout of the element. In most UAs, the "button", "reset", "submit", and "color" types are button-like; the "file" type is also partially button-like in some UAs, when it’s displayed as a combination of a text input (shrinkable) and a button (button-like, and thus not shrinkable). select , textarea , progress , meter , marquee .

## Spec Paragraph 3 (tag: `min-max-sizing:ad8605`)

**Source**: 5.2.1. Intrinsic Contributions of Percentage-Sized Boxes (from `css-sizing-3.html`)
**Section ID**: `cyclic-percentage-contribution`
**Matched keywords**: max-width, min-height, max-height

> < article style = "height:auto; min-height: min-content;" < aside style = "height: 50%;" < div class = block style = "height: 150px;" </ div </ aside < section style = "height: 30px;" </ section </ article In this case, the percentage on the <aside won’t normally resolve, because the containing block’s height is auto (and thus depends on the size of its contents). Instead it behaves as auto , resulting in a height of 150px for the <aside , and an initial height of 180px for the <article The min-height doesn’t change this; height: min-content; acts similarly to height: auto; and results in the same sizes. < article style = "height:100px; min-height: min-content;" < aside style = "height: 200%;" < div style = "height: 150px;" </ div </ aside < section style = "height: 30px;" </ section </ article This is a variation on the first code block, and follows a similar path; the <aside initially wants to compute to 200px tall (200% of the 100px containing block height). When we calculate the effects of min-height , the percentage behaves as auto , causing it to become 150px tall, and the total min-content height of the containing block to be 180px tall. Since this is larger than 100px, the <article gets clamped to 180px, the percentage resolves against this new height, and the <aside ends up being 360px tall, overflowing the <article 5.2.2. Compressible Replaced Elements In addition to the replaced elements (https://www.w3.org/TR/css-display-3/#replaced-element) listed in HTML§14.4 [HTML] , the following HTML elements are also considered to be replaced elements for the purpose of the percentage-sized replaced element rule above, and can have their min-content contribution compressed when their width / height or max-width / max-height is expressed with a cyclic percentage size: input with any type that is not "button-like";

**Full spec**: https://www.w3.org/TR/CSS22/visudet.html#min-max-widths, https://www.w3.org/TR/CSS22/visudet.html#min-max-heights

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

