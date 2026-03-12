# Spec Paragraph Review: Line Height & Vertical Align — group 1/9

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Line Height & Vertical Align** (id: `line-height`): Leading, half-leading, and vertical alignment

## Source Files to Read

- `layout/src/text3/glyphs.rs` (668 lines)
- `css/src/props/style/text.rs` (2952 lines)

## Relevant Types

- `css/src/props/style/text.rs:28` — struct StyleTextColor
- `css/src/props/style/text.rs:57` — enum StyleTextAlign
- `css/src/props/style/text.rs:91` — struct StyleLetterSpacing
- `css/src/props/style/text.rs:124` — struct StyleWordSpacing
- `css/src/props/style/text.rs:157` — struct StyleLineHeight
- `css/src/props/style/text.rs:179` — struct StyleTabSize
- `css/src/props/style/text.rs:214` — enum StyleWhiteSpace
- `css/src/props/style/text.rs:256` — enum StyleHyphens
- `css/src/props/style/text.rs:294` — enum StyleLineBreak
- `css/src/props/style/text.rs:337` — enum StyleWordBreak
- `css/src/props/style/text.rs:373` — enum StyleOverflowWrap
- `css/src/props/style/text.rs:411` — enum StyleTextAlignLast
- `css/src/props/style/text.rs:456` — enum StyleDirection
- `css/src/props/style/text.rs:485` — enum StyleUserSelect
- `css/src/props/style/text.rs:521` — enum StyleTextDecoration
- `css/src/props/style/text.rs:557` — enum StyleVerticalAlign
- `css/src/props/style/text.rs:794` — struct StyleTextIndent
- `css/src/props/style/text.rs:962` — struct StyleInitialLetter
- `css/src/props/style/text.rs:1093` — struct StyleLineClamp
- `css/src/props/style/text.rs:1184` — struct StyleHangingPunctuation
- `css/src/props/style/text.rs:1277` — enum StyleTextCombineUpright
- `css/src/props/style/text.rs:2097` — struct CaretColor
- `css/src/props/style/text.rs:2133` — struct CaretAnimationDuration
- `css/src/props/style/text.rs:2175` — struct CaretWidth
- `css/src/props/style/text.rs:2339` — enum StyleUnicodeBidi
- `css/src/props/style/text.rs:2429` — enum StyleTextBoxTrim
- `css/src/props/style/text.rs:2514` — enum StyleTextBoxEdge
- `css/src/props/style/text.rs:2598` — enum StyleDominantBaseline
- `css/src/props/style/text.rs:2697` — enum StyleAlignmentBaseline
- `css/src/props/style/text.rs:2793` — enum StyleInitialLetterAlign
- `css/src/props/style/text.rs:2877` — enum StyleInitialLetterWrap

## Spec Paragraph 1 (tag: `line-height:9ca9d9`)

**Source**: 10.7 Minimum and maximum heights : (from `css22-visudet.html`)
**Matched keywords**: line-height, vertical-align, leading, half-leading, baseline, strut, line box height

> In CSS 2.2, the effect of 'min-height' and 'max-height' on tables, inline tables, table cells, table rows, and row groups is undefined. The following algorithm describes how the two properties influence the used value of the 'height' property: The tentative used height is calculated (without 'min-height' and 'max-height' ) following the rules under "Calculating heights and margins" above. If this tentative height is greater than 'max-height' , the rules above are applied again, but this time using the value of 'max-height' as the computed value for 'height' . If the resulting height is smaller than 'min-height' , the rules above are applied again, but this time using the value of 'min-height' as the computed value for 'height' . These steps do not affect the real computed value of 'height' . Consequently, for example, they do not affect margin collapsing, which depends on the computed value. However, for replaced elements with both 'width' and 'height' computed as 'auto', use the algorithm under Minimum and maximum widths above to find the used width and height. Then apply the rules under "Computing heights and margins" above, using the resulting width and height as if they were the computed values. 10.8 Line height calculations : the 'line-height' and 'vertical-align' properties As described in the section on inline formatting contexts , user agents flow inline-level boxes into a vertical stack of line boxes . The height of a line box is determined as follows: The height of each inline-level box in the line box is calculated. For replaced elements, inline-block elements, and inline-table elements, this is the height of their margin box; for inline boxes, this is their 'line-height'. (See "Calculating heights and margins" and the height of inline boxes in "Leading and half-leading" .) The inline-level boxes are aligned vertically according to their 'vertical-align' property. In case they are aligned 'top' or 'bottom', they must be aligned so as to minimize the line box height. If such boxes are tall enough, there are multiple solutions and CSS 2.2 does not define the position of the line box's baseline (i.e., the position of the strut, see below ). The line box height is the distance between the uppermost box top and the lowermost box bottom. (This includes the strut, as explained under 'line-height' below.) Empty inline elements generate empty inline boxes, but these boxes still have margins, padding, borders and a line height, and thus influence these calculations just like elements with content. 10.8.1 Leading and half-leading CSS assumes that every font has font metrics that specify a characteristic height above the baseline and a depth below it. In this section we use A to mean that height (for a given font at a

## Spec Paragraph 2 (tag: `line-height:32b3da`)

**Source**: 10.7 Minimum and maximum heights : (from `css22-visudet.html`)
**Matched keywords**: line-height, vertical-align, leading, half-leading, baseline, strut, line box height

> These steps do not affect the real computed value of 'height' . Consequently, for example, they do not affect margin collapsing, which depends on the computed value. However, for replaced elements with both 'width' and 'height' computed as 'auto', use the algorithm under Minimum and maximum widths above to find the used width and height. Then apply the rules under "Computing heights and margins" above, using the resulting width and height as if they were the computed values. 10.8 Line height calculations : the 'line-height' and 'vertical-align' properties As described in the section on inline formatting contexts , user agents flow inline-level boxes into a vertical stack of line boxes . The height of a line box is determined as follows: The height of each inline-level box in the line box is calculated. For replaced elements, inline-block elements, and inline-table elements, this is the height of their margin box; for inline boxes, this is their 'line-height'. (See "Calculating heights and margins" and the height of inline boxes in "Leading and half-leading" .) The inline-level boxes are aligned vertically according to their 'vertical-align' property. In case they are aligned 'top' or 'bottom', they must be aligned so as to minimize the line box height. If such boxes are tall enough, there are multiple solutions and CSS 2.2 does not define the position of the line box's baseline (i.e., the position of the strut, see below ). The line box height is the distance between the uppermost box top and the lowermost box bottom. (This includes the strut, as explained under 'line-height' below.) Empty inline elements generate empty inline boxes, but these boxes still have margins, padding, borders and a line height, and thus influence these calculations just like elements with content. 10.8.1 Leading and half-leading CSS assumes that every font has font metrics that specify a characteristic height above the baseline and a depth below it. In this section we use A to mean that height (for a given font at a given size) and D the depth. We also define AD = A + D , the distance from the top to the bottom. (See the note below for how to find A and D for TrueType and OpenType fonts. ) Note that these are metrics of the font as a whole and need not correspond to the ascender and descender of any individual glyph. User agent must align the glyphs in a non-replaced inline box to each other by their relevant baselines. Then, for each glyph, determine the A and D . Note that glyphs in a single element may come from different fonts and thus need not all have the same A and D . If the inline box contains no glyphs at all, it is considered to contain a strut (an invisible glyph of zero width) with the A and D of the element's first available font. Still for each glyph, determine the leading L to add, where L = 'line-height' - AD . Half the leading is added above A and the other half below D , giving the glyph and its leading a total height above the baseline of A' = A + L /2 and a total depth of D' = D + L /2. Note. L may be negative. The height of the inline box encloses all glyphs and their half-leading on each side and is thus exactly 'line-height'. Boxes of child elements do not influence this height. Although margins, borders, and padding of non-replaced elements do not enter into the line box calculation, they are still rendered

## Spec Paragraph 3 (tag: `line-height:0fcfab`)

**Source**: 10.8.1 Leading and half-leading (from `css22-visudet.html`)
**Matched keywords**: line-height, vertical-align, leading, half-leading, baseline, strut

> The following values only have meaning with respect to a parent inline element, or to the strut of a parent block container element. In the following definitions, for inline non-replaced elements, the box used for alignment is the box whose height is the 'line-height' (containing the box's glyphs and the half-leading on each side, see above ). For all other elements, the box used for alignment is the margin box. baseline Align the baseline of the box with the baseline of the parent box. If the box does not have a baseline, align the bottom margin edge with the parent's baseline. middle Align the vertical midpoint of the box with the baseline of the parent box plus half the x-height of the parent. sub Lower the baseline of the box to the proper position for subscripts of the parent's box. (This value has no effect on the font size of the element's text.) super Raise the baseline of the box to the proper position for superscripts of the parent's box. (This value has no effect on the font size of the element's text.) text-top Align the top of the box with the top of the parent's content area (see 10.6.1 ). text-bottom Align the bottom of the box with the bottom of the parent's content area (see 10.6.1 ). <percentage> Raise (positive value) or lower (negative value) the box by this distance (a percentage of the 'line-height' value). The value '0%' means the same as 'baseline'. <length> Raise (positive value) or lower (negative value) the box by this distance. The value '0cm' means the same as 'baseline'. The following values align the element relative to the line box. Since the element may have children aligned relative to it (which in turn may have descendants aligned relative to them), these values use the bounds of the aligned subtree. The aligned subtree of an inline element contains that element and the aligned subtrees of all children inline elements whose computed 'vertical-align' value is not 'top' or 'bottom'. The top of the aligned subtree is the highest of the tops of the boxes in the subtree, and the bottom is analogous. top Align the top of the aligned subtree with the top of the line box. bottom Align the bottom of the aligned subtree with the bottom of the line box. The baseline of an 'inline-table' is the baseline of the first row of the table. The baseline of an 'inline-block' is the baseline of its last line box in the normal flow, unless it has either no in-flow line boxes or if its 'overflow' property has a computed value other than 'visible', in which case the baseline is the bottom margin edge. previous next contents properties index

**Full spec**: https://www.w3.org/TR/CSS22/visudet.html#line-height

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

