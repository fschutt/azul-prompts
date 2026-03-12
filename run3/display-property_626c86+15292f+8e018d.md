# Spec Paragraph Review: Display Property — group 104/229

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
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

## Spec Paragraph 1 (tag: `display-property:626c86`)

**Source**: 5.3. Calculating the Logical Height Contributions (“Layout Bounds”) of Inline Boxes (from `css-inline-3.html`)
**Section ID**: `inline-height`
**Matched keywords**: display, inline box

> To find the layout bounds of an inline box (https://www.w3.org/TR/css-display-3/#inline-box) , the UA must first align all the glyphs directly contained in the inline box to each other by their dominant baselines . (See § 3.3 Baselines of Glyphs and Boxes .) If the inline box contains no glyphs at all, or if it contains only glyphs from fallback fonts, it is considered to contain a “strut” (an invisible glyph of zero width) with the metrics of the box’s first available font (https://www.w3.org/TR/css-fonts-4/#first-available-font) .

## Spec Paragraph 2 (tag: `display-property:15292f`)

**Source**: 7.5.1. Properties Applying to Initial Letters (from `css-inline-3.html`)
**Section ID**: `initial-letter-properties`
**Matched keywords**: display, inline box

> All properties that apply to an inline box (https://www.w3.org/TR/css-display-3/#inline-box) also apply to an inline initial letter except for vertical-align and its sub-properties (https://www.w3.org/TR/css-cascade-5/#longhand) , font-size (https://www.w3.org/TR/CSS21/fonts.html#propdef-font-size) , line-height , line-fit-edge , and inline-sizing . Additionally, all of the sizing properties (https://www.w3.org/TR/css-sizing-3/#sizing-property) and box-sizing (https://www.w3.org/TR/css-sizing-3/#propdef-box-sizing) also apply to initial letters (see [css-sizing-3] ).

## Spec Paragraph 3 (tag: `display-property:8e018d`)

**Source**: 4.2.3. Post-Alignment Shift: the baseline-shift longhand (from `css-inline-3.html`)
**Section ID**: `baseline-shift-property`
**Matched keywords**: display, inline box

> The aligned subtree of an inline box (https://www.w3.org/TR/css-display-3/#inline-box) contains the layout bounds of that box and the aligned subtrees of all child inline boxes whose computed alignment-baseline value is not itself a line-relative shift value . The line-over (https://www.w3.org/TR/css-writing-modes-4/#line-over) edge of the aligned subtree is the highest over (https://www.w3.org/TR/css-writing-modes-4/#over) edge of the layout bounds in the subtree, and the line-under (https://www.w3.org/TR/css-writing-modes-4/#line-under) edge is analogously the lowest.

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

