# Spec Paragraph Review: Display Property — group 134/229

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

## Spec Paragraph 1 (tag: `display-property:728144`)

**Source**: 17.5.3 Table height algorithms (from `css22-tables.html`)
**Matched keywords**: display, inline-level

> CSS 2.2 does not specify how cells that span more than one row affect row height calculations except that the sum of the row heights involved must be great enough to encompass the cell spanning the rows. The 'vertical-align' property of each table cell determines its alignment within the row. Each cell's content has a baseline, a top, a middle, and a bottom, as does the row itself. In the context of tables, values for 'vertical-align' have the following meanings: baseline The baseline of the cell is put at the same height as the baseline of the first of the rows it spans (see below for the definition of baselines of cells and rows). top The top of the cell box is aligned with the top of the first row it spans. bottom The bottom of the cell box is aligned with the bottom of the last row it spans. middle The center of the cell is aligned with the center of the rows it spans. sub, super, text-top, text-bottom, <length>, <percentage> These values do not apply to cells; the cell is aligned at the baseline instead. The baseline of a cell is the baseline of the first in-flow line box in the cell, or the first in-flow table-row in the cell, whichever comes first. If there is no such line box or table-row, the baseline is the bottom of content edge of the cell box. For the purposes of finding a baseline, in-flow boxes with a scrolling mechanisms (see the 'overflow' property) must be considered as if scrolled to their origin position. Note that the baseline of a cell may end up below its bottom border, see the example below. The maximum distance between the top of the cell box and the baseline over all cells that have 'vertical-align: baseline' is used to set the baseline of the row. Here is an example: [D] Diagram showing the effect of various values of 'vertical-align' on table cells. Cell boxes 1 and 2 are aligned at their baselines. Cell box 2 has the largest height above the baseline, so that determines the baseline of the row. If a row has no cell box aligned to its baseline, the baseline of that row is the bottom content edge of the lowest cell in the row. To avoid ambiguous situations, the alignment of cells proceeds in the following order: First the cells that are aligned on their baseline are positioned. This will establish the baseline of the row. Next the cells with 'vertical-align: top' are positioned. The row now has a top, possibly a baseline, and a provisional height, which is the distance from the top to the lowest bottom of the cells positioned so far. (See conditions on the cell padding below.) If any of the remaining cells, those aligned at the bottom or the middle, have a height that is larger than the current height of the row, the height of the row will be increased to the maximum of those cells, by lowering the bottom. Finally the remaining cells are positioned. Cell boxes that are smaller than the height of the row receive extra top or bottom padding. The cell in this example has a baseline below its bottom border: div { height: 0; overflow: hidden; } <table <tr <td <div Test </div </td </tr </table 17.5.4 Horizontal alignment in a column The horizontal alignment of inline-level content within a cell box can be specified by the value of the 'text-align' property on the cell. 17.5.5 Dynamic row and column effects The 'visibility' property takes the value 'collapse' for row, row group, column, and column group elements. This value causes the entire row or column to be removed from the display, and the space normally taken up by the row or column to be made available for other content. Contents of spanned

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

