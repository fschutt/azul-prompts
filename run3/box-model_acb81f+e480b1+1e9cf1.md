# Spec Paragraph Review: Box Model — group 8/113

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Box Model** (id: `box-model`): Content, padding, border, margin calculation

## Source Files to Read

- `layout/src/solver3/geometry.rs` (491 lines)
- `layout/src/solver3/getters.rs` (4632 lines)
- `css/src/props/layout/spacing.rs` (705 lines)

## Relevant Types

- `css/src/props/layout/spacing.rs:25` — struct LayoutPaddingTop
- `css/src/props/layout/spacing.rs:46` — struct LayoutPaddingRight
- `css/src/props/layout/spacing.rs:67` — struct LayoutPaddingBottom
- `css/src/props/layout/spacing.rs:88` — struct LayoutPaddingLeft
- `css/src/props/layout/spacing.rs:109` — struct LayoutPaddingInlineStart
- `css/src/props/layout/spacing.rs:130` — struct LayoutPaddingInlineEnd
- `css/src/props/layout/spacing.rs:151` — struct LayoutMarginTop
- `css/src/props/layout/spacing.rs:172` — struct LayoutMarginRight
- `css/src/props/layout/spacing.rs:193` — struct LayoutMarginBottom
- `css/src/props/layout/spacing.rs:214` — struct LayoutMarginLeft
- `css/src/props/layout/spacing.rs:235` — struct LayoutColumnGap
- `css/src/props/layout/spacing.rs:256` — struct LayoutRowGap
- `css/src/props/layout/spacing.rs:339` — struct LayoutPadding
- `css/src/props/layout/spacing.rs:468` — struct LayoutMargin

## Spec Paragraph 1 (tag: `box-model:acb81f`)

**Source**: 17.6 Borders (from `css22-tables.html`)
**Matched keywords**: padding edge, border edge, padding, border

> This property selects a table's border model. The value 'separate' selects the separated borders border model. The value 'collapse' selects the collapsing borders model. The models are described below. 17.6.1 The separated borders model Name: border-spacing Value: <length> <length> ? | inherit Initial: 0 Applies to: 'table' and 'inline-table' elements* Inherited: yes Percentages: N/A Media: visual Computed value: two absolute lengths *) Note: user agents may also apply the 'border-spacing' property to 'frameset' elements. Which elements are 'frameset' elements is not defined by this specification and is up to the document language. For example, HTML4 defines a <FRAMESET element, and XHTML 1.0 defines a <frameset element. The 'border-spacing' property on a 'frameset' element can be thus used as a valid substitute for the non-standard 'framespacing' attribute. The lengths specify the distance that separates adjoining cell borders. If one length is specified, it gives both the horizontal and vertical spacing. If two are specified, the first gives the horizontal spacing and the second the vertical spacing. Lengths may not be negative. The distance between the table border and the borders of the cells on the edge of the table is the table's padding for that side, plus the relevant border spacing distance. For example, on the right hand side, the distance is padding-right + horizontal border-spacing . The width of the table is the distance from the left inner padding edge to the right inner padding edge (including the border spacing but excluding padding and border). However, in HTML and XHTML1, the width of the <table> element is the distance from the left border edge to the right border edge. Note: In CSS3 this peculiar requirement will be defined in terms of UA style sheet rules and the 'box-sizing' property. In this model, each cell has an individual border. The 'border-spacing' property specifies the distance between the borders of adjoining cells. In this space, the row, column, row group, and column group backgrounds are invisible, allowing the table background to show through. Rows, columns, row groups, and column groups cannot have borders (i.e., user agents must ignore the border properties for those elements). Example(s): The table in the figure below could be the result of a style sheet like this: table { border: outset 10pt; border-collapse: separate; border-spacing: 15pt } td { border: inset 5pt } td.special { border: inset 10pt } /* The top-left cell */ [D] A table with 'border-spacing' set to a length value. Note that each cell has its own border, and the table has a separate border as well. 17.6.1.1 Borders and Backgrounds around empty cells: the 'empty-cells' property Name: empty-cells Value: show | hide | inherit Initial: show Applies to: 'table-cell' elements Inherited: yes Percentages: N/A Media: visual Computed value: as specified In the separated borders model, this property controls the

## Spec Paragraph 2 (tag: `box-model:e480b1`)

**Source**: 17.6.1 The separated borders model (from `css22-tables.html`)
**Matched keywords**: padding edge, border edge, padding, border

> The lengths specify the distance that separates adjoining cell borders. If one length is specified, it gives both the horizontal and vertical spacing. If two are specified, the first gives the horizontal spacing and the second the vertical spacing. Lengths may not be negative. The distance between the table border and the borders of the cells on the edge of the table is the table's padding for that side, plus the relevant border spacing distance. For example, on the right hand side, the distance is padding-right + horizontal border-spacing . The width of the table is the distance from the left inner padding edge to the right inner padding edge (including the border spacing but excluding padding and border). However, in HTML and XHTML1, the width of the <table> element is the distance from the left border edge to the right border edge. Note: In CSS3 this peculiar requirement will be defined in terms of UA style sheet rules and the 'box-sizing' property. In this model, each cell has an individual border. The 'border-spacing' property specifies the distance between the borders of adjoining cells. In this space, the row, column, row group, and column group backgrounds are invisible, allowing the table background to show through. Rows, columns, row groups, and column groups cannot have borders (i.e., user agents must ignore the border properties for those elements). Example(s): The table in the figure below could be the result of a style sheet like this: table { border: outset 10pt; border-collapse: separate; border-spacing: 15pt } td { border: inset 5pt } td.special { border: inset 10pt } /* The top-left cell */ [D] A table with 'border-spacing' set to a length value. Note that each cell has its own border, and the table has a separate border as well. 17.6.1.1 Borders and Backgrounds around empty cells: the 'empty-cells' property Name: empty-cells Value: show | hide | inherit Initial: show Applies to: 'table-cell' elements Inherited: yes Percentages: N/A Media: visual Computed value: as specified In the separated borders model, this property controls the rendering of borders and backgrounds around cells that have no visible content. Empty cells and cells with the 'visibility' property set to 'hidden' are considered to have no visible content. Cells are empty unless they contain one or more of the following: floating content (including empty elements), in-flow content (including empty elements) other than white space that has been collapsed away by the 'white-space' property handling. When this property has the value 'show', borders and backgrounds are drawn around/behind empty cells (like normal cells). A value of 'hide' means that no borders or backgrounds are drawn around/behind empty cells (see point 6 in 17.5.1 ). Furthermore, if all the cells in a row have a value of 'hide' and have no visible content, then the row has zero height and there is vertical border-spacing on only one side of the row. Example(s): The following rule causes borders and backgrounds to be drawn around all cells: table { empty-cells: show } 17.6.2 The collapsing border model In the collapsing border model, it is possible to specify borders that surround all or part of a cell, row, row group, column, and

## Spec Paragraph 3 (tag: `box-model:1e9cf1`)

**Source**: 17.5.3 Table height algorithms (from `css22-tables.html`)
**Matched keywords**: padding edge, border edge, padding, border

> div { height: 0; overflow: hidden; } <table <tr <td <div Test </div </td </tr </table 17.5.4 Horizontal alignment in a column The horizontal alignment of inline-level content within a cell box can be specified by the value of the 'text-align' property on the cell. 17.5.5 Dynamic row and column effects The 'visibility' property takes the value 'collapse' for row, row group, column, and column group elements. This value causes the entire row or column to be removed from the display, and the space normally taken up by the row or column to be made available for other content. Contents of spanned rows and columns that intersect the collapsed column or row are clipped. The suppression of the row or column, however, does not otherwise affect the layout of the table. This allows dynamic effects to remove table rows or columns without forcing a re-layout of the table in order to account for the potential change in column constraints. 17.6 Borders There are two distinct models for setting borders on table cells in CSS. One is most suitable for so-called separated borders around individual cells, the other is suitable for borders that are continuous from one end of the table to the other. Many border styles can be achieved with either model, so it is often a matter of taste which one is used. Name: border-collapse Value: collapse | separate | inherit Initial: separate Applies to: 'table' and 'inline-table' elements Inherited: yes Percentages: N/A Media: visual Computed value: as specified This property selects a table's border model. The value 'separate' selects the separated borders border model. The value 'collapse' selects the collapsing borders model. The models are described below. 17.6.1 The separated borders model Name: border-spacing Value: <length> <length> ? | inherit Initial: 0 Applies to: 'table' and 'inline-table' elements* Inherited: yes Percentages: N/A Media: visual Computed value: two absolute lengths *) Note: user agents may also apply the 'border-spacing' property to 'frameset' elements. Which elements are 'frameset' elements is not defined by this specification and is up to the document language. For example, HTML4 defines a <FRAMESET element, and XHTML 1.0 defines a <frameset element. The 'border-spacing' property on a 'frameset' element can be thus used as a valid substitute for the non-standard 'framespacing' attribute. The lengths specify the distance that separates adjoining cell borders. If one length is specified, it gives both the horizontal and vertical spacing. If two are specified, the first gives the horizontal spacing and the second the vertical spacing. Lengths may not be negative. The distance between the table border and the borders of the cells on the edge of the table is the table's padding for that side, plus the relevant border spacing distance. For example, on the right hand side, the distance is padding-right + horizontal border-spacing . The width of the table is the distance from the left inner padding edge to the right inner padding edge (including the border spacing but excluding padding and border). However, in HTML and XHTML1, the width of the <table> element is the distance from the left border edge to the right border edge. Note: In CSS3 this peculiar requirement will be defined in terms of UA style sheet rules and the 'box-sizing' property.

**Full spec**: https://www.w3.org/TR/CSS22/box.html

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

