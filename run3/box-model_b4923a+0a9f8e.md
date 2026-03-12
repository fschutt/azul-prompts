# Spec Paragraph Review: Box Model — group 9/113

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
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

## Spec Paragraph 1 (tag: `box-model:b4923a`)

**Source**: 17.4.1 Caption position and alignment (from `css22-tables.html`)
**Matched keywords**: border edge, margin, padding, border

> caption { caption-side: bottom; width: auto; text-align: left } 17.5 Visual layout of table contents Internal table elements generate rectangular boxes which participate in the table formatting context established by the table box. These boxes have content and borders and cells have padding as well. Internal table elements do not have margins. The visual layout of these boxes is governed by a rectangular, irregular grid of rows and columns. Each box occupies a whole number of grid cells, determined according to the following rules. These rules do not apply to HTML 4 or earlier HTML versions; HTML imposes its own limitations on row and column spans. Each row box occupies one row of grid cells. Together, the row boxes fill the table from top to bottom in the order they occur in the source document (i.e., the table occupies exactly as many grid rows as there are row elements). A row group occupies the same grid cells as the rows it contains. A column box occupies one or more columns of grid cells. Column boxes are placed next to each other in the order they occur. The first column box may be either on the left or on the right, depending on the value of the 'direction' property of the table. A column group box occupies the same grid cells as the columns it contains. Cells may span several rows or columns. (Although CSS 2.2 does not define how the number of spanned rows or columns is determined, a user agent may have special knowledge about the source document; a future update of CSS may provide a way to express this knowledge in CSS syntax.) Each cell is thus a rectangular box, one or more grid cells wide and high. The top row of this rectangle is in the row specified by the cell's parent. The rectangle must be as far to the left as possible, but the part of the cell in the first column it occupies must not overlap with any other cell box (i.e., a row-spanning cell starting in a prior row), and the cell must be to the right of all cells in the same row that are earlier in the source document. If this position would cause a column-spanning cell to overlap a row-spanning cell from a prior row, CSS does not define the results: implementations may either overlap the cells (as is done in many HTML implementations) or may shift the later cell to the right to avoid such overlap. (This constraint holds if the 'direction' property of the table is 'ltr'; if the 'direction' is 'rtl', interchange "left" and "right" in the previous two sentences.) A cell box cannot extend beyond the last row box of a table or row group; the user agents must shorten it until it fits. The edges of the rows, columns, row groups and column groups in the collapsing borders model coincide with the hypothetical grid lines on which the borders of the cells are centered. (And thus, in this model, the rows together exactly cover the table, leaving no gaps; ditto for the columns.) In the separated borders model, the edges coincide with the border edges of cells. (And thus, in this model, there may be gaps between the rows, columns, row groups or column groups, corresponding to the 'border-spacing' property.) Note. Positioning and floating of table cells can cause them not to be table cells anymore, according to the rules in section 9.7 . When floating is used, the rules on anonymous table objects may cause an anonymous cell object to be created as well. Here is an example illustrating rule 5. The following illegal (X)HTML snippet defines conflicting cells: <table> <tr><td>1 </td><td rowspan="2">2 </td><td>3 </td><td>4 </td></tr> <tr><td colspan="2">5 </td></tr> </table> User agents are free to visually overlap the cells, as in the figure on the left, or to shift the cell to avoid the visual overlap, as in the figure on the right. [D] Two possible renderings of an erroneous HTML table. 17.5.1 Table layers and transparency

## Spec Paragraph 2 (tag: `box-model:0a9f8e`)

**Source**: 17.4.1 Caption position and alignment (from `css22-tables.html`)
**Matched keywords**: border edge, margin, padding, border

> This property specifies the position of the caption box with respect to the table box. Values have the following meanings: top Positions the caption box above the table box. bottom Positions the caption box below the table box. Note: CSS2 described a different width and horizontal alignment behavior. That behavior will be introduced in CSS3 using the values 'top-outside' and 'bottom-outside' on this property. To align caption content horizontally within the caption box, use the 'text-align' property. Example(s): In this example, the 'caption-side' property places captions below tables. The caption will be as wide as the parent of the table, and caption text will be left-justified. caption { caption-side: bottom; width: auto; text-align: left } 17.5 Visual layout of table contents Internal table elements generate rectangular boxes which participate in the table formatting context established by the table box. These boxes have content and borders and cells have padding as well. Internal table elements do not have margins. The visual layout of these boxes is governed by a rectangular, irregular grid of rows and columns. Each box occupies a whole number of grid cells, determined according to the following rules. These rules do not apply to HTML 4 or earlier HTML versions; HTML imposes its own limitations on row and column spans. Each row box occupies one row of grid cells. Together, the row boxes fill the table from top to bottom in the order they occur in the source document (i.e., the table occupies exactly as many grid rows as there are row elements). A row group occupies the same grid cells as the rows it contains. A column box occupies one or more columns of grid cells. Column boxes are placed next to each other in the order they occur. The first column box may be either on the left or on the right, depending on the value of the 'direction' property of the table. A column group box occupies the same grid cells as the columns it contains. Cells may span several rows or columns. (Although CSS 2.2 does not define how the number of spanned rows or columns is determined, a user agent may have special knowledge about the source document; a future update of CSS may provide a way to express this knowledge in CSS syntax.) Each cell is thus a rectangular box, one or more grid cells wide and high. The top row of this rectangle is in the row specified by the cell's parent. The rectangle must be as far to the left as possible, but the part of the cell in the first column it occupies must not overlap with any other cell box (i.e., a row-spanning cell starting in a prior row), and the cell must be to the right of all cells in the same row that are earlier in the source document. If this position would cause a column-spanning cell to overlap a row-spanning cell from a prior row, CSS does not define the results: implementations may either overlap the cells (as is done in many HTML implementations) or may shift the later cell to the right to avoid such overlap. (This constraint holds if the 'direction' property of the table is 'ltr'; if the 'direction' is 'rtl', interchange "left" and "right" in the previous two sentences.) A cell box cannot extend beyond the last row box of a table or row group; the user agents must shorten it until it fits. The edges of the rows, columns, row groups and column groups in the collapsing borders model coincide with the hypothetical grid lines on which the borders of the cells are centered. (And thus, in this model, the rows together exactly cover the table, leaving no gaps; ditto for the columns.) In the separated borders model, the edges coincide with the border edges of cells. (And thus, in this model, there may be gaps between the rows, columns, row groups or column groups, corresponding to the 'border-spacing' property.) Note. Positioning and floating of table cells can cause them not to be table cells anymore, according to the rules in section 9.7 . When floating is used, the rules on anonymous table objects may cause an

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

