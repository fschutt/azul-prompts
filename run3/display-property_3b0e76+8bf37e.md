# Spec Paragraph Review: Display Property — group 118/229

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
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

## Spec Paragraph 1 (tag: `display-property:3b0e76`)

**Source**: 4.2.3. Post-Alignment Shift: the baseline-shift longhand (from `css-inline-3.html`)
**Section ID**: `baseline-shift-property`
**Matched keywords**: display, inline box

> Raise by the offset appropriate for superscripts of the parent’s box. The UA may use the parent’s font metrics to find this offset; otherwise it defaults to raising by one third of the parent’s used font-size (https://www.w3.org/TR/CSS21/fonts.html#propdef-font-size) . top Align the line-over (https://www.w3.org/TR/css-writing-modes-4/#line-over) edge of the aligned subtree with the line-over edge of the line box . center Align the center of the aligned subtree with the center of the line box . bottom Align the line-under (https://www.w3.org/TR/css-writing-modes-4/#line-under) edge of the aligned subtree with the line-under edge of the line box . The aligned subtree of an inline box (https://www.w3.org/TR/css-display-3/#inline-box) contains the layout bounds of that box and the aligned subtrees of all child inline boxes whose computed alignment-baseline value is not itself a line-relative shift value . The line-over (https://www.w3.org/TR/css-writing-modes-4/#line-over) edge of the aligned subtree is the highest over (https://www.w3.org/TR/css-writing-modes-4/#over) edge of the layout bounds in the subtree, and the line-under (https://www.w3.org/TR/css-writing-modes-4/#line-under) edge is analogously the lowest. The line-relative shift values don’t fit perfectly in the dichotomy between alignment-baseline and baseline-shift . There’s decent arguments for either option. They’re currently drafted here, but if there’s a strong argument to move them, please file an issue for consideration. 4.2.3.1. Legacy Values for SVG User agents may additionally support the keyword baseline as computing to 0 if is necessary for them to support legacy SVG content. This value is not allowed in the vertical-align shorthand. We would prefer to remove the baseline value, and are looking for feedback from SVG user agents as to whether it’s necessary.

## Spec Paragraph 2 (tag: `display-property:8bf37e`)

**Source**: 4. Baseline Alignment (from `css-inline-3.html`)
**Section ID**: `alignment`
**Matched keywords**: display, inline box

> .inner { font-size : 75 % ; } The baseline sets of the parent ( .outer ) and the child ( .inner ) will not match up due to the font size difference. The child box is aligned to its parent by matching up their alphabetic baselines . The alphabetic baseline is used here because by default a box’s alignment baseline matches the dominant baseline of its parent, and in horizontal typographic mode (https://www.w3.org/TR/css-writing-modes-4/#typographic-mode) , the dominant baseline itself defaults to the alphabetic baseline . If we add vertical-align: super to the .inner element from the example above, the same rules are used to align the .inner child to its parent; but in addition to the baseline alignment, the child is shifted to the superscript position. 4.1. Dominant Baselines: the dominant-baseline property Name: dominant-baseline Value: (https://www.w3.org/TR/css-values/#value-defs) auto | (https://www.w3.org/TR/css-values-4/#comb-one) text-bottom | alphabetic | ideographic | middle | central | mathematical | hanging | text-top Initial: (https://www.w3.org/TR/css-cascade/#initial-values) auto Applies to: (https://www.w3.org/TR/css-cascade/#applies-to) block containers, inline boxes, table rows, grid containers, flex containers, and SVG text content elements (https://www.w3.org/TR/SVG2/text.html#TermTextContentElement) Inherited: (https://www.w3.org/TR/css-cascade/#inherited-property) yes Percentages: (https://www.w3.org/TR/css-values/#percentages) N/A Computed value: (https://www.w3.org/TR/css-cascade/#computed) specified keyword Canonical order: (https://www.w3.org/TR/cssom/#serializing-css-values) per grammar Animation type: (https://www.w3.org/TR/web-animations/#animation-type) discrete This property specifies the dominant baseline , which is the default baseline type used to align content within the box. For inline boxes (https://www.w3.org/TR/css-display-3/#inline-box) ,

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

