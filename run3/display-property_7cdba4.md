# Spec Paragraph Review: Display Property — group 126/229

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

## Spec Paragraph 1 (tag: `display-property:7cdba4`)

**Source**: 3.5.2. (from `css-position-3.html`)
**Section ID**: `staticpos-rect`
**Matched keywords**: display, inline-level

> The static positions of an inline-level box (https://www.w3.org/TR/css-display-4/#inline-level-box) are defined in [CSS2] Chapter 10. The static-position rectangle is a zero-thickness rectangle spanning between the line-over (https://www.w3.org/TR/css-writing-modes-4/#line-over) / line-under (https://www.w3.org/TR/css-writing-modes-4/#line-under) sides of the line box (https://www.w3.org/TR/css-inline-3/#line-box) that would have contained its “hypothetical box” (see CSS2§10.3.7 (https://www.w3.org/TR/CSS2/visudet.html#abs-non-replaced-width) ); and positioned at its inline-start (https://www.w3.org/TR/css-writing-modes-4/#inline-start) static position . Flex Layout The static-position rectangle of the child of a flex container (https://www.w3.org/TR/css-flexbox-1/#flex-container) corresponds to the content edges (https://www.w3.org/TR/css-box-4/#content-edge) of the flex container in the cross axis (https://www.w3.org/TR/css-flexbox-1/#cross-axis) , and to the outer edges (https://www.w3.org/TR/css-box-4/#outer-edge) of its hypothetical position in the main axis (https://www.w3.org/TR/css-flexbox-1/#main-axis) . See static position of a flex container child (https://www.w3.org/TR/css-flexbox-1/#abspos-items) in [CSS-FLEXBOX-1] . Grid Layout By default, the static-position rectangle of the child of a grid container (https://www.w3.org/TR/css-grid-2/#grid-container) corresponds to the content edges (https://www.w3.org/TR/css-box-4/#content-edge) of the grid container . However, if that grid container also establishes the box’s actual containing block (https://www.w3.org/TR/css-display-4/#containing-block) , then the grid area (https://www.w3.org/TR/css-grid-2/#grid-area) specified by the grid-placement properties (https://www.w3.org/TR/css-grid-2/#grid-placement-property) establishes its static-position rectangle instead. See the static position of a grid container child (https://www.w3.org/TR/css-grid-1/#static-position) in [CSS-GRID-1] . Finding the static position and the static-position rectangle assumes that both float (https://www.w3.org/TR/CSS2/visuren.html#propdef-float) and clear (https://www.w3.org/TR/CSS2/visuren.html#propdef-clear) (as well as position ) have their initial values (https://www.w3.org/TR/css-cascade-5/#initial-value) , and can consequently require assuming a different hypothetical value for display (https://www.w3.org/TR/css-display-4/#propdef-display) as well.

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

