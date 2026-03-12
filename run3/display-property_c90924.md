# Spec Paragraph Review: Display Property — group 32/229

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

## Spec Paragraph 1 (tag: `display-property:c90924`)

**Source**: 4.2.1. Alignment Baseline Source: the baseline-source longhand (from `css-inline-3.html`)
**Section ID**: `baseline-source`
**Matched keywords**: display, inline-level, inline box

> Specifies first-baseline alignment (https://www.w3.org/TR/css-align-3/#first-baseline-alignment) . last Specifies last-baseline alignment (https://www.w3.org/TR/css-align-3/#last-baseline-alignment) . See CSS Box Alignment 3 § 9.1 Determining the Baselines of a Box (https://www.w3.org/TR/css-align-3/#baseline-export) for how to find the baselines of boxes other than inline boxes (https://www.w3.org/TR/css-display-3/#inline-box) . 4.2.2. Alignment Baseline Type: the alignment-baseline longhand Name: alignment-baseline Value: (https://www.w3.org/TR/css-values/#value-defs) baseline | (https://www.w3.org/TR/css-values-4/#comb-one) text-bottom | alphabetic | ideographic | middle | central | mathematical | text-top Initial: (https://www.w3.org/TR/css-cascade/#initial-values) baseline Applies to: (https://www.w3.org/TR/css-cascade/#applies-to) inline-level boxes, flex items, grid items, table cells, and SVG text content elements (https://www.w3.org/TR/SVG2/text.html#TermTextContentElement) Inherited: (https://www.w3.org/TR/css-cascade/#inherited-property) no Percentages: (https://www.w3.org/TR/css-values/#percentages) N/A Computed value: (https://www.w3.org/TR/css-cascade/#computed) specified keyword Canonical order: (https://www.w3.org/TR/cssom/#serializing-css-values) per grammar Animation type: (https://www.w3.org/TR/web-animations/#animation-type) discrete This property specifies the box’s alignment baseline : the baseline used to align the box prior to applying its post-alignment shift (if applicable). Values are defined as follows: baseline Use the dominant baseline choice of the parent. text-bottom Use the text-under baseline . alphabetic Use the alphabetic baseline . ideographic Use the ideographic-under baseline . middle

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

