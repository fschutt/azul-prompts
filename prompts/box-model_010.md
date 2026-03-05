# Spec Paragraph Review: Box Model — paragraph 10/50

You are reviewing a CSS layout engine against ONE specific W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what this paragraph requires.

## Feature Context

**Box Model** (id: `box-model`): Content, padding, border, margin calculation

## Source Files to Read

- `layout/src/solver3/geometry.rs` (382 lines)
- `layout/src/solver3/getters.rs` (4213 lines)

## Spec Paragraph to Verify

**Source**: 17.6 Borders (from `css22-tables.html`)
**Matched keywords**: padding edge, border edge, padding, border

> This property selects a table's border model. The value 'separate' selects the separated borders border model. The value 'collapse' selects the collapsing borders model. The models are described below. 17.6.1 The separated borders model Name: border-spacing Value: <length> <length> ? | inherit Initial: 0 Applies to: 'table' and 'inline-table' elements* Inherited: yes Percentages: N/A Media: visual Computed value: two absolute lengths *) Note: user agents may also apply the 'border-spacing' property to 'frameset' elements. Which elements are 'frameset' elements is not defined by this specification and is up to the document language. For example, HTML4 defines a <FRAMESET element, and XHTML 1.0 defines a <frameset element. The 'border-spacing' property on a 'frameset' element can be thus used as a valid substitute for the non-standard 'framespacing' attribute. The lengths specify the distance that separates adjoining cell borders. If one length is specified, it gives both the horizontal and vertical spacing. If two are specified, the first gives the horizontal spacing and the second the vertical spacing. Lengths may not be negative. The distance between the table border and the borders of the cells on the edge of the table is the table's padding for that side, plus the relevant border spacing distance. For example, on the right hand side, the distance is padding-right + horizontal border-spacing . The width of the table is the distance from the left inner padding edge to the right inner padding edge (including the border spacing but excluding padding and border). However, in HTML and XHTML1, the width of the <table> element is the distance from the left border edge to the right border edge. Note: In CSS3 this peculiar requirement will be defined in terms of UA style sheet rules and the 'box-sizing' property. In this model, each cell has an individual border. The 'border-spacing' property specifies the distance between the borders of adjoining cells. In this space, the row, column, row group, and column group backgrounds are invisible, allowing the table background to show through. Rows, columns, row groups, and column groups cannot have borders (i.e., user agents must ignore the border properties for those elements). Example(s): The table in the figure below could be the result of a style sheet like this: table { border: outset 10pt; border-collapse: separate; border-spacing: 15pt } td { border: inset 5pt } td.special { border: inset 10pt } /* The top-left cell */ [D] A table with 'border-spacing' set to a length value. Note that each cell has its own border, and the table has a separate border as well. 17.6.1.1 Borders and Backgrounds around empty cells: the 'empty-cells' property Name: empty-cells Value: show | hide | inherit Initial: show Applies to: 'table-cell' elements Inherited: yes Percentages: N/A Media: visual Computed value: as specified In the separated borders model, this property controls the

**Full spec**: https://www.w3.org/TR/CSS22/box.html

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

