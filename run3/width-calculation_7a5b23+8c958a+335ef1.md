# Spec Paragraph Review: Width Calculation — group 7/47

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Width Calculation** (id: `width-calculation`): Computing widths for different box types

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)
- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `width-calculation:7a5b23`)

**Source**: 17.5.1 Table layers and transparency (from `css22-tables.html`)
**Matched keywords**: width, margin-left, margin-right, auto

> <!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN"> <HTML> <HEAD> <TITLE>Table example</TITLE> <STYLE type="text/css"> TABLE { background: #ff0; border: solid black; empty-cells: hide } TR.top { background: red } TD { border: solid black } </STYLE> </HEAD> <BODY> <TABLE> <TR CLASS="top"> <TD> 1 <TD rowspan="2"> 2 <TD> 3 <TD> 4 <TR> <TD> 5 <TD> </TABLE> </BODY> </HTML> might be formatted as follows: [D] Table with empty cells in the bottom row. Note that if the table has 'border-collapse: separate', the background of the area given by the 'border-spacing' property is always the background of the table element. See the separated borders model . 17.5.2 Table width algorithms: the 'table-layout' property CSS does not define an "optimal" layout for tables since, in many cases, what is optimal is a matter of taste. CSS does define constraints that user agents must respect when laying out a table. User agents may use any algorithm they wish to do so, and are free to prefer rendering speed over precision, except when the "fixed layout algorithm" is selected. Note that this section overrides the rules that apply to calculating widths as described in section 10.3 . In particular, if the margins of a table are set to '0' and the width to 'auto', the table will not automatically size to fill its containing block. However, once the calculated value of 'width' for the table is found (using the algorithms given below or, when appropriate, some other UA dependent algorithm) then the other parts of section 10.3 do apply. Therefore a table can be centered using left and right 'auto' margins, for instance. Future updates of CSS may introduce ways of making tables automatically fit their containing blocks. Name: table-layout Value: auto | fixed | inherit Initial: auto Applies to: 'table' and 'inline-table' elements Inherited: no Percentages: N/A Media: visual Computed value: as specified The 'table-layout' property controls the algorithm used to lay out the table cells, rows, and columns. Values have the following meaning: fixed Use the fixed table layout algorithm auto Use any automatic table layout algorithm The two algorithms are described below. 17.5.2.1 Fixed table layout With this (fast) algorithm, the horizontal layout of the table does not depend on the contents of the cells; it only depends on the table's width, the width of the columns, and borders or cell spacing. The table's width may be specified explicitly with the 'width' property. A value of 'auto' (for both 'display: table' and 'display: inline-table') means use the automatic table layout algorithm. However, if the table is a block-level table ('display: table') in normal flow, a UA may (but does not have to) use the algorithm of 10.3.3 to compute a width and apply fixed table layout even if the specified width is 'auto'. Example(s): If a UA supports fixed table layout when 'width' is 'auto', the following will create a table that is 4em narrower than its containing block: table { table-layout: fixed; margin-left: 2em; margin-right: 2em } In the fixed table layout algorithm, the width of each column is determined as follows:

## Spec Paragraph 2 (tag: `width-calculation:8c958a`)

**Source**: 17.5.1 Table layers and transparency (from `css22-tables.html`)
**Matched keywords**: width, margin-left, margin-right, auto

> Note that if the table has 'border-collapse: separate', the background of the area given by the 'border-spacing' property is always the background of the table element. See the separated borders model . 17.5.2 Table width algorithms: the 'table-layout' property CSS does not define an "optimal" layout for tables since, in many cases, what is optimal is a matter of taste. CSS does define constraints that user agents must respect when laying out a table. User agents may use any algorithm they wish to do so, and are free to prefer rendering speed over precision, except when the "fixed layout algorithm" is selected. Note that this section overrides the rules that apply to calculating widths as described in section 10.3 . In particular, if the margins of a table are set to '0' and the width to 'auto', the table will not automatically size to fill its containing block. However, once the calculated value of 'width' for the table is found (using the algorithms given below or, when appropriate, some other UA dependent algorithm) then the other parts of section 10.3 do apply. Therefore a table can be centered using left and right 'auto' margins, for instance. Future updates of CSS may introduce ways of making tables automatically fit their containing blocks. Name: table-layout Value: auto | fixed | inherit Initial: auto Applies to: 'table' and 'inline-table' elements Inherited: no Percentages: N/A Media: visual Computed value: as specified The 'table-layout' property controls the algorithm used to lay out the table cells, rows, and columns. Values have the following meaning: fixed Use the fixed table layout algorithm auto Use any automatic table layout algorithm The two algorithms are described below. 17.5.2.1 Fixed table layout With this (fast) algorithm, the horizontal layout of the table does not depend on the contents of the cells; it only depends on the table's width, the width of the columns, and borders or cell spacing. The table's width may be specified explicitly with the 'width' property. A value of 'auto' (for both 'display: table' and 'display: inline-table') means use the automatic table layout algorithm. However, if the table is a block-level table ('display: table') in normal flow, a UA may (but does not have to) use the algorithm of 10.3.3 to compute a width and apply fixed table layout even if the specified width is 'auto'. Example(s): If a UA supports fixed table layout when 'width' is 'auto', the following will create a table that is 4em narrower than its containing block: table { table-layout: fixed; margin-left: 2em; margin-right: 2em } In the fixed table layout algorithm, the width of each column is determined as follows: A column element with a value other than 'auto' for the 'width' property sets the width for that column. Otherwise, a cell in the first row with a value other than 'auto' for the 'width' property determines the width for that column. If the cell spans more than one column, the width is divided over the columns. Any remaining columns equally divide the remaining horizontal table space (minus borders or cell spacing). The width of the table is then the greater of the value of the 'width' property for the table element and the sum of the column widths (plus cell spacing or borders). If the table is wider than the columns, the extra space should be distributed over the columns. If a subsequent row has more columns than the greater of the number

## Spec Paragraph 3 (tag: `width-calculation:335ef1`)

**Source**: 17.5.2 Table width algorithms: (from `css22-tables.html`)
**Matched keywords**: width, margin-left, margin-right, auto

> Future updates of CSS may introduce ways of making tables automatically fit their containing blocks. Name: table-layout Value: auto | fixed | inherit Initial: auto Applies to: 'table' and 'inline-table' elements Inherited: no Percentages: N/A Media: visual Computed value: as specified The 'table-layout' property controls the algorithm used to lay out the table cells, rows, and columns. Values have the following meaning: fixed Use the fixed table layout algorithm auto Use any automatic table layout algorithm The two algorithms are described below. 17.5.2.1 Fixed table layout With this (fast) algorithm, the horizontal layout of the table does not depend on the contents of the cells; it only depends on the table's width, the width of the columns, and borders or cell spacing. The table's width may be specified explicitly with the 'width' property. A value of 'auto' (for both 'display: table' and 'display: inline-table') means use the automatic table layout algorithm. However, if the table is a block-level table ('display: table') in normal flow, a UA may (but does not have to) use the algorithm of 10.3.3 to compute a width and apply fixed table layout even if the specified width is 'auto'. Example(s): If a UA supports fixed table layout when 'width' is 'auto', the following will create a table that is 4em narrower than its containing block: table { table-layout: fixed; margin-left: 2em; margin-right: 2em } In the fixed table layout algorithm, the width of each column is determined as follows: A column element with a value other than 'auto' for the 'width' property sets the width for that column. Otherwise, a cell in the first row with a value other than 'auto' for the 'width' property determines the width for that column. If the cell spans more than one column, the width is divided over the columns. Any remaining columns equally divide the remaining horizontal table space (minus borders or cell spacing). The width of the table is then the greater of the value of the 'width' property for the table element and the sum of the column widths (plus cell spacing or borders). If the table is wider than the columns, the extra space should be distributed over the columns. If a subsequent row has more columns than the greater of the number determined by the table-column elements and the number determined by the first row, then additional columns may not be rendered. CSS 2.2 does not define the width of the columns and the table if they are rendered. When using 'table-layout: fixed', authors should not omit columns from the first row. In this manner, the user agent can begin to lay out the table once the entire first row has been received. Cells in subsequent rows do not affect column widths. Any cell that has content that overflows uses the 'overflow' property to determine whether to clip the overflow content. 17.5.2.2 Automatic table layout In this algorithm (which generally requires no more than two passes), the table's width is given by the width of its columns (and intervening borders ). This algorithm reflects the behavior of several popular HTML user agents at the writing of this specification. UAs are not required to implement this algorithm to determine the table layout in the case that 'table-layout' is 'auto'; they can use any other algorithm even if it results in different behavior. Input to the automatic table layout must only include the width of the containing block and the content of, and any CSS properties set

**Full spec**: https://www.w3.org/TR/CSS22/visudet.html#Computing_widths_and_margins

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

