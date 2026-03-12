# Spec Paragraph Review: Table Layout — group 8/31

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Table Layout** (id: `table-layout`): Table formatting context and layout algorithm

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `table-layout:ec2600`)

**Source**: 3.3. (from `css-position-3.html`)
**Section ID**: `relpos-insets`
**Matched keywords**: table, table-row, table-cell, table-column

> div.a8 { position : relative ; direction : ltr ; left : -1 em ; right : auto } div.a8 { position : relative ; direction : ltr ; left : auto ; right : 1 em } div.a8 { position : relative ; direction : ltr ; left : -1 em ; right : 5 em } If specified on a table-row-group (https://www.w3.org/TR/css-display-4/#valdef-display-table-row-group) , table-header-group (https://www.w3.org/TR/css-display-4/#valdef-display-table-header-group) , table-footer-group (https://www.w3.org/TR/css-display-4/#valdef-display-table-footer-group) , or table-row (https://www.w3.org/TR/css-display-4/#valdef-display-table-row) box (https://www.w3.org/TR/css-display-4/#box) the shift affects all the contents of the box, including all table cells (https://www.w3.org/TR/css-display-4/#valdef-display-table-cell) that originate in the affected row, but not those that don’t. Note: Since position does not apply to table-column-group (https://www.w3.org/TR/css-display-4/#valdef-display-table-column-group) or table-column (https://www.w3.org/TR/css-display-4/#valdef-display-table-column) boxes, they are not affected by relative positioning . 3.4. Sticky positioning Sticky positioning is similar to relative positioning except the offsets are automatically calculated in reference to the nearest scrollport (https://www.w3.org/TR/css-overflow-3/#nearest-scrollport) . For a sticky positioned box (https://www.w3.org/TR/css-display-4/#box) , the inset properties represent insets from the respective edges of the nearest scrollport (https://www.w3.org/TR/css-overflow-3/#nearest-scrollport) , defining the sticky view rectangle used to constrain the box’s position. (For this purpose an auto value represents a zero inset.) If this results in a sticky view rectangle size in any axis less than the size of the border box (https://www.w3.org/TR/css-box-4/#border-box) of the sticky box in that axis, then the effective end (https://www.w3.org/TR/css-writing-modes-4/#end) -edge inset in the affected axis is reduced (possibly becoming negative) to bring the sticky view rectangle ’s size up to the size of the border box in that axis (where end is interpreted relative to the writing mode (https://www.w3.org/TR/css-writing-modes-4/#writing-mode) of the containing block (https://www.w3.org/TR/css-display-4/#containing-block) ).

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

