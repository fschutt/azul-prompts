# Spec Paragraph Review: Box Sizing — group 6/6

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Box Sizing** (id: `box-sizing`): box-sizing: border-box vs content-box width/height interpretation

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)
- `layout/src/solver3/getters.rs` (4632 lines)
- `css/src/props/layout/dimensions.rs` (763 lines)

## Relevant Types

- `css/src/props/layout/dimensions.rs:36` — enum CalcAstItem
- `css/src/props/layout/dimensions.rs:222` — enum LayoutWidth
- `css/src/props/layout/dimensions.rs:294` — enum LayoutHeight
- `css/src/props/layout/dimensions.rs:379` — enum LayoutBoxSizing

## Spec Paragraph 1 (tag: `box-sizing:ee702c`)

**Source**: 17.6.1 The separated borders model (from `css22-tables.html`)
**Matched keywords**: box-sizing

> Note: In CSS3 this peculiar requirement will be defined in terms of UA style sheet rules and the 'box-sizing' property. In this model, each cell has an individual border. The 'border-spacing' property specifies the distance between the borders of adjoining cells. In this space, the row, column, row group, and column group backgrounds are invisible, allowing the table background to show through. Rows, columns, row groups, and column groups cannot have borders (i.e., user agents must ignore the border properties for those elements). Example(s): The table in the figure below could be the result of a style sheet like this: table { border: outset 10pt; border-collapse: separate; border-spacing: 15pt } td { border: inset 5pt } td.special { border: inset 10pt } /* The top-left cell */ [D] A table with 'border-spacing' set to a length value. Note that each cell has its own border, and the table has a separate border as well. 17.6.1.1 Borders and Backgrounds around empty cells: the 'empty-cells' property Name: empty-cells Value: show | hide | inherit Initial: show Applies to: 'table-cell' elements Inherited: yes Percentages: N/A Media: visual Computed value: as specified In the separated borders model, this property controls the rendering of borders and backgrounds around cells that have no visible content. Empty cells and cells with the 'visibility' property set to 'hidden' are considered to have no visible content. Cells are empty unless they contain one or more of the following: floating content (including empty elements), in-flow content (including empty elements) other than white space that has been collapsed away by the 'white-space' property handling. When this property has the value 'show', borders and backgrounds are drawn around/behind empty cells (like normal cells). A value of 'hide' means that no borders or backgrounds are drawn around/behind empty cells (see point 6 in 17.5.1 ). Furthermore, if all the cells in a row have a value of 'hide' and have no visible content, then the row has zero height and there is vertical border-spacing on only one side of the row. Example(s): The following rule causes borders and backgrounds to be drawn around all cells: table { empty-cells: show } 17.6.2 The collapsing border model In the collapsing border model, it is possible to specify borders that surround all or part of a cell, row, row group, column, and column group. Borders for HTML's "rules" attribute can be specified this way. Borders are centered on the grid lines between the cells. User agents must find a consistent rule for rounding off in the case of an odd number of discrete units (screen pixels, printer dots). The diagram below shows how the width of the table, the widths of the borders, the padding, and the cell width interact. Their relation is given by the following equation, which holds for every row of the table: row-width = (0.5 * border-width 0 ) + padding-left 1 + width 1 + padding-right 1 + border-width 1 + padding-left 2 +...+ padding-right n + (0.5 * border-width n ) Here n is the number of cells in the row,

**Full spec**: https://www.w3.org/TR/css-sizing-3/#box-sizing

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

