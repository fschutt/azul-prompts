# Spec Paragraph Review: Inline Formatting Context — group 6/52

You are reviewing a CSS layout engine against 3 W3C spec paragraphs.
Read the source files listed below, then check whether the code correctly
implements what these paragraphs require.

## Feature Context

**Inline Formatting Context** (id: `inline-formatting-context`): IFC establishment and inline layout

## Source Files to Read

- `layout/src/solver3/fc.rs` (7668 lines)

## Spec Paragraph 1 (tag: `inline-formatting-context:e579b6`)

**Source**: 3.2.1.2. Supporting SVG1.1 writing-mode values in presentational attributes (from `css-writing-modes-4.html`)
**Section ID**: `svg-writing-mode-markup`
**Matched keywords**: line box, horizontal, vertical-align, baseline

> svg|text { writing-mode: tb; writing-mode: vertical-rl; } 4. Inline-level Alignment When different kinds of inline-level content are placed together on a line, the baselines of the content and the settings of the vertical-align (https://www.w3.org/TR/css-inline-3/#propdef-vertical-align) property control how they are aligned in the transverse direction of the line box. This section discusses what baselines are, how to find them, and how they are used together with the vertical-align property to determine the alignment of inline-level content. 4.1. Introduction to Baselines This section is non-normative. A baseline is a line along the inline axis of a line box along which individual glyphs of text are aligned. Baselines guide the design of glyphs in a font (for example, the bottom of most alphabetic glyphs typically align with the alphabetic baseline), and they guide the alignment of glyphs from different fonts or font sizes when typesetting. Alphabetic text in two font sizes with the baseline and em-boxes Different writing systems prefer different baseline tables. Preferred baselines in various writing systems A well-constructed font contains a baseline table , which indicates the position of one or more baselines within the font’s design coordinate space. (The design coordinate space is scaled with the font size.) In a well-designed mixed-script font, the glyphs are positioned in the coordinate space to harmonize with one another when typeset together. The baseline table is then constructed to match the shape of the glyphs, each baseline positioned to match the glyphs from its preferred scripts. The baseline table is a property of the font, and the positions of the various baselines apply to all glyphs in the font. Different baseline tables can be provided for alignment in horizontal and vertical text. UAs should use the vertical tables in vertical typographic modes and the horizontal tables otherwise. 4.2. Text Baselines In this specification, only the following baselines are considered: alphabetic The alphabetic baseline , which typically aligns with the bottom of uppercase Latin glyphs. central The central baseline , which typically crosses the center of the em box. If the font is missing this baseline, it is assumed to be halfway between the ascender ( over ) and descender ( under ) edges of the em box. In vertical typographic mode , the central baseline is used as the

## Spec Paragraph 2 (tag: `inline-formatting-context:a01a75`)

**Source**: 4.3. Atomic Inline Baselines (from `css-writing-modes-4.html`)
**Section ID**: `replaced-baselines`
**Matched keywords**: line box, horizontal, vertical-align, baseline

> The central baseline is assumed to be halfway between the under and over margin edges of the box. The vertical-align (https://www.w3.org/TR/css-inline-3/#propdef-vertical-align) property in [CSS2] defines the baseline of inline-table and inline-block boxes with some exceptions. 4.4. Baseline Alignment The dominant baseline (which can change based on the typographic mode ) is used in CSS for alignment in two cases: Aligning glyphs from different fonts within the same inline box. The glyphs are aligned by matching up the positions of the dominant baseline in their corresponding fonts. Aligning a child inline-level box within its parent. For the vertical-align (https://www.w3.org/TR/css-inline-3/#propdef-vertical-align) value of baseline , child is aligned to the parent by matching the parent’s dominant baseline to the same baseline in the child. (E.g. if the parent’s dominant baseline is alphabetic, then the child’s alphabetic baseline is matched to the parent’s alphabetic baseline, even if the child’s dominant baseline is something else.) For values of sub , super , <length (https://www.w3.org/TR/css3-values/#length-value) , and <percentage (https://www.w3.org/TR/css3-values/#percentage-value) , the baselines are aligned as for baseline , but the child is shifted according to the offset given by its vertical-align value. (https://www.w3.org/TR/css3-values/#percentage-value) Given following sample markup: <p <span class="outer" Ap <span class="inner" ji </span </span </p And the following style rule: span.inner { font-size: .75em; } The baseline tables of the parent ( .outer ) and the child ( .inner ) will not match up due to the font size difference. Since the dominant baseline is the alphabetic baseline, the child box is aligned to its parent by matching up their alphabetic baselines. (https://www.w3.org/TR/css3-values/#length-value) If we assign vertical-align: super (https://www.w3.org/TR/css-inline-3/#propdef-vertical-align) to the .inner element from the example above, the same rules are used to align the .inner child to its parent; the only difference is in addition to the baseline alignment, the child is shifted to the superscript position. span.inner { vertical-align: super; font-size: .75em; } 5. Introduction to Vertical Text Layout Each writing system has one or more native orientations. Modern scripts can therefore be classified into three orientational categories: horizontal-only

## Spec Paragraph 3 (tag: `inline-formatting-context:f4ef7d`)

**Source**: 9.1.1. Text Run Rules (from `css-writing-modes-4.html`)
**Section ID**: `text-combine-runs`
**Matched keywords**: line box, horizontal, vertical-align, baseline

> 12<tcy <span 34</span </tcy 12<tcy <span </span 34</tcy 12<tcy 34<span </span </tcy The 34 would combine, because the 12 immediately previous does not share with the 34 an ancestor with a common text-combine-upright , and therefore the 34 is considered to be the entirety of a sequence of two combinable digits. If we used the rule tcy { text-combine-upright: all; } the same results would occur: the first case not combining because 1234 forms a sequence of four combinable characters interrupted by a box boundary, and the second combining 34 because it forms the entirety of a sequence of two combinable characters. Note that the value of text-combine-upright ( all or digits ) only affects which types of typographic character unit (https://www.w3.org/TR/css-text-3/#typographic-character-unit) can be combined and what is the maximum length of a combinable sequence. It does not otherwise change behavior. 9.1.2. Layout Rules When combining text as for text-combine-upright: all , the glyphs of the combined text are bidi-isolated and composed horizontally (ignoring letter-spacing (https://www.w3.org/TR/css-text-3/#propdef-letter-spacing) and any forced line breaks, but using the specified font settings), similar to the contents of an inline-block (https://www.w3.org/TR/css-display-3/#valdef-display-inline-block) box with a horizontal writing mode and a line-height (https://www.w3.org/TR/CSS21/visudet.html#propdef-line-height) of 1em . Any document white space (https://www.w3.org/TR/css-text-3/#white-space) included at the start/end of the combined text is processed (https://www.w3.org/TR/css-text-3/#white-space-processing) [CSS-TEXT-3] as at the start/end of such an inline block. The effective size of the composition is assumed to be 1em square; anything outside the square is not measured for layout purposes. The UA should center the glyphs horizontally and vertically within the measured 1em square. The baseline of the resulting composition must be chosen such that the square is centered between the text-over and text-under baselines of its parent inline box prior to any baseline alignment shift ( vertical-align (https://www.w3.org/TR/css-inline-3/#propdef-vertical-align) ). For bidi reordering, the composition is treated the same as a typographic character unit (https://www.w3.org/TR/css-text-3/#typographic-character-unit) with text-orientation: upright . For line breaking before and after the composition, it is treated as a regular inline with its actual contents. For other text layout purposes, e.g. emphasis marks, text-decoration, spacing, etc. the resulting composition is treated as a single glyph representing the Object Replacement Character U+FFFC. 9.1.3. Compression Rules The UA must ensure that the combined advance width of the composition fits within 1em by compressing the combined text if necessary.

**Full spec**: https://www.w3.org/TR/CSS22/visuren.html#inline-formatting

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

