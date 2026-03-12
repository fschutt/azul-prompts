# Spec Paragraph Review: Block Formatting Context — group 63/69

You are reviewing a CSS layout engine against 1 W3C spec paragraph.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Block Formatting Context** (id: `block-formatting-context`): BFC establishment and block layout

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `block-formatting-context:f781b0`)

**Source**: 5.1.1. Vertical Typesetting and Font Features (from `css-writing-modes-4.html`)
**Section ID**: `vertical-font-features`
**Matched keywords**: vertical

> Typographic character units (https://www.w3.org/TR/css-text-3/#typographic-character-unit) typeset as a run rotated 90° clockwise from their upright orientation, using horizontal metrics and composition, and vertical typesetting features are not used. However, if the font has features meant to be enabled for sideways text that is typeset in vertical lines (e.g. to adjust brush stroke angles or alignment), those features are used. (An example of such a feature would be the proposed vrtr OpenType font feature .) 5.1.2. Mixed Vertical Orientations [UTR50] defines the Vertical_Orientation property for the default glyph orientation of mixed-orientation vertical text. When text-orientation is mixed , the UA must determine the orientation of each typographic character unit (https://www.w3.org/TR/css-text-3/#typographic-character-unit) by its Vertical_Orientation property: typeseting it upright if its orientation property is U , Tu , or Tr ; or typesetting it sideways (90° clockwise from horizontal) if its orientation property is R . Note that UTR50 does not handle scripts that rotate -90° in vertical contexts, so they will not be typeset correctly with mixed orientation. Use sideways-lr for such scripts. The OpenType vrt2 feature, which is intended for mixed-orientation typesetting, is not used by CSS. It delegates the responsibility for orienting glyphs to the font designer. CSS instead dictates the orientation through [UTR50] and orients glyphs by typesetting them sideways or upright as appropriate. 5.1.3. Obsolete: the SVG1.1 glyph-orientation-vertical property Name: glyph-orientation-vertical Value: auto | (https://www.w3.org/TR/css-values-4/#comb-one) 0deg | 90deg | 0 | 90 Initial: n/a Applies to: n/a Inherited: na/ Percentages: n/a Computed value: n/a Canonical order: n/a Animatable: n/a Some SVG user agents will need to process documents containing the obsolete SVG glyph-orientation-vertical property, which was defined to accept an auto keyword as well as <angle (https://www.w3.org/TR/css3-values/#angle-value) and <integer (https://www.w3.org/TR/css3-values/#integer-value) values representing multiples of 90°.

**Full spec**: https://www.w3.org/TR/CSS22/visuren.html#block-formatting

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

