# Spec Paragraph Review: Box Model — group 35/113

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

## Spec Paragraph 1 (tag: `box-model:04846b`)

**Source**: 5.2. Text Edge Metrics: the line-fit-edge property (from `css-inline-3.html`)
**Section ID**: `text-edges`
**Matched keywords**: margin, padding, border

> Use the ideographic-over baseline / ideographic-under baseline as the over (https://www.w3.org/TR/css-writing-modes-4/#over) / under (https://www.w3.org/TR/css-writing-modes-4/#under) edge. " data-dfn-type="value" data-export id="valdef-line-fit-edge-ideographic-ink" ideographic-ink Use the ideographic-ink-over baseline / ideographic-ink-under baseline as the over (https://www.w3.org/TR/css-writing-modes-4/#over) / under (https://www.w3.org/TR/css-writing-modes-4/#under) edge. " data-dfn-type="value" data-export id="valdef-line-fit-edge-alphabetic" alphabetic Use the alphabetic baseline as the under (https://www.w3.org/TR/css-writing-modes-4/#under) edge. Is text a reasonable name for the ascent/descent metrics, or can we think of something better? Ditto leading as a keyword. [Issue #8067] Unless line-fit-edge is leading —​in which case the box’s own line-height is used to add spacing—​the box’s margin, padding, and border also contribute to the layout bounds . Note: The leading and text values rely on the font ascent and descent to make sure the text fits. Other values are more likely to result in overlap or overflow caused by ascents above the specified metrics (such as for diacritics), so authors using these values need to be careful to provide sufficient spacing for the text, particularly in multi-lingual contexts. The line-fit-edge property, showing values for leading , cap , and ex . The red lines indicate the layout bounds of the inline box. This illustration doesn’t match actual font metrics, it’s actually illustrating the cap-height, not the ascent. [Issue #11364] When line-fit-edge is leading ,

## Spec Paragraph 2 (tag: `box-model:533ca2`)

**Source**: 5.1. Line Spacing: the line-height property (from `css-inline-3.html`)
**Section ID**: `line-height-property`
**Matched keywords**: margin, padding, border

> The preferred line height is this number multiplied by the element’s computed font-size (https://www.w3.org/TR/CSS21/fonts.html#propdef-font-size) . Negative values are illegal. The computed value (https://www.w3.org/TR/CSS21/cascade.html#computed-value) is the same as the specified value (https://www.w3.org/TR/CSS21/cascade.html#specified-value) . <percentage [0,∞] (https://www.w3.org/TR/css-values-4/#percentage-value) The preferred line height (https://www.w3.org/TR/css-values-4/#percentage-value) and computed value (https://www.w3.org/TR/CSS21/cascade.html#computed-value) of the property is this percentage of the element’s computed font-size (https://www.w3.org/TR/CSS21/fonts.html#propdef-font-size) . Negative values are illegal. Note: Metrics from fonts other than the first available font (https://www.w3.org/TR/css-fonts-4/#first-available-font) only impact the layout bounds of an inline box (https://www.w3.org/TR/css-display-3/#inline-box) with line-height: normal . The three rules in the example below have the same used line height: div { line-height : 1.2 ; font-size : 10 pt } /* number */ div { line-height : 1.2 em ; font-size : 10 pt } /* length */ div { line-height : 120 % ; font-size : 10 pt } /* percentage */ However, they inherit differently: the first one inherits as a number, which will lead to different line heights if descendants have different font sizes; the last two as inherit as absolute lengths, which will not be influenced by the font size on descendants. The fact that percentages compute to lengths is annoying. See also Issue 3118 and Issue 2165 . Note: When line-fit-edge is leading , the margins, borders, and padding of inline boxes (https://www.w3.org/TR/css-display-3/#inline-box) do not affect the line box’s height calculation. However, they are still rendered around these boxes. This means that if the size specified by line-height is less than the size of the box, backgrounds and borders can “bleed” into adjoining line boxes, potentially obscuring earlier content. 5.2. Text Edge Metrics: the line-fit-edge property Name: line-fit-edge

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

