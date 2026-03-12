# Spec Paragraph Review: Containing Block — group 80/80

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Containing Block** (id: `containing-block`): Containing block establishment and resolution

## Source Files to Read

- `layout/src/solver3/mod.rs` (816 lines)

## Spec Paragraph 1 (tag: `containing-block:cc1453`)

**Source**: 17.6.1.1 Borders and Backgrounds around empty cells: the (from `css22-tables.html`)
**Matched keywords**: ancestor

> The following rule causes borders and backgrounds to be drawn around all cells: table { empty-cells: show } 17.6.2 The collapsing border model In the collapsing border model, it is possible to specify borders that surround all or part of a cell, row, row group, column, and column group. Borders for HTML's "rules" attribute can be specified this way. Borders are centered on the grid lines between the cells. User agents must find a consistent rule for rounding off in the case of an odd number of discrete units (screen pixels, printer dots). The diagram below shows how the width of the table, the widths of the borders, the padding, and the cell width interact. Their relation is given by the following equation, which holds for every row of the table: row-width = (0.5 * border-width 0 ) + padding-left 1 + width 1 + padding-right 1 + border-width 1 + padding-left 2 +...+ padding-right n + (0.5 * border-width n ) Here n is the number of cells in the row, padding-left i and padding-right i refer to the left (resp., right) padding of cell i , and border-width i refers to the border between cells i and i + 1. UAs must compute an initial left and right border width for the table by examining the first and last cells in the first row of the table. The left border width of the table is half of the first cell's collapsed left border, and the right border width of the table is half of the last cell's collapsed right border. If subsequent rows have larger collapsed left and right borders, then any excess spills into the margin area of the table. The top border width of the table is computed by examining all cells who collapse their top borders with the top border of the table. The top border width of the table is equal to half of the maximum collapsed top border. The bottom border width is computed by examining all cells whose bottom borders collapse with the bottom of the table. The bottom border width is equal to half of the maximum collapsed bottom border. Any borders that spill into the margin are taken into account when determining if the table overflows some ancestor (see 'overflow' ). [D] Schema showing the widths of cells and borders and the padding of cells. Note that in this model, the width of the table includes half the table border. Also, in this model, a table does not have padding (but does have margins). CSS 2.2 does not define where the edge of a background on a table element lies. 17.6.2.1 Border conflict resolution In the collapsing border model, borders at every edge of every cell may be specified by border properties on a variety of elements that meet at that edge (cells, rows, row groups, columns, column groups, and the table itself), and these borders may vary in width, style, and color. The rule of thumb is that at each edge the most "eye catching" border style is chosen, except that any occurrence of the style 'hidden' unconditionally turns the border off. The following rules determine which border style "wins" in case of a conflict: Borders with the 'border-style' of 'hidden' take precedence over all other conflicting borders. Any border with this value suppresses all borders at this location. Borders with a style of 'none' have the lowest priority. Only if the border properties of all the elements meeting at this edge are 'none' will the border be omitted (but note that 'none' is the default value for the border style.) If none of the styles are 'hidden' and at least one of them is not 'none', then narrow borders are discarded in favor of wider ones. If several have the same 'border-width' then styles are preferred in this order: 'double', 'solid', 'dashed', 'dotted', 'ridge', 'outset', 'groove', and the lowest: 'inset'. If border styles differ only in color, then a style set on a

**Full spec**: https://www.w3.org/TR/CSS22/visudet.html#containing-block-details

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

