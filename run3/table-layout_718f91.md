# Spec Paragraph Review: Table Layout — group 13/31

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Table Layout** (id: `table-layout`): Table formatting context and layout algorithm

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `table-layout:718f91`)

**Source**: 3.3. (from `css-position-3.html`)
**Section ID**: `relpos-insets`
**Matched keywords**: table, table-row, table-cell

> If specified on a table-row-group (https://www.w3.org/TR/css-display-4/#valdef-display-table-row-group) , table-header-group (https://www.w3.org/TR/css-display-4/#valdef-display-table-header-group) , table-footer-group (https://www.w3.org/TR/css-display-4/#valdef-display-table-footer-group) , or table-row (https://www.w3.org/TR/css-display-4/#valdef-display-table-row) box (https://www.w3.org/TR/css-display-4/#box) the shift affects all the contents of the box, including all table cells (https://www.w3.org/TR/css-display-4/#valdef-display-table-cell) that originate in the affected row, but not those that don’t.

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

