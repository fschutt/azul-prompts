# Spec Paragraph Review: Display Property — group 136/229

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Display Property** (id: `display-property`): Box generation and display types

## Source Files to Read

- `layout/src/solver3/layout_tree.rs` (2352 lines)
- `css/src/props/layout/display.rs` (363 lines)
- `core/src/dom.rs` (4615 lines)

## Relevant Types

- `css/src/props/layout/display.rs:11` — enum LayoutDisplay
- `css/src/props/layout/display.rs:117` — enum LayoutFloat
- `core/src/dom.rs:63` — enum InputType
- `core/src/dom.rs:145` — struct TagId
- `core/src/dom.rs:186` — struct ScrollTagId
- `core/src/dom.rs:217` — enum ScrollbarOrientation
- `core/src/dom.rs:226` — struct DomNodeHash
- `core/src/dom.rs:240` — enum NodeType
- `core/src/dom.rs:791` — enum FormattingContext
- `core/src/dom.rs:867` — enum On
- `core/src/dom.rs:952` — struct VirtualViewNode
- `core/src/dom.rs:962` — enum IdOrClass
- `core/src/dom.rs:1001` — struct AttributeNameValue
- `core/src/dom.rs:1013` — enum AttributeType
- `core/src/dom.rs:1262` — struct NodeData
- `core/src/dom.rs:1342` — struct ComponentOrigin
- `core/src/dom.rs:1394` — struct NodeDataExt
- `core/src/dom.rs:1445` — struct DatasetMergeCallback
- `core/src/dom.rs:1538` — enum TabIndex
- `core/src/dom.rs:1593` — struct NodeFlags
- `core/src/dom.rs:2619` — struct DomId
- `core/src/dom.rs:2654` — struct DomNodeId
- `core/src/dom.rs:2678` — struct Dom

## Spec Paragraph 1 (tag: `display-property:e9a142`)

**Source**: Issues Index (from `css-inline-3.html`)
**Section ID**: `issues-index`
**Matched keywords**: display, inline box

> "128295ac": {"dfnID":"128295ac","dfnText":" ","external":true,"refSections":[{"refs":[{"id":"ref-for-percentage-value"}],"title":"4.2.3. \nPost-Alignment Shift: the baseline-shift longhand"},{"refs":[{"id":"ref-for-percentage-value\u2460"}],"title":"5.1. \nLine Spacing: the line-height property"},{"refs":[{"id":"ref-for-percentage-value\u2461"},{"id":"ref-for-percentage-value\u2462"}],"title":"7.7. \nInitial Letter Wrapping: the initial-letter-wrap property"}],"url":"https://www.w3.org/TR/css-values-4/#percentage-value"}, "131c8fac": {"dfnID":"131c8fac","dfnText":"preserved white space","external":true,"refSections":[{"refs":[{"id":"ref-for-preserved-white-space"}],"title":"2.3. \nPhantom Line Boxes"},{"refs":[{"id":"ref-for-preserved-white-space\u2460"}],"title":"5.3. \nCalculating the Logical Height Contributions (\u201cLayout Bounds\u201d) of Inline Boxes"}],"url":"https://www.w3.org/TR/css-text-4/#preserved-white-space"}, "148eb1d2": {"dfnID":"148eb1d2","dfnText":"none","external":true,"refSections":[{"refs":[{"id":"ref-for-valdef-shape-outside-none"}],"title":"7.7. \nInitial Letter Wrapping: the initial-letter-wrap property"}],"url":"https://www.w3.org/TR/css-shapes-1/#valdef-shape-outside-none"}, "15d5b5ce": {"dfnID":"15d5b5ce","dfnText":"last-baseline alignment","external":true,"refSections":[{"refs":[{"id":"ref-for-last-baseline-alignment"},{"id":"ref-for-last-baseline-alignment\u2460"}],"title":"4.2.1. \nAlignment Baseline Source: the baseline-source longhand"}],"url":"https://www.w3.org/TR/css-align-3/#last-baseline-alignment"}, "18bb1084": {"dfnID":"18bb1084","dfnText":"inline size","external":true,"refSections":[{"refs":[{"id":"ref-for-inline-size"}],"title":"7.5.6. \nAlignment Within an Initial Letter Box"},{"refs":[{"id":"ref-for-inline-size\u2460"}],"title":"7.6.2. \nInline Kerning"}],"url":"https://www.w3.org/TR/css-writing-modes-4/#inline-size"}, "18e89fe6": {"dfnID":"18e89fe6","dfnText":"word-spacing","external":true,"refSections":[{"refs":[{"id":"ref-for-propdef-word-spacing"}],"title":"7.8.1. \nInline Flow Layout: Alignment, Justification, and White Space"}],"url":"https://www.w3.org/TR/CSS21/text.html#propdef-word-spacing"}, "1a7375ef": {"dfnID":"1a7375ef","dfnText":"word separator","external":true,"refSections":[{"refs":[{"id":"ref-for-word-separator"}],"title":"7.8.1. \nInline Flow Layout: Alignment, Justification, and White Space"}],"url":"https://www.w3.org/TR/css-text-4/#word-separator"}, "1b6b4591": {"dfnID":"1b6b4591","dfnText":"max size","external":true,"refSections":[{"refs":[{"id":"ref-for-max-width"}],"title":"7.5.5. \nSizing the Initial Letter Box"}],"url":"https://www.w3.org/TR/css-sizing-3/#max-width"}, "1e41af8f": {"dfnID":"1e41af8f","dfnText":"inside","external":true,"refSections":[{"refs":[{"id":"ref-for-valdef-list-style-position-inside"}],"title":"7.3.1. \nApplicability"}],"url":"https://www.w3.org/TR/css-lists-3/#valdef-list-style-position-inside"}, "219a15e3": {"dfnID":"219a15e3","dfnText":"content language","external":true,"refSections":[{"refs":[{"id":"ref-for-content-language"}],"title":"3.1. \nIntroduction to Baselines"},{"refs":[{"id":"ref-for-content-language\u2460"}],"title":"\nA.2: Synthesizing Baselines (and Other Font Metrics) for Text"}],"url":"https://www.w3.org/TR/css-text-4/#content-language"}, "21ec9802": {"dfnID":"21ec9802","dfnText":"inherit","external":true,"refSections":[{"refs":[{"id":"ref-for-css-inheritance"}],"title":"\nChanges"}],"url":"https://drafts.csswg.org/css-cascade-5/#css-inheritance"}, "2218854e": {"dfnID":"2218854e","dfnText":"forced break","external":true,"refSections":[{"refs":[{"id":"ref-for-forced-break"}],"title":"7.9.4. \nInteraction with Fragmentation (Pagination)"}],"url":"https://www.w3.org/TR/css-break-4/#forced-break"}, "22dc0499": {"dfnID":"22dc0499","dfnText":"preferred width","external":true,"refSections":[{"refs":[{"id":"ref-for-width"}],"title":"7.5.5. \nSizing the Initial Letter Box"}],"url":"https://www.w3.org/TR/css-sizing-3/#width"}, "2351701b": {"dfnID":"2351701b","dfnText":"inline-block","external":true,"refSections":[{"refs":[{"id":"ref-for-valdef-display-inline-block"}],"title":"4.2.1. \nAlignment Baseline Source: the baseline-source longhand"}],"url":"https://www.w3.org/TR/css-display-3/#valdef-display-inline-block"}, "2355631a": {"dfnID":"2355631a","dfnText":"min size","external":true,"refSections":[{"refs":[{"id":"ref-for-min-width"}],"title":"7.5.5. \nSizing the Initial Letter Box"}],"url":"https://www.w3.org/TR/css-sizing-3/#min-width"}, "24e3d3d6": {"dfnID":"24e3d3d6","dfnText":"typographic character unit","external":true,"refSections":[{"refs":[{"id":"ref-for-typographic-character-unit"}],"title":"7.7. \nInitial Letter Wrapping: the initial-letter-wrap property"},{"refs":[{"id":"ref-for-typographic-character-unit\u2460"}],"title":"7.8.1. \nInline Flow Layout: Alignment, Justification, and White Space"}],"url":"https://www.w3.org/TR/css-text-4/#typographic-character-unit"}, "276c9ab1": {"dfnID":"276c9ab1","dfnText":"forced line break","external":true,"refSections":[{"refs":[{"id":"ref-for-forced-line-break\u2460"}],"title":"2.3. \nPhantom Line Boxes"}],"url":"https://www.w3.org/TR/css-text-4/#forced-line-break"},

**Full spec**: https://www.w3.org/TR/CSS22/visuren.html#display-prop, https://www.w3.org/TR/css-display-3/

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

