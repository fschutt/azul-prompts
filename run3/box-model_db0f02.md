# Spec Paragraph Review: Box Model — group 45/113

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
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

## Spec Paragraph 1 (tag: `box-model:db0f02`)

**Source**: 9.5 Floats (from `css22-visuren.html`)
**Matched keywords**: margin edge, margin, border

> A line box is next to a float when there exists a vertical position that satisfies all of these four conditions: (a) at or below the top of the line box, (b) at or above the bottom of the line box, (c) below the top margin edge of the float, and (d) above the bottom margin edge of the float. Note: this means that floats with zero outer height or negative outer height do not shorten line boxes. If a shortened line box is too small to contain any content, then the line box is shifted downward (and its width recomputed) until either some content fits or there are no more floats present. Any content in the current line before a floated box is reflowed in the same line on the other side of the float. In other words, if inline-level boxes are placed on the line before a left float is encountered that fits in the remaining line box space, the left float is placed on that line, aligned with the top of the line box, and then the inline-level boxes already on the line are moved accordingly to the right of the float (the right being the other side of the left float) and vice versa for rtl and right floats. The border box of a table, a block-level replaced element, or an element in the normal flow that establishes a new block formatting context (such as an element with 'overflow' other than 'visible') must not overlap the margin box of any floats in the same block formatting context as the element itself. If necessary, implementations should clear the said element by placing it below any preceding floats, but may place it adjacent to such floats if there is sufficient space. They may even make the border box of said element narrower than defined by section 10.3.3. CSS2 does not define when a UA may put said element next to the float or by how much said element may become narrower. Example(s): Example. In the following document fragment, the containing block is too narrow to contain the content next to the float, so the content gets moved to below the floats where it is aligned in the line box according to the text-align property. p { width: 10em; border: solid aqua; } span { float: left; width: 5em; height: 5em; border: solid blue; } ... <p> <span> </span> Supercalifragilisticexpialidocious </p> This fragment might look like this: Several floats may be adjacent, and this model also applies to adjacent floats in the same line. Example(s): The following rule floats all IMG boxes with class="icon" to the left (and sets the left margin to '0'): img.icon { float: left; margin-left: 0; } Consider the following HTML source and style sheet: <!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN"> <HTML> <HEAD> <TITLE>Float example</TITLE> <STYLE type="text/css"> IMG { float: left } BODY, P, IMG { margin: 2em } </STYLE> </HEAD> <BODY> <P><IMG src=img.png alt="This image will illustrate floats"> Some sample text that has no other... </BODY> </HTML> The IMG box is floated to the left. The content that follows is formatted to the right of the float, starting on the same line as the float. The line boxes to the right of the float are shortened due to the float's presence, but resume their "normal" width (that of the containing block established by the P element) after the float. This document might be formatted as: [D] Formatting would have been exactly the same if the document had been: <BODY> <P>Some sample text <IMG src=img.png alt="This image will illustrate floats"> that has no other... </BODY> because the content to the left of the float is displaced by the float and reflowed down its right side. As stated in section 8.3.1 , the margins of floating boxes never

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

