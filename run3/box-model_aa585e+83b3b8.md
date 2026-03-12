# Spec Paragraph Review: Box Model — group 2/113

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

## Spec Paragraph 1 (tag: `box-model:aa585e`)

**Source**:  (from `css22-box.html`)
**Matched keywords**: content edge, padding edge, border edge, margin edge, margin, padding, border

> The content edge surrounds the rectangle given by the width and height of the box, which often depend on the element's rendered content . The four content edges define the box's content box . padding edge The padding edge surrounds the box padding. If the padding has 0 width, the padding edge is the same as the content edge. The four padding edges define the box's padding box . border edge The border edge surrounds the box's border. If the border has 0 width, the border edge is the same as the padding edge. The four border edges define the box's border box . margin edge or outer edge The margin edge surrounds the box margin. If the margin has 0 width, the margin edge is the same as the border edge. The four margin edges define the box's margin box . Each edge may be broken down into a top, right, bottom, and left edge. The dimensions of the content area of a box &mdash; the content width and content height &mdash; depend on several factors: whether the element generating the box has the 'width' or 'height' property set, whether the box contains text or other boxes, whether the box is a table, etc. Box widths and heights are discussed in the chapter on visual formatting model details . The background style of the content, padding, and border areas of a box is specified by the 'background' property of the generating element. Margin backgrounds are always transparent. 8.2 Example of margins, padding, and borders This example illustrates how margins, padding, and borders interact. The example HTML document: <!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01//EN"> <HTML> <HEAD> <TITLE>Examples of margins, padding, and borders</TITLE> <STYLE type="text/css"> UL { background: yellow; margin: 12px 12px 12px 12px; padding: 3px 3px 3px 3px; /* No borders set */ } LI { color: white; /* text color is white */ background: blue; /* Content, padding will be blue */ margin: 12px 12px 12px 12px; padding: 12px 0px 12px 12px; /* Note 0px padding right */ list-style: none /* no glyphs before a list item */ /* No borders set */ } LI.withborder { border-style: dashed; border-width: medium; /* sets border width on all sides */ border-color: lime; } </STYLE> </HEAD> <BODY> <UL> <LI>First element of list <LI class="withborder">Second element of list is a bit longer to illustrate wrapping. </UL> </BODY> </HTML> results in a document tree with (among other relationships) a UL element that has two LI children. The first of the following diagrams illustrates what this example would produce. The second illustrates the relationship between the margins, padding, and borders of the UL elements and those of its children LI elements. (Image is not to scale.) [D] Note that: The content width for each LI box is calculated top-down; the containing

## Spec Paragraph 2 (tag: `box-model:83b3b8`)

**Source**:  (from `css22-box.html`)
**Matched keywords**: content edge, box dimensions, margin, padding, border

> Contents 8.1 Box dimensions 8.2 Example of margins, padding, and borders 8.3 Margin properties: 'margin-top' , 'margin-right' , 'margin-bottom' , 'margin-left' , and 'margin' 8.3.1 Collapsing margins 8.4 Padding properties: 'padding-top' , 'padding-right' , 'padding-bottom' , 'padding-left' , and 'padding' 8.5 Border properties 8.5.1 Border width: 'border-top-width' , 'border-right-width' , 'border-bottom-width' , 'border-left-width' , and 'border-width' 8.5.2 Border color: 'border-top-color' , 'border-right-color' , 'border-bottom-color' , 'border-left-color' , and 'border-color' 8.5.3 Border style: 'border-top-style' , 'border-right-style' , 'border-bottom-style' , 'border-left-style' , and 'border-style' 8.5.4 Border shorthand properties: 'border-top' , 'border-right' , 'border-bottom' , 'border-left' , and 'border' 8.6 The box model for inline elements in bidirectional context The CSS box model describes the rectangular boxes that are generated for elements in the document tree and laid out according to the visual formatting model . 8.1 Box dimensions Each box has a content area (e.g., text, an image, etc.) and optional surrounding padding , border , and margin areas; the size of each area is specified by properties defined below. The following diagram shows how these areas relate and the terminology used to refer to pieces of margin, border, and padding: [D] The margin, border, and padding can be broken down into top, right, bottom, and left segments (e.g., in the diagram, "LM" for left margin, "RP" for right padding, "TB" for top border, etc.). The perimeter of each of the four areas (content, padding, border, and margin) is called an "edge", so each box has four edges: content edge or inner edge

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

