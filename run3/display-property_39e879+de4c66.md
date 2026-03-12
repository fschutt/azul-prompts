# Spec Paragraph Review: Display Property — group 135/229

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

## Spec Paragraph 1 (tag: `display-property:39e879`)

**Source**: E.2 Painting order (from `css22-zindex.html`)
**Matched keywords**: block-level, inline-level

> If the element is a block, list-item, or other block equivalent: background color of element unless it is the root element. background image of element unless it is the root element. border of element. Otherwise, if the element is a block level table: table backgrounds (color then image) unless it is the root element. column group backgrounds (color then image). column backgrounds (color then image). row group backgrounds (color then image). row backgrounds (color then image). cell backgrounds (color then image). all table borders (in tree order for separated borders). Stacking contexts formed by positioned descendants with negative z-indices (excluding 0) in z-index order (most negative first) then tree order. For all its in-flow, non-positioned, block-level descendants in tree order: If the element is a block, list-item, or other block equivalent: background color of element. background image of element. border of element. Otherwise, the element is a table: table backgrounds (color then image). column group backgrounds (color then image). column backgrounds (color then image). row group backgrounds (color then image). row backgrounds (color then image). cell backgrounds (color then image). all table borders (in tree order for separated borders). All non-positioned floating descendants, in tree order. For each one of these, treat the element as if it created a new stacking context, but any positioned descendants and descendants which actually create a new stacking context should be considered part of the parent stacking context, not this new one. If the element is an inline element that generates a stacking context, then: For each line box that the element is in: Jump to 7.2.1 for the box(es) of the element in that line box (in tree order). Otherwise: first for the element, then for all its in-flow, non-positioned, block-level descendants in tree order: If the element is a block-level replaced element, then: the replaced content, atomically. Otherwise, for each line box of that element: For each box that is a child of that element, in that line box, in tree order: background color of element. background image of element. border of element. For inline elements: For all the element's in-flow, non-positioned, inline-level children that are in this line box, and all runs of text inside the element that is on this line box, in tree order: If this is a run of text, then: any underlining affecting the text of the element, in tree order of the elements applying the underlining (such that the deepest element's underlining, if any, is painted topmost and the root element's underlining, if any, is drawn bottommost). any overlining affecting the text of the element, in tree order of the elements applying the overlining (such that the deepest element's overlining, if any, is painted topmost and the root element's overlining, if any, is drawn bottommost). the text. any line-through affecting the text of the element, in tree order of the elements applying the line-through (such that the deepest element's line-through, if any, is painted topmost and the root element's line-through, if any, is drawn bottommost). Otherwise, jump to 7.2.1 for that element. For inline-block and inline-table elements: For each one of these, treat the element as if it created a new stacking context, but any positioned descendants and descendants which actually create a new stacking context should be considered part of the parent stacking context, not this new one. For inline-level replaced elements: the replaced content, atomically. Some of the boxes may have been generated by line splitting or the Unicode bidirectional algorithm. Optionally, the outline of the element (see 10 below ). Optionally, if the element is block-level, the outline of the element (see 10 below ).

## Spec Paragraph 2 (tag: `display-property:de4c66`)

**Source**: E.2 Painting order (from `css22-zindex.html`)
**Matched keywords**: block-level, inline-level

> The canvas is transparent if contained within another, and given a UA-defined color if it is not. It is infinite in extent and contains the root element. Initially, the viewport is anchored with its top left corner at the canvas origin. The painting order for the descendants of an element generating a stacking context (see the 'z-index' property) is: If the element is a root element: background color of element over the entire canvas. background image of element, over the entire canvas, anchored at the origin that would be used if it was painted for the root element. If the element is a block, list-item, or other block equivalent: background color of element unless it is the root element. background image of element unless it is the root element. border of element. Otherwise, if the element is a block level table: table backgrounds (color then image) unless it is the root element. column group backgrounds (color then image). column backgrounds (color then image). row group backgrounds (color then image). row backgrounds (color then image). cell backgrounds (color then image). all table borders (in tree order for separated borders). Stacking contexts formed by positioned descendants with negative z-indices (excluding 0) in z-index order (most negative first) then tree order. For all its in-flow, non-positioned, block-level descendants in tree order: If the element is a block, list-item, or other block equivalent: background color of element. background image of element. border of element. Otherwise, the element is a table: table backgrounds (color then image). column group backgrounds (color then image). column backgrounds (color then image). row group backgrounds (color then image). row backgrounds (color then image). cell backgrounds (color then image). all table borders (in tree order for separated borders). All non-positioned floating descendants, in tree order. For each one of these, treat the element as if it created a new stacking context, but any positioned descendants and descendants which actually create a new stacking context should be considered part of the parent stacking context, not this new one. If the element is an inline element that generates a stacking context, then: For each line box that the element is in: Jump to 7.2.1 for the box(es) of the element in that line box (in tree order). Otherwise: first for the element, then for all its in-flow, non-positioned, block-level descendants in tree order: If the element is a block-level replaced element, then: the replaced content, atomically. Otherwise, for each line box of that element: For each box that is a child of that element, in that line box, in tree order: background color of element. background image of element. border of element. For inline elements: For all the element's in-flow, non-positioned, inline-level children that are in this line box, and all runs of text inside the element that is on this line box, in tree order: If this is a run of text, then: any underlining affecting the text of the element, in tree order of the elements applying the underlining (such that the deepest element's underlining, if any, is painted topmost and the root element's underlining, if any, is drawn bottommost). any overlining affecting the text of the element, in tree order of the elements applying the overlining (such that the deepest element's overlining, if any, is painted topmost and the root element's overlining, if any, is drawn bottommost). the text. any line-through affecting the text of the element, in tree order of the elements applying the line-through (such that the deepest element's line-through, if any, is painted topmost and the root element's line-through, if any, is drawn bottommost). Otherwise, jump to 7.2.1 for that element. For inline-block and inline-table elements:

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

