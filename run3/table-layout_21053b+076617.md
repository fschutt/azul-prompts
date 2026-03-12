# Spec Paragraph Review: Table Layout — group 22/31

You are reviewing a CSS layout engine against 2 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Table Layout** (id: `table-layout`): Table formatting context and layout algorithm

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `table-layout:21053b`)

**Source**: 17.6.2.1 Border conflict resolution (from `css22-tables.html`)
**Matched keywords**: table, border-collapse

> <TABLE style="border-collapse: collapse; border: solid;"> <TR><TD style="border-right: hidden; border-bottom: hidden">foo</TD> <TD style="border: solid">bar</TD></TR> <TR><TD style="border: none">foo</TD> <TD style="border: solid">bar</TD></TR> </TABLE> 17.6.3 Border styles Some of the values of the 'border-style' have different meanings in tables than for other elements. In the list below they are marked with an asterisk. none No border. * hidden Same as 'none', but in the collapsing border model , also inhibits any other border (see the section on border conflicts ). dotted The border is a series of dots. dashed The border is a series of short line segments. solid The border is a single line segment. double The border is two solid lines. The sum of the two lines and the space between them equals the value of 'border-width' . groove The border looks as though it were carved into the canvas. ridge The opposite of 'groove': the border looks as though it were coming out of the canvas. * inset In the separated borders model , the border makes the entire box look as though it were embedded in the canvas. In the collapsing border model , drawn the same as 'ridge'. * outset In the separated borders model , the border makes the entire box look as though it were coming out of the canvas. In the collapsing border model , drawn the same as 'groove'. previous next contents properties index

## Spec Paragraph 2 (tag: `table-layout:076617`)

**Source**: 17.6.2.1 Border conflict resolution (from `css22-tables.html`)
**Matched keywords**: table, border-collapse

> <TABLE> <COL id="col1"><COL id="col2"><COL id="col3"> <TR id="row1"> <TD> 1 <TD> 2 <TD> 3 </TR> <TR id="row2"> <TD> 4 <TD class="cell5"> 5 <TD class="cell6"> 6 </TR> <TR id="row3"> <TD> 7 <TD> 8 <TD> 9 </TR> <TR id="row4"> <TD> 10 <TD> 11 <TD> 12 </TR> <TR id="row5"> <TD> 13 <TD> 14 <TD> 15 </TR> </TABLE> would produce something like this: [D] An example of a table with collapsed borders. Example(s): Here is an example of hidden collapsing borders: [D] Table with two omitted internal borders. HTML source: <TABLE style="border-collapse: collapse; border: solid;"> <TR><TD style="border-right: hidden; border-bottom: hidden">foo</TD> <TD style="border: solid">bar</TD></TR> <TR><TD style="border: none">foo</TD> <TD style="border: solid">bar</TD></TR> </TABLE> 17.6.3 Border styles Some of the values of the 'border-style' have different meanings in tables than for other elements. In the list below they are marked with an asterisk. none No border. * hidden Same as 'none', but in the collapsing border model , also inhibits any other border (see the section on border conflicts ). dotted The border is a series of dots. dashed The border is a series of short line segments. solid The border is a single line segment. double The border is two solid lines. The sum of the two lines and the space between them equals the value of 'border-width' . groove The border looks as though it were carved into the canvas. ridge The opposite of 'groove': the border looks as though it were coming out of the canvas. * inset In the separated borders model , the border makes the entire box look as though it were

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

