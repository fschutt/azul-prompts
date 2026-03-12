# Spec Paragraph Review: Box Sizing — group 1/6

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Box Sizing** (id: `box-sizing`): box-sizing: border-box vs content-box width/height interpretation

## Source Files to Read

- `layout/src/solver3/sizing.rs` (1964 lines)
- `layout/src/solver3/getters.rs` (4632 lines)
- `css/src/props/layout/dimensions.rs` (763 lines)

## Relevant Types

- `css/src/props/layout/dimensions.rs:36` — enum CalcAstItem
- `css/src/props/layout/dimensions.rs:222` — enum LayoutWidth
- `css/src/props/layout/dimensions.rs:294` — enum LayoutHeight
- `css/src/props/layout/dimensions.rs:379` — enum LayoutBoxSizing

## Spec Paragraph 1 (tag: `box-sizing:cdfe09`)

**Source**: 3.3. Box Edges for Sizing: the box-sizing property (from `css-sizing-3.html`)
**Section ID**: `box-sizing`
**Matched keywords**: box-sizing, border-box, content-box

> The box-sizing property defines whether fixed sizes (such as <length (https://www.w3.org/TR/css-values-4/#length-value) s and <percentage (https://www.w3.org/TR/css-values-4/#percentage-value) s) are assigned to the content box (https://www.w3.org/TR/css-box-4/#content-box) or to the border box (https://www.w3.org/TR/css-box-4/#border-box) . It affects the interpretation of all sizing properties (https://www.w3.org/TR/css-values-4/#percentage-value) , including flex-basis (https://www.w3.org/TR/css-flexbox-1/#propdef-flex-basis) .

## Spec Paragraph 2 (tag: `box-sizing:fead70`)

**Source**: 3.3. Box Edges for Sizing: the box-sizing property (from `css-sizing-3.html`)
**Section ID**: `box-sizing`
**Matched keywords**: box-sizing, border-box, content-box

> div.container { width : 38 em ; border : 1 em solid black ; } div.split { box-sizing : border-box ; width : 50 % ; border : 1 em silver ridge ; float : left ; } sample HTML fragment: < div class = "container" < div class = "split" This div occupies the left half. </ div < div class = "split" This div occupies the right half. </ div </ div demonstration of sample CSS and HTML: This div should occupy the left half. This div should occupy the right half. The two divs above should appear side by side, each (including borders) 50% of the content width of their container. If instead they are stacked one on top of the other then your browser does not support box-sizing . Note: Certain HTML elements, such as button , default to border-box behavior. See HTML for details on which elements have this behavior. In legacy CSS specifications, the terms width , height , minimum (min) width , minimum (min) height , maximum (max) width , and maximum (max) height generally refer to the inner size ( content-box (https://www.w3.org/TR/css-box-4/#content-box) size) of a box (https://www.w3.org/TR/css-display-3/#box) unless otherwise indicated. Refer to CSS User Interface 3 § 3.1 Changing the Box Model: the box-sizing property (https://www.w3.org/TR/css-ui-3/#box-sizing) for an explicit disambiguation of these terms for the Visual formatting model details (https://www.w3.org/TR/CSS21/visudet.html) section of [CSS2] . To avoid ambiguities, specification authors should avoid ambiguous uses of terms such as width or height without further qualification, and should explicitly refer and link to the inner size, the outer size, the size of the border-box (https://www.w3.org/TR/css2/box.html#box-dimensions) , the computed value (https://www.w3.org/TR/css-cascade-5/#computed-value) of the sizing properties , etc, as appropriate for each case. 3.4. New Column Sizing Values: the min-content , max-content , and fit-content() values

## Spec Paragraph 3 (tag: `box-sizing:3ba6d3`)

**Source**: 3.3. Box Edges for Sizing: the box-sizing property (from `css-sizing-3.html`)
**Section ID**: `box-sizing`
**Matched keywords**: box-sizing, border-box, content-box

> .box { box-sizing : border-box ; width : 100 px ; padding-left : 10 px ; border-left : 10 px solid ; } The inner size can’t be less than zero, so if the padding (https://www.w3.org/TR/css-box-4/#propdef-padding) + border (https://www.w3.org/TR/css-backgrounds-3/#propdef-border) is greater than the specified border-box size, the box will end up larger than specified. In this case, the content-box size will floor at 0px so the border-box size ends up at 120px , even though width: 100px is specified for the border box: .box { box-sizing : border-box ; width : 100 px ; padding-left : 60 px ; border-left : 60 px solid ; /* padding + border = 120px */ } This example uses box-sizing to evenly horizontally split two divs with fixed size borders inside a div container, which would otherwise require additional markup. sample CSS: div.container { width : 38 em ; border : 1 em solid black ; } div.split { box-sizing : border-box ; width : 50 % ; border : 1 em silver ridge ; float : left ; } sample HTML fragment: < div class = "container" < div class = "split" This div occupies the left half. </ div < div class = "split" This div occupies the right half. </ div </ div demonstration of sample CSS and HTML: This div should occupy the left half. This div should occupy the right half. The two divs above should appear side by side, each (including borders) 50% of the content width of their container. If instead they are stacked one on top of the other then your browser does not support box-sizing . Note: Certain HTML elements, such as button , default to border-box behavior. See HTML for details on which elements have this behavior. In legacy CSS specifications, the terms width , height , minimum (min) width , minimum (min) height , maximum (max) width , and maximum (max) height generally refer to the inner size ( content-box (https://www.w3.org/TR/css-box-4/#content-box) size) of a box (https://www.w3.org/TR/css-display-3/#box) unless otherwise indicated.

**Full spec**: https://www.w3.org/TR/css-sizing-3/#box-sizing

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

