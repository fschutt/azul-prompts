# Spec Paragraph Review: Font Metrics — group 1/46

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Font Metrics** (id: `font-metrics`): Ascender, descender, cap-height, x-height for baseline calculations

## Source Files to Read

- `layout/src/text3/cache.rs` (8678 lines)
- `layout/src/text3/glyphs.rs` (668 lines)

## Spec Paragraph 1 (tag: `font-metrics:3dc8c1`)

**Source**: 5.2. Text Edge Metrics: the line-fit-edge property (from `css-inline-3.html`)
**Section ID**: `text-edges`
**Matched keywords**: ascent, descent, cap-height, x-height, baseline, font metric

> Use the x-height baseline as the over (https://www.w3.org/TR/css-writing-modes-4/#over) edge. " data-dfn-type="value" data-export id="valdef-line-fit-edge-ideographic" ideographic Use the ideographic-over baseline / ideographic-under baseline as the over (https://www.w3.org/TR/css-writing-modes-4/#over) / under (https://www.w3.org/TR/css-writing-modes-4/#under) edge. " data-dfn-type="value" data-export id="valdef-line-fit-edge-ideographic-ink" ideographic-ink Use the ideographic-ink-over baseline / ideographic-ink-under baseline as the over (https://www.w3.org/TR/css-writing-modes-4/#over) / under (https://www.w3.org/TR/css-writing-modes-4/#under) edge. " data-dfn-type="value" data-export id="valdef-line-fit-edge-alphabetic" alphabetic Use the alphabetic baseline as the under (https://www.w3.org/TR/css-writing-modes-4/#under) edge. Is text a reasonable name for the ascent/descent metrics, or can we think of something better? Ditto leading as a keyword. [Issue #8067] Unless line-fit-edge is leading —​in which case the box’s own line-height is used to add spacing—​the box’s margin, padding, and border also contribute to the layout bounds . Note: The leading and text values rely on the font ascent and descent to make sure the text fits. Other values are more likely to result in overlap or overflow caused by ascents above the specified metrics (such as for diacritics), so authors using these values need to be careful to provide sufficient spacing for the text, particularly in multi-lingual contexts. The line-fit-edge property, showing values for leading , cap , and ex . The red lines indicate the layout bounds of the inline box. This illustration doesn’t match actual font metrics, it’s actually illustrating the cap-height, not the ascent. [Issue #11364]

## Spec Paragraph 2 (tag: `font-metrics:5c5f79`)

**Source**: 5.2. Text Edge Metrics: the line-fit-edge property (from `css-inline-3.html`)
**Section ID**: `text-edges`
**Matched keywords**: ascent, descent, cap-height, x-height, baseline, half-leading

> Use the ascent / descent plus any positive half-leading . Margin/padding/border is ignored for the purpose of sizing the line box . " data-dfn-type="value" data-export id="valdef-line-fit-edge-text" text Use the text-over baseline / text-under baseline as the over (https://www.w3.org/TR/css-writing-modes-4/#over) / under (https://www.w3.org/TR/css-writing-modes-4/#under) edge. " data-dfn-type="value" data-export id="valdef-line-fit-edge-cap" cap Use the cap-height baseline as the over (https://www.w3.org/TR/css-writing-modes-4/#over) edge. " data-dfn-type="value" data-export id="valdef-line-fit-edge-ex" ex Use the x-height baseline as the over (https://www.w3.org/TR/css-writing-modes-4/#over) edge. " data-dfn-type="value" data-export id="valdef-line-fit-edge-ideographic" ideographic Use the ideographic-over baseline / ideographic-under baseline as the over (https://www.w3.org/TR/css-writing-modes-4/#over) / under (https://www.w3.org/TR/css-writing-modes-4/#under) edge. " data-dfn-type="value" data-export id="valdef-line-fit-edge-ideographic-ink" ideographic-ink Use the ideographic-ink-over baseline / ideographic-ink-under baseline as the over (https://www.w3.org/TR/css-writing-modes-4/#over) / under (https://www.w3.org/TR/css-writing-modes-4/#under) edge. " data-dfn-type="value" data-export id="valdef-line-fit-edge-alphabetic" alphabetic Use the alphabetic baseline as the under (https://www.w3.org/TR/css-writing-modes-4/#under) edge. Is text a reasonable name for the ascent/descent metrics, or can we think of something better? Ditto leading as a keyword. [Issue #8067] Unless line-fit-edge is leading —​in which case the box’s own line-height is used to add spacing—​the box’s margin, padding, and border also contribute to the layout bounds . Note: The leading and text values

## Spec Paragraph 3 (tag: `font-metrics:3d59af`)

**Source**: 5.2. Text Edge Metrics: the line-fit-edge property (from `css-inline-3.html`)
**Section ID**: `text-edges`
**Matched keywords**: ascent, descent, cap-height, baseline, font metric, half-leading

> Use the ideographic-ink-over baseline / ideographic-ink-under baseline as the over (https://www.w3.org/TR/css-writing-modes-4/#over) / under (https://www.w3.org/TR/css-writing-modes-4/#under) edge. " data-dfn-type="value" data-export id="valdef-line-fit-edge-alphabetic" alphabetic Use the alphabetic baseline as the under (https://www.w3.org/TR/css-writing-modes-4/#under) edge. Is text a reasonable name for the ascent/descent metrics, or can we think of something better? Ditto leading as a keyword. [Issue #8067] Unless line-fit-edge is leading —​in which case the box’s own line-height is used to add spacing—​the box’s margin, padding, and border also contribute to the layout bounds . Note: The leading and text values rely on the font ascent and descent to make sure the text fits. Other values are more likely to result in overlap or overflow caused by ascents above the specified metrics (such as for diacritics), so authors using these values need to be careful to provide sufficient spacing for the text, particularly in multi-lingual contexts. The line-fit-edge property, showing values for leading , cap , and ex . The red lines indicate the layout bounds of the inline box. This illustration doesn’t match actual font metrics, it’s actually illustrating the cap-height, not the ascent. [Issue #11364] When line-fit-edge is leading , vertical rhythm can be broken any time there is a change in font metrics or vertical alignment within a paragraph. Other values are more likely to give consistent line spacing—​as long as there is enough leading added that the half-leading on the root inline is large enough to accommodate the specified metrics of any descendants. The line box will still grow, however, to accommodate content that would otherwise overflow, to avoid overlap between lines. Note: Although only leading applies positive half-leading ,

**Full spec**: https://www.w3.org/TR/css-inline-3/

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

