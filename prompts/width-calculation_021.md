# Spec Paragraph Review: Width Calculation — paragraph 21/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Width Calculation** (id: `width-calculation`): Computing widths for different box types

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1730 lines)
- `layout/src/solver3/fc.rs` (7279 lines)

## Spec Paragraph to Verify

**Source**:  (from `css-text-3.html`)
**Matched keywords**: width, margin-left, margin-right, auto

> img { vertical-align: middle; } span[lang] { font-size: 125%; line-height: 1; vertical-align: middle; } /* Bidi & spaces example */ .egbidiwsaA,.egbidiwsbB,.egbidiwsaB,.egbidiwsbC { white-space: pre; font-size: 80%; font-family: monospace; vertical-align: 2px; margin: 1px; } .egbidiwsaA { background: lime; padding: 2px; } .egbidiwsbB { border: 2px solid blue; } .egbidiwsaB { background: yellow; border: 2px dotted white; } .egbidiwsbC { border:2px dotted red; } .hyphens-ex { border: thin solid black; display: inline-block; padding: 4pt; } /* Start Letter-spacing Tutorial */ .ls-ex { font-size: 200%; margin-left: 1em; margin-right: 1em; } .ls-fixed-width { width: 10em; } .color-box { background: rgb(224, 203, 82); } .bad { color: red; } .good { color: green; } /* End Letter-spacing Tutorial */ .char { border: 1px dotted gray; } .quarter { font-size: 25%; } tt[lang="ja"] { font-family: "MS Gothic", "Osaka", monospace; } div.figure table { margin: auto; } .feedback { background: #FFEECC; border-color: orange; } .feedback:before { content: "Info Needed"; color: #FF8800; } .data .no { color: red; } .data .ok { color: green; } .data th em { display: block; font-size: smaller; font-weight: normal; font-style: italic; } .no-quote.no-quote::before, .no-quote.no-quote::after { content: none; } /* Displaying the output of text layout, particularly when line-breaking is being invoked, and thus having a visible width is good. */ pre.output { margin: 1em; border: solid thin silver; padding: 0.25em; display: table; } #jp-title-break td samp, #jp-title-break td pre { font-size: 1.5em; width: 9em; line-height: 2; padding: 0.5em 1em; display: block; margin: auto; border: solid gray 1px; background: white; } .pairs-table th { text-align: center; } /* Boilerplate: style-autolinks */ .css.css, .property.property, .descriptor.descriptor { color: var(--a-normal-text); font-size: inherit; font-family: inherit; } .css::before, .property::before, .descriptor::before { content: "‘"; } .css::after, .property::after, .descriptor::after { content: "’"; } .property, .descriptor { /* Don't wrap property and descriptor names */ white-space: nowrap; } .type { /* CSS value */ font-style: italic; } pre .property::before, pre .property::after { content: ""; } [data-link-type="property"]::before, [data-link-type="propdesc"]::before, [data-link-type="descriptor"]::before, [data-link-type="value"]::before, [data-link-type="function"]::before, [data-link-type="at-rule"]::before, [data-link-type="selector"]::before, [data-link-type="maybe"]::before { content: "‘"; } [data-link-type="property"]::after, [data-link-type="propdesc"]::after, [data-link-type="descriptor"]::after, [data-link-type="value"]::after, [data-link-type="function"]::after, [data-link-type="at-rule"]::after, [data-link-type="selector"]::after, [data-link-type="maybe"]::after { content: "’"; } [data-link-type].production::before, [data-link-type].production::after, .prod [data-link-type]::before, .prod [data-link-type]::after { content: ""; } [data-link-type=element], [data-link-type=element-attr] { font-family: Menlo, Consolas, "DejaVu Sans Mono", monospace; font-size: .9em; } [data-link-type=element]::before { content: " " } [data-link-type=biblio] { white-space: pre; } @media (prefers-color-scheme: dark) { :root { --selflink-text: black; --selflink-bg: silver; --selflink-hover-text: white; } } /* Boilerplate: style-colors */ /* Any --*-text not paired with a --*-bg is assumed to have a transparent bg */ :root { color-scheme: light dark; --text: black; --bg: white; --unofficial-watermark: url(https://www.w3.org/StyleSheets/TR/2016/logos/UD-watermark); --logo-bg: #1a5e9a; --logo-active-bg: #c00; --logo-text: white; --tocnav-normal-text: #707070; --tocnav-normal-bg: var(--bg); --tocnav-hover-text: var(--tocnav-normal-text); --tocnav-hover-bg: #f8f8f8; --tocnav-active-text: #c00; --tocnav-active-bg: var(--tocnav-normal-bg); --tocsidebar-text: var(--text); --tocsidebar-bg: #f7f8f9; --tocsidebar-shadow: rgba(0,0,0,.1); --tocsidebar-heading-text: hsla(203,20%,40%,.7); --toclink-text: var(--text); --toclink-underline: #3980b5; --toclink-visited-text: var(--toclink-text); --toclink-visited-underline: #054572; --heading-text: #005a9c; --hr-text: var(--text); --algo-border: #def; --del-text: red;

**Full spec**: https://www.w3.org/TR/CSS22/visudet.html#Computing_widths_and_margins

## Instructions

1. Read the source files above
2. Find the code that implements (or should implement) what this paragraph describes
3. Check:
   - Is the requirement from this paragraph implemented at all?
   - If yes, does the implementation match the spec exactly?
   - Are edge cases from the paragraph handled?
   - Are there TODO/FIXME/HACK comments near the relevant code?

## Response Format

**IMPLEMENTED**: yes | partially | no

**LOCATION**: file:line where this is (or should be) implemented

**VERDICT**: `PASS` | `MINOR_ISSUES` | `NEEDS_CHANGES` | `NOT_IMPLEMENTED`

**DETAILS**: Explain what the code does vs what the paragraph requires.
Quote specific lines. If there are issues, describe the fix.

