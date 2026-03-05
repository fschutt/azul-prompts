# Spec Paragraph Review: Table Layout — paragraph 36/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Table Layout** (id: `table-layout`): Table formatting context and layout algorithm

## Source Files to Read

- `layout/src/solver3/fc.rs` (7279 lines)

## Spec Paragraph to Verify

**Source**: 17.5.1 Table layers and transparency (from `css22-tables.html`)
**Matched keywords**: table, table-cell, border-collapse, border-spacing

> The topmost layer contains the cells themselves. As the figure shows, although all rows contain the same number of cells, not every cell may have specified content. In the separated borders model ( 'border-collapse' is 'separate'), if the value of their 'empty-cells' property is 'hide' these "empty" cells are transparent through the cell, row, row group, column and column group backgrounds, letting the table background show through. A "missing cell" is a cell in the row/column grid that is not occupied by an element or pseudo-element. Missing cells are rendered as if an anonymous table-cell box occupied their position in the grid. In the following example, the first row contains four non-empty cells, but the second row contains only one non-empty cell, and thus the table background shines through, except where a cell from the first row spans into this row. The following HTML code and style rules <!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN"> <HTML> <HEAD> <TITLE>Table example</TITLE> <STYLE type="text/css"> TABLE { background: #ff0; border: solid black; empty-cells: hide } TR.top { background: red } TD { border: solid black } </STYLE> </HEAD> <BODY> <TABLE> <TR CLASS="top"> <TD> 1 <TD rowspan="2"> 2 <TD> 3 <TD> 4 <TR> <TD> 5 <TD> </TABLE> </BODY> </HTML> might be formatted as follows: [D] Table with empty cells in the bottom row. Note that if the table has 'border-collapse: separate', the background of the area given by the 'border-spacing' property is always the background of the table element. See the separated borders model . 17.5.2 Table width algorithms: the 'table-layout' property CSS does not define an "optimal" layout for tables since, in many cases, what is optimal is a matter of taste. CSS does define constraints that user agents must respect when laying out a table. User agents may use any algorithm they wish to do so, and are free to prefer rendering speed over precision, except when the "fixed layout algorithm" is selected. Note that this section overrides the rules that apply to calculating widths as described in section 10.3 . In particular, if the margins of a table are set to '0' and the width to 'auto', the table will not automatically size to fill its containing block. However, once the calculated value of 'width' for the table is found (using the algorithms given below or, when appropriate, some other UA dependent algorithm) then the other parts of section 10.3 do apply. Therefore a table can be centered using left and right 'auto' margins, for instance. Future updates of CSS may introduce ways of making tables automatically fit their containing blocks. Name: table-layout Value: auto | fixed | inherit Initial: auto Applies to: 'table' and 'inline-table' elements Inherited: no Percentages: N/A Media: visual Computed value: as specified The 'table-layout' property controls the algorithm used to lay out the table cells, rows, and columns. Values have the following meaning: fixed Use the fixed table layout algorithm auto Use any automatic table layout algorithm The two algorithms are described below. 17.5.2.1 Fixed table layout

**Full spec**: https://www.w3.org/TR/CSS22/tables.html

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

