# Spec Paragraph Review: Table Layout — group 15/31

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Table Layout** (id: `table-layout`): Table formatting context and layout algorithm

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `table-layout:c5e446`)

**Source**: 17.5.1 Table layers and transparency (from `css22-tables.html`)
**Matched keywords**: table, border-collapse, border-spacing

> might be formatted as follows: [D] Table with empty cells in the bottom row. Note that if the table has 'border-collapse: separate', the background of the area given by the 'border-spacing' property is always the background of the table element. See the separated borders model . 17.5.2 Table width algorithms: the 'table-layout' property CSS does not define an "optimal" layout for tables since, in many cases, what is optimal is a matter of taste. CSS does define constraints that user agents must respect when laying out a table. User agents may use any algorithm they wish to do so, and are free to prefer rendering speed over precision, except when the "fixed layout algorithm" is selected. Note that this section overrides the rules that apply to calculating widths as described in section 10.3 . In particular, if the margins of a table are set to '0' and the width to 'auto', the table will not automatically size to fill its containing block. However, once the calculated value of 'width' for the table is found (using the algorithms given below or, when appropriate, some other UA dependent algorithm) then the other parts of section 10.3 do apply. Therefore a table can be centered using left and right 'auto' margins, for instance. Future updates of CSS may introduce ways of making tables automatically fit their containing blocks. Name: table-layout Value: auto | fixed | inherit Initial: auto Applies to: 'table' and 'inline-table' elements Inherited: no Percentages: N/A Media: visual Computed value: as specified The 'table-layout' property controls the algorithm used to lay out the table cells, rows, and columns. Values have the following meaning: fixed Use the fixed table layout algorithm auto Use any automatic table layout algorithm The two algorithms are described below. 17.5.2.1 Fixed table layout With this (fast) algorithm, the horizontal layout of the table does not depend on the contents of the cells; it only depends on the table's width, the width of the columns, and borders or cell spacing. The table's width may be specified explicitly with the 'width' property. A value of 'auto' (for both 'display: table' and 'display: inline-table') means use the automatic table layout algorithm. However, if the table is a block-level table ('display: table') in normal flow, a UA may (but does not have to) use the algorithm of 10.3.3 to compute a width and apply fixed table layout even if the specified width is 'auto'. Example(s): If a UA supports fixed table layout when 'width' is 'auto', the following will create a table that is 4em narrower than its containing block: table { table-layout: fixed; margin-left: 2em; margin-right: 2em } In the fixed table layout algorithm, the width of each column is determined as follows: A column element with a value other than 'auto' for the 'width' property sets the width for that column. Otherwise, a cell in the first row with a value other than 'auto' for the 'width' property determines the width for that column. If the cell spans more than one column, the width is divided over the columns. Any remaining columns equally divide the remaining horizontal table space (minus borders or cell spacing).

## Spec Paragraph 2 (tag: `table-layout:dcdf1b`)

**Source**: 17.6.1 The separated borders model (from `css22-tables.html`)
**Matched keywords**: table, table-cell, border-spacing

> [D] A table with 'border-spacing' set to a length value. Note that each cell has its own border, and the table has a separate border as well. 17.6.1.1 Borders and Backgrounds around empty cells: the 'empty-cells' property Name: empty-cells Value: show | hide | inherit Initial: show Applies to: 'table-cell' elements Inherited: yes Percentages: N/A Media: visual Computed value: as specified In the separated borders model, this property controls the rendering of borders and backgrounds around cells that have no visible content. Empty cells and cells with the 'visibility' property set to 'hidden' are considered to have no visible content. Cells are empty unless they contain one or more of the following: floating content (including empty elements), in-flow content (including empty elements) other than white space that has been collapsed away by the 'white-space' property handling. When this property has the value 'show', borders and backgrounds are drawn around/behind empty cells (like normal cells). A value of 'hide' means that no borders or backgrounds are drawn around/behind empty cells (see point 6 in 17.5.1 ). Furthermore, if all the cells in a row have a value of 'hide' and have no visible content, then the row has zero height and there is vertical border-spacing on only one side of the row. Example(s): The following rule causes borders and backgrounds to be drawn around all cells: table { empty-cells: show } 17.6.2 The collapsing border model In the collapsing border model, it is possible to specify borders that surround all or part of a cell, row, row group, column, and column group. Borders for HTML's "rules" attribute can be specified this way. Borders are centered on the grid lines between the cells. User agents must find a consistent rule for rounding off in the case of an odd number of discrete units (screen pixels, printer dots). The diagram below shows how the width of the table, the widths of the borders, the padding, and the cell width interact. Their relation is given by the following equation, which holds for every row of the table: row-width = (0.5 * border-width 0 ) + padding-left 1 + width 1 + padding-right 1 + border-width 1 + padding-left 2 +...+ padding-right n + (0.5 * border-width n ) Here n is the number of cells in the row, padding-left i and padding-right i refer to the left (resp., right) padding of cell i , and border-width i refers to the border between cells i and i + 1. UAs must compute an initial left and right border width for the table by examining the first and last cells in the first row of the table. The left border width of the table is half of the first cell's collapsed left border, and the right border width of the table is half of the last cell's collapsed right border. If subsequent rows have larger collapsed left and right borders, then any excess spills into the margin area of the table. The top border width of the table is computed by examining all cells who collapse their top borders with the top border of the table. The top border width of the table is equal to half of the maximum collapsed top border. The bottom border width is computed by examining all cells whose bottom borders collapse with the bottom of the table. The bottom border width is equal to half of the maximum collapsed

## Spec Paragraph 3 (tag: `table-layout:485791`)

**Source**: 17.5 Visual layout of table contents (from `css22-tables.html`)
**Matched keywords**: table, border-collapse, border-spacing

> The edges of the rows, columns, row groups and column groups in the collapsing borders model coincide with the hypothetical grid lines on which the borders of the cells are centered. (And thus, in this model, the rows together exactly cover the table, leaving no gaps; ditto for the columns.) In the separated borders model, the edges coincide with the border edges of cells. (And thus, in this model, there may be gaps between the rows, columns, row groups or column groups, corresponding to the 'border-spacing' property.) Note. Positioning and floating of table cells can cause them not to be table cells anymore, according to the rules in section 9.7 . When floating is used, the rules on anonymous table objects may cause an anonymous cell object to be created as well. Here is an example illustrating rule 5. The following illegal (X)HTML snippet defines conflicting cells: <table> <tr><td>1 </td><td rowspan="2">2 </td><td>3 </td><td>4 </td></tr> <tr><td colspan="2">5 </td></tr> </table> User agents are free to visually overlap the cells, as in the figure on the left, or to shift the cell to avoid the visual overlap, as in the figure on the right. [D] Two possible renderings of an erroneous HTML table. 17.5.1 Table layers and transparency For the purposes of finding the background of each table cell, the different table elements may be thought of as being on six superimposed layers. The background set on an element in one of the layers will only be visible if the layers above it have a transparent background. [D] Schema of table layers. The lowest layer is a single plane, representing the table box itself. Like all boxes, it may be transparent. The next layer contains the column groups. Each column group extends from the top of the cells in the top row to the bottom of the cells on the bottom row and from the left edge of its leftmost column to the right edge of its rightmost column. The background covers exactly the full area of all cells that originate in the column group, even if they span outside the column group, but this difference in area does not affect background image positioning. On top of the column groups are the areas representing the column boxes. Each column is as tall as the column groups and as wide as a normal (single-column-spanning) cell in the column. The background covers exactly the full area of all cells that originate in the column, even if they span outside the column, but this difference in area does not affect background image positioning. Next is the layer containing the row groups. Each row group extends from the top left corner of its topmost cell in the first column to the bottom right corner of its bottommost cell in the last column. The next to last layer contains the rows. Each row is as wide as the row groups and as tall as a normal (single-row-spanning) cell in the row. As with columns, the background covers exactly the full area of all cells that originate in the row, even if they span outside the row, but this difference in area does not affect background image positioning. The topmost layer contains the cells themselves. As the figure shows, although all rows contain the same number of cells, not every cell may have specified content. In the separated borders model ( 'border-collapse' is 'separate'), if the value of their 'empty-cells' property is 'hide' these "empty" cells are transparent through the cell, row, row group, column and column group backgrounds, letting the table background show through.

**Full spec**: https://www.w3.org/TR/CSS22/tables.html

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

