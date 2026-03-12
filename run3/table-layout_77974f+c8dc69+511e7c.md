# Spec Paragraph Review: Table Layout — group 5/31

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Table Layout** (id: `table-layout`): Table formatting context and layout algorithm

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `table-layout:77974f`)

**Source**: 17.2.1 Anonymous table objects (from `css22-tables.html`)
**Matched keywords**: table, table-row, table-cell, table-column, caption

> The following steps are performed in three stages. Remove irrelevant boxes: All child boxes of a 'table-column' parent are treated as if they had 'display: none'. If a child C of a 'table-column-group' parent is not a 'table-column' box, then it is treated as if it had 'display: none'. If a child C of a tabular container P is an anonymous inline box that contains only white space, and its immediately preceding and following siblings, if any, are proper table descendants of P and are either 'table-caption' or internal table boxes, then it is treated as if it had 'display: none'. A box D is a proper table descendant of A if D can be a descendant of A without causing the generation of any intervening 'table' or 'inline-table' boxes. If a box B is an anonymous inline containing only white space, and is between two immediate siblings each of which is either an internal table box or a 'table-caption' box then B is treated as if it had 'display: none'. Generate missing child wrappers: If a child C of a 'table' or 'inline-table' box is not a proper table child, then generate an anonymous 'table-row' box around C and all consecutive siblings of C that are not proper table children. If a child C of a row group box is not a 'table-row' box, then generate an anonymous 'table-row' box around C and all consecutive siblings of C that are not 'table-row' boxes. If a child C of a 'table-row' box is not a 'table-cell', then generate an anonymous 'table-cell' box around C and all consecutive siblings of C that are not 'table-cell' boxes. Generate missing parents: For each 'table-cell' box C in a sequence of consecutive internal table and 'table-caption' siblings, if C 's parent is not a 'table-row' then generate an anonymous 'table-row' box around C and all consecutive siblings of C that are 'table-cell' boxes. For each proper table child C in a sequence of consecutive proper table children, if C is misparented then generate an anonymous 'table' or 'inline-table' box T around C and all consecutive siblings of C that are proper table children. (If C's parent is an 'inline' box, then T must be an 'inline-table' box; otherwise it must be a 'table' box.) A 'table-row' is misparented if its parent is neither a row group box nor a 'table' or 'inline-table' box. A 'table-column' box is misparented if its parent is neither a 'table-column-group' box nor a 'table' or 'inline-table' box. A row group box, 'table-column-group' box, or 'table-caption' box is misparented if its parent is neither a 'table' box nor an 'inline-table' box. Example(s): In this XML example, a 'table' element is assumed to contain the HBOX element: <HBOX> <VBOX>George</VBOX> <VBOX>4287</VBOX> <VBOX>1998</VBOX> </HBOX> because the associated style sheet is: HBOX { display: table-row } VBOX { display: table-cell } Example(s): In this example, three 'table-cell' elements are assumed to contain the text in the ROWs. Note that the text is further encapsulated in anonymous inline boxes, as explained in visual formatting model : <STACK> <ROW>This is the <D>top</D> row.</ROW> <ROW>This is the <D>middle</D> row.</ROW> <ROW>This is the <D>bottom</D> row.</ROW> </STACK> The style sheet is: STACK { display: inline-table } ROW { display: table-row } D { display: inline; font-weight: bolder } 17.3 Columns Table cells may belong to two contexts: rows and columns. However, in the source document cells are descendants of rows, never of columns. Nevertheless, some aspects of cells can be influenced by

## Spec Paragraph 2 (tag: `table-layout:c8dc69`)

**Source**: 17.2.1 Anonymous table objects (from `css22-tables.html`)
**Matched keywords**: table, table-row, table-cell, table-column, caption

> A 'table' or 'inline-table' box or row group box internal table box A 'table-cell' box, 'table-row' box, row group box, 'table-column' box, or 'table-column-group' box. tabular container A 'table-row' box or proper table row parent consecutive Two sibling boxes are consecutive if they have no intervening siblings other than, optionally, an anonymous inline containing only white spaces. A sequence of sibling boxes is consecutive if each box in the sequence is consecutive to the one before it in the sequence. For the purposes of these rules, out-of-flow elements are represented as inline elements of zero width and height. Their containing blocks are chosen accordingly. The following steps are performed in three stages. Remove irrelevant boxes: All child boxes of a 'table-column' parent are treated as if they had 'display: none'. If a child C of a 'table-column-group' parent is not a 'table-column' box, then it is treated as if it had 'display: none'. If a child C of a tabular container P is an anonymous inline box that contains only white space, and its immediately preceding and following siblings, if any, are proper table descendants of P and are either 'table-caption' or internal table boxes, then it is treated as if it had 'display: none'. A box D is a proper table descendant of A if D can be a descendant of A without causing the generation of any intervening 'table' or 'inline-table' boxes. If a box B is an anonymous inline containing only white space, and is between two immediate siblings each of which is either an internal table box or a 'table-caption' box then B is treated as if it had 'display: none'. Generate missing child wrappers: If a child C of a 'table' or 'inline-table' box is not a proper table child, then generate an anonymous 'table-row' box around C and all consecutive siblings of C that are not proper table children. If a child C of a row group box is not a 'table-row' box, then generate an anonymous 'table-row' box around C and all consecutive siblings of C that are not 'table-row' boxes. If a child C of a 'table-row' box is not a 'table-cell', then generate an anonymous 'table-cell' box around C and all consecutive siblings of C that are not 'table-cell' boxes. Generate missing parents: For each 'table-cell' box C in a sequence of consecutive internal table and 'table-caption' siblings, if C 's parent is not a 'table-row' then generate an anonymous 'table-row' box around C and all consecutive siblings of C that are 'table-cell' boxes. For each proper table child C in a sequence of consecutive proper table children, if C is misparented then generate an anonymous 'table' or 'inline-table' box T around C and all consecutive siblings of C that are proper table children. (If C's parent is an 'inline' box, then T must be an 'inline-table' box; otherwise it must be a 'table' box.) A 'table-row' is misparented if its parent is neither a row group box nor a 'table' or 'inline-table' box. A 'table-column' box is misparented if its parent is neither a 'table-column-group' box nor a 'table' or 'inline-table' box. A row group box, 'table-column-group' box, or 'table-caption' box is misparented if its parent is neither a 'table' box nor an 'inline-table' box. Example(s): In this XML example, a 'table' element is assumed to contain the HBOX element: <HBOX> <VBOX>George</VBOX> <VBOX>4287</VBOX> <VBOX>1998</VBOX> </HBOX> because the associated style sheet is: HBOX { display: table-row } VBOX { display: table-cell } Example(s):

## Spec Paragraph 3 (tag: `table-layout:511e7c`)

**Source**: 17.2 The CSS table model (from `css22-tables.html`)
**Matched keywords**: table, table-row, table-cell, table-column, caption

> HTML: COL) Specifies that an element describes a column of cells. table-column-group (In HTML: COLGROUP) Specifies that an element groups one or more columns. table-cell (In HTML: TD, TH) Specifies that an element represents a table cell. table-caption (In HTML: CAPTION) Specifies a caption for the table. All elements with 'display: table-caption' must be rendered, as described in section 17.4. Replaced elements with these 'display' values are treated as their given display types during layout. For example, an image that is set to 'display: table-cell' will fill the available cell space, and its dimensions might contribute towards the table sizing algorithms, as with an ordinary cell. Elements with 'display' set to 'table-column' or 'table-column-group' are not rendered (exactly as if they had 'display: none'), but they are useful, because they may have attributes which induce a certain style for the columns they represent. The default style sheet for HTML4 in the appendix illustrates the use of these values for HTML4: table { display: table } tr { display: table-row } thead { display: table-header-group } tbody { display: table-row-group } tfoot { display: table-footer-group } col { display: table-column } colgroup { display: table-column-group } td, th { display: table-cell } caption { display: table-caption } User agents may ignore these 'display' property values for HTML table elements, since HTML tables may be rendered using other algorithms intended for backwards compatible rendering. However, this is not meant to discourage the use of 'display: table' on other, non-table elements in HTML. 17.2.1 Anonymous table objects Document languages other than HTML may not contain all the elements in the CSS 2.21 table model. In these cases, the "missing" elements must be assumed in order for the table model to work. Any table element will automatically generate necessary anonymous table objects around itself, consisting of at least three nested objects corresponding to a 'table'/'inline-table' element, a 'table-row' element, and a 'table-cell' element. Missing elements generate anonymous objects (e.g., anonymous boxes in visual table layout) according to the following rules: For the purposes of these rules, the following terms are defined: row group box A 'table-row-group', 'table-header-group', or 'table-footer-group' proper table child A 'table-row' box, row group box, 'table-column' box, 'table-column-group' box, or 'table-caption' box. proper table row parent A 'table' or 'inline-table' box or row group box internal table box A 'table-cell' box, 'table-row' box, row group box, 'table-column' box, or 'table-column-group' box. tabular container A 'table-row' box or proper table row parent consecutive Two sibling boxes are consecutive if they have no intervening siblings other than, optionally, an anonymous inline containing only white spaces. A sequence of sibling boxes is consecutive if each box in the sequence is consecutive to the one before it in the sequence. For the purposes of these rules, out-of-flow elements are represented as inline elements of zero width and height. Their containing blocks are chosen accordingly. The following steps are performed in three stages. Remove irrelevant boxes: All child boxes of a 'table-column' parent are treated as if they had 'display: none'. If a child C of a 'table-column-group' parent is not a 'table-column' box, then it is treated as if it had 'display: none'. If a child C of a tabular container P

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

